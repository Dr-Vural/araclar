# araclar: sistem notu

Bu dosya deponun sistemdeki yerini anlatır (18.12.2026). Değişiklikten önce okuyun.

| | |
|---|---|
| Adres | tools.vumatech.net |
| Barındırma ve yayın | Cloudflare Pages, `uret.py` sayfaları üretir. |
| Veri | Statik. |

## Yönetim (21.12.2026)

- /yonetim (ve oraya yönlenen /admin) tek giriş kapısıyla korunur (Cloudflare Access, e-posta kodu, 24 saat, yalnız iki yönetici hesabı). Sayfa statiktir: ziyaret, arama görünürlüğü ve merkezi yönetim bağlantıları, sayfa listesi. Gizli veri içermez.

## Kurallar

- `main` dalı canlıdır: gönderilen her değişiklik yayına çıkar. Değişiklik yeni dalda, PR ile yapılır.
- Açık depo: iç bilgi yazılmaz.
- Üretilen sayfalar elle değil `uret.py` ile değişir.
- Genel çalışma kuralları özel bir depodaki ana sistem haritasındadır.
