---
title: "Pinry'de Pin Oluştururken SSRF (v2.1.15'te düzeltildi)"
severity: Medium
translation: /2026/11/27/ssrf-in-pinry-pin-creation/
---

Pinry'nin "URL'den pin oluştur" özelliği, kullanıcının verdiği adresi sunucu tarafında hiçbir kontrol
yapmadan indiriyordu. Giriş yapmış herhangi bir kullanıcı (ve kayıt varsayılan olarak açık olduğu için
pratikte herkes) Pinry sunucusunu `localhost`'a, iç ağdaki hostlara veya bulut metadata servislerine
istek atmaya zorlayabiliyordu. Bu bir **Server-Side Request Forgery (SSRF)** açığıydı. Sorumlu bildirimle
raporladım; proje **v2.1.15** ile düzeltti.

## Özet

| | |
|---|---|
| Proje | [pinry/pinry](https://github.com/pinry/pinry) |
| Etkilenen sürümler | <= 2.1.14 |
| Düzeltilen sürüm | 2.1.15 |
| Tür | CWE-918 Server-Side Request Forgery |
| Ciddiyet | Medium (CVSS 3.1 ~4.3) |
| Düzeltme | commit `e2acdb6`, yeni `core/fetch.py` |
| Duyuru | [v2.1.15 sürüm notları](https://github.com/pinry/pinry/releases/tag/v2.1.15) |

## Pinry nedir, bu özellik ne yapıyor?

Pinry, kendi sunucunda barındırdığın bir görsel panosu (Pinterest benzeri). Bir pin'i iki şekilde
ekleyebiliyorsun: ya bir dosya yükleyerek ya da bir **URL vererek**. İkinci yolda sunucu o adresteki
görseli kendisi indirip kaydediyor. İşte zafiyet buradaydı.

## Kök neden

Pin oluşturma akışı, `url` alanını doğrudan bir HTTP isteğine veriyordu. İlgili kod (`core/models.py`):

```python
def create_for_url(self, url, referer=None, owner=None):
    file_name = url.split("/")[-1].split('#')[0].split('?')[0]
    buf = BytesIO()
    headers = dict(self._default_ua)
    if referer is not None:
        headers["Referer"] = referer
    response = requests.get(url, headers=headers)   # <-- doğrulama yok
    ...
```

Çağrı zinciri şöyleydi:

```
POST /api/v2/pins/            (PinViewSet)
  -> PinSerializer.create()   url = validated_data['url']
  -> Image.objects.create_for_url(url, ...)
  -> requests.get(url)        # SINK
```

`requests.get()` varsayılan ayarlarla çağrılıyordu. Yani:

- Şema (scheme) veya hedef IP için **hiçbir kontrol yok**.
- `requests` varsayılan olarak **yönlendirmeleri (redirect) takip eder**.

Dönen içerik geçerli bir görsel değilse pin oluşmuyordu. Bu yüzden açık klasik anlamda "blind"di:
saldırgan yanıtın gövdesini doğrudan okuyamıyordu. Ama "görsel döndü / hata döndü" farkı gözlemlenebildiği
için iç servisleri ve portları yoklamak mümkündü (semi-blind).

Bir ayrıntı etkiyi büyütüyordu: Pinry'de **kayıt varsayılan olarak açık** (`ALLOW_NEW_REGISTRATIONS = True`)
ve `PUBLIC = True`. Yani saldırganın özel bir yetkiye ihtiyacı yok; kendi hesabını açıp bu akışı tetikleyebilir.

## Doğrulama (yalnızca lokal)

Açığı yalnızca kendi makinemde kurduğum bir Pinry örneğine ve yine kendi makinemdeki bir dinleyiciye karşı
test ettim. Üçüncü taraf hiçbir sisteme dokunmadım.

Bir test kullanıcısıyla pin oluştururken `url` alanına kendi dinleyicimin adresini verdim. Dinleyicinin
log'una düşen istek, Pinry'nin kodundaki sabit User-Agent değeriyle birebir aynıydı:

```
HIT ... path=/ssrf-probe.png ua=Mozilla/5.0 (Windows NT 5.1) ...
```

Bu, isteği test istemcimin değil, **Pinry sunucu sürecinin** attığını kanıtlıyordu.

Ardından redirect davranışını ölçtüm: dinleyicim `302` ile ikinci bir lokal adrese yönlendirdi ve Pinry
yalnızca ilk adresi aldığı halde yönlendirmeyi takip edip ikinci adrese de gitti. Bu önemli, çünkü sadece
kullanıcının gönderdiği ilk URL'yi kontrol eden bir düzeltme yeterli olmazdı.

## Düzeltme

Bakımcı (winkidney) açığı hızlıca doğruladı ve v2.1.15'te, önerdiğim yönde kapsamlı bir düzeltme yayınladı.
Yeni `core/fetch.py` artık:

- yalnızca `http` ve `https` şemalarına izin veriyor;
- bir host'un çözümlendiği adreslerden herhangi biri public değilse (loopback, özel ağ, link-local,
  CGNAT, IPv4-mapped IPv6 dahil) isteği reddediyor;
- **her yönlendirme adımını** yeniden kontrol ediyor;
- gerçekten bağlanılan adresi de kontrol ediyor (DNS rebinding'e karşı);
- her indirmeyi 20 saniye ve 50 MB ile sınırlıyor.

Kendi ağından (ör. bir NAS) görsel çekmesi gereken yöneticiler için varsayılanı boş olan yeni bir
`IMAGE_FETCH_ALLOWED_NETWORKS` ayarı eklendi. Reddedilen bir indirme artık genel bir mesajla `400` dönüyor.

Düzeltmeyi lokalde v2.1.15'e karşı test ettim: aynı istek artık `HTTP 400` ("Cannot fetch image from this
URL.") ile reddediliyor ve dinleyicime hiçbir istek ulaşmıyor; yani sunucu bağlantıyı hiç kurmuyor.

## Çıkarımlar

- Kullanıcıdan URL alıp onu sunucu tarafında çeken her özellik potansiyel bir SSRF'tir. "Görsel indirme"
  gibi masum görünen özellikler de buna dahil.
- SSRF'i yalnızca girdiyi (ilk URL'yi) kontrol ederek çözemezsin. Doğru yer, **adresi çözümleyip bağlanmadan
  hemen önce** ve **her redirect adımında** IP kontrolü yapmaktır; ideal olarak bağlantı anında (DNS
  rebinding'e karşı).
- Varsayılan ayarlar etkiyi belirler: açık kayıt, "herhangi bir kullanıcı" ile "herhangi bir internet
  kullanıcısı"nı aynı şeye çevirir.

## Zaman çizelgesi

- 2026-11-26: Bakımcıya özel olarak bildirildi.
- 2026-11-26: Bakımcı doğruladı ve v2.1.15'i yayınladı.
- 2026-11-27: Düzeltme lokalde doğrulandı, bu yazı yayınlandı.

Hızlı ve özenli yanıtı için Pinry bakımcısına teşekkürler.
