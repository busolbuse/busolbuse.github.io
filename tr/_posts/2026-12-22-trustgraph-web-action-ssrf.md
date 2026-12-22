---
title: "TrustGraph web-action'da SSRF (aynı gün düzeltildi)"
severity: Medium
translation: /2026/12/22/ssrf-in-trustgraph-web-action/
---

TrustGraph'ın agent'lara web erişimi veren "web" remote-action servisindeki `fetch` operasyonu, kullanıcının
verdiği URL'yi sunucu tarafında **hiçbir şema/host/IP doğrulaması yapmadan** çekiyor, yönlendirmeleri takip
ediyor ve çekilen içeriği geri döndürüyordu. Bu bir **Server-Side Request Forgery (SSRF)** açığıydı. Sorumlu
bildirimle raporladım; proje **aynı gün** kabul edip düzeltti (PR #1441).

## Özet

| | |
|---|---|
| Proje | [trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) |
| Bileşen | `web` remote-action, `fetch` operasyonu (`action_service/web/service.py`) |
| Tür | CWE-918 Server-Side Request Forgery |
| Test edilen | commit `c3f4487` |
| Bildirim → düzeltme | [issue #1439](https://github.com/trustgraph-ai/trustgraph/issues/1439) · fix [PR #1441](https://github.com/trustgraph-ai/trustgraph/pull/1441) (merge: 2026-12-22) |

## Önce bir dürüstlük notu

Bu, "varsayılan kurulumda herkesi etkileyen" türden bir açık **değil**. Bakımcının da belirttiği gibi, web
remote-action servisi **beta** ve hiçbir standart build yapılandırmasında çalışmıyor; çalışması için bir
**operatör/admin tarafından açıkça kaydedilmesi** gerekiyor. Yani varsayılan bir saldırı yolu yok. Yine de
kabul edilen, meşru bir SSRF: bir agent aracı dışarıya istek atarken girdiyi doğrulamıyordu. CVE atanmadı;
public issue + merge edilmiş fix + kredi ile kapandı.

## TrustGraph ve bu özellik ne yapıyor?

TrustGraph, ontoloji-temelli bir AI/RAG graf işleme platformu. "Remote action service"leri, agent'ların
çağırabildiği araçlardır. `web` servisi iki işlem sunuyor: `search` (sabit DuckDuckGo'ya gider — SSRF değil)
ve **`fetch`** — verilen bir URL'nin içeriğini çekip agent'a döndürür. Açık buradaydı.

## Kök neden

`fetch`, kullanıcı/agent girdisini doğrudan HTTP istemcisine veriyordu (`action_service/web/service.py`):

```python
async def _fetch(self, inputs):
    url = inputs["url"][0].get("text", "")          # source: araç argümanı, doğrulanmıyor
    ...
    async with httpx.AsyncClient() as client:
        response = await client.get(
            url,                                     # SINK — şema/host/IP kontrolü yok
            headers={"User-Agent": USER_AGENT},
            follow_redirects=True,                   # yönlendirme takip ediliyor
            timeout=30.0,
        )
        response.raise_for_status()
    ...
    if len(text) > 8000:
        text = text[:8000] + "... [content truncated]"
    return text                                      # çekilen içerik geri dönüyor
```

`url`, araç çağrısından `httpx.get()`'e kadar hiçbir allowlist, şema kontrolü veya IP doğrulaması olmadan
akıyordu. Kod tabanının hiçbir yerinde SSRF/IP guard'ı yoktu. `follow_redirects=True` olduğu için, yalnızca
gönderilen ilk URL'yi doğrulamak yetmezdi — izinli bir host, iç bir adrese 302 ile yönlendirebilir.

## Doğrulama (yalnızca lokal)

Açığı yalnızca kendi makinemdeki bir dinleyiciye (`127.0.0.1`) karşı test ettim; hiçbir üçüncü tarafa ya da
gerçek metadata servisine istek atmadım. `_fetch`'in HTTP çekirdeğini koddan birebir kopyalayıp lokal bir
sunucuya karşı çalıştırdım:

```
[1] url = http://127.0.0.1:<port>/probe        -> istek dinleyiciye ulaştı, içerik döndü  (loopback SSRF + tam-okuma)
[2] url = http://127.0.0.1:<port>/redirect     -> 302 takip edildi, iç uçtaki içerik döndü (redirect SSRF)
[3] url = file:///etc/hostname                 -> UnsupportedProtocol (httpx yalnızca http/https → yerel dosya okuma YOK)
```

Üç istek de sunucunun sabit User-Agent'ıyla dinleyiciye düştü; yani isteği istemcim değil **sunucu süreci**
attı. Bulut üzerinde `url=http://169.254.169.254/latest/meta-data/` ile metadata yanıtı dönerdi.

## Düzeltme

Bakımcı önerdiğim yönde hızlı bir düzeltme yayınladı ([PR #1441](https://github.com/trustgraph-ai/trustgraph/pull/1441)):

- Şema için `http`/`https` dışını açıkça reddetme (httpx zaten reddediyordu; savunma derinliği olarak eklendi).
- **Asıl düzeltme:** host'u çözüp adres loopback/private/link-local/metadata ise reddetme (Python `ipaddress`).
- Yönlendirmeler için ayrı bir transport yazmak yerine **`follow_redirects` tamamen kapatıldı** — redirect
  tabanlı atlatmayı sadeleştirerek ortadan kaldırıyor.
- Operatör allowlist/denylist şimdilik ertelendi (servis aktif kullanımda olmadığı için).

## Çıkarımlar

- Bir agent'ın "web çek" aracı bile SSRF yüzeyidir. Aracın amacı dışarıdan içerik çekmek olsa da, **iç
  adreslere** (loopback, private, bulut metadata) erişim amacı değildir — bu yüzden bir IP guard beklenir.
- SSRF'i yalnızca ilk URL'yi doğrulayarak çözemezsin; `follow_redirects` açıkken izinli bir host iç adrese
  yönlendirebilir. En temiz çözümlerden biri, gerekmiyorsa yönlendirmeleri kapatmaktır.
- Bakımcının güzel bir genel tespiti vardı: dışarıya istek atan **her** action service aynı riski taşır;
  bunu paylaşılan bir URL-doğrulama yardımcı aracıyla çözmek mantıklı.

## Zaman çizelgesi

- 2026-12-22: `info@trustgraph.ai`'ye özel olarak bildirildi.
- 2026-12-22: Aynı gün kabul edildi, issue #1439 açıldı, fix PR #1441 merge edildi, issue kapandı.
- 2026-12-22: Bu yazı yayınlandı.

Hızlı, açık ve yapıcı yanıtları için TrustGraph ekibine teşekkürler.
