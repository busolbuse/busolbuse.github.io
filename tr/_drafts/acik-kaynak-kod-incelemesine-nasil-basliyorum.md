---
title: "Açık Kaynak Kod İncelemesine Nasıl Başlıyorum"
---

> Taslak. Yayınlamak için dosyayı `tr/_posts/YYYY-MM-DD-acik-kaynak-kod-incelemesine-nasil-basliyorum.md` olarak taşı.

Bu blogda açık kaynak projelerde bulduğum güvenlik açıklarını, onları nasıl bulduğumu ve nasıl bildirdiğimi yazacağım. İlk yazıda yöntemimi anlatıyorum.

## Hedefi nasıl seçiyorum

- Aktif bakımı yapılan, `SECURITY.md` dosyası olan projeler
- Kullanıcıdan URL, dosya veya komut alan özellikler (AI araçları, PDF/görsel işleyiciler, webhook'lar)
- ...

## Kaynaktan hedefe (source → sink)

Kullanıcı girdisi nereden geliyor, nereye akıyor? Baktığım sink'ler:

| Zafiyet | Python'da aradığım | JS/TS'te aradığım |
|---|---|---|
| Command injection | `subprocess(..., shell=True)`, `os.system`, `eval` | `child_process.exec`, `eval` |
| SSRF | `requests.get(user_url)`, `urllib.urlopen` | `fetch(userUrl)`, `axios(userUrl)` |
| Path traversal | `open(os.path.join(base, user))` | `fs.readFile(path.join(base, user))` |

## Araçlar

semgrep, ripgrep ve lokal bir Docker lab'ı.

## Bildirim

Bir şey bulduğumda ne yapıyorum: ...

## Sonraki yazı

...
