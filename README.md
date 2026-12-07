# TRT 1 (Resmi) – Stremio & Nuvio Addon

TRT 1 canlı yayınını **Stremio** ve **Nuvio**'da yüksek kalitede izlemek için küçük, açık kaynaklı bir addon.
Yayınlar doğrudan **TRT'nin kendi resmi sunucusundan** (`medya.trt.com.tr`) gelir. Bu addon hiçbir video barındırmaz, sadece resmi yayın adresini uygulamaya gösterir.

## Addon adresi

```
https://brk094-debug.github.io/trt-addon/manifest.json
```

## Kurulum

### Stremio
1. **Addons** bölümüne gir.
2. **Add addon** düğmesine bas.
3. Yukarıdaki adresi yapıştır ve **Install**'a bas.

Ya da Stremio yüklü bir cihazda bu bağlantıyı aç:
`stremio://brk094-debug.github.io/trt-addon/manifest.json`

### Nuvio
1. `nuvio.tv/account/addons` sayfasına gir (ya da uygulamada **Settings → Addons**).
2. **Add Addon** düğmesine bas.
3. Yukarıdaki adresi yapıştır ve kaydet.
4. Aynı hesapla giriş yapılan TV ve telefonlara otomatik eşitlenir.

## Kullanım

Kanal **TV** türünde, **TRT** kataloğunda **TRT 1** adıyla görünür. Açınca iki kalite seçeneği çıkar:

| Seçenek | Çözünürlük | Kare hızı | Yaklaşık hız ihtiyacı |
|---|---|---|---|
| TRT 1 · 1440p | 2560×1440 | 50 fps | ~12 Mbps |
| TRT 1 · 1080p | 1920×1080 | 50 fps | ~8 Mbps |

Kaliteler sabittir. Bazı oynatıcılar "otomatik kalite" adresinde en düşük çözünürlükte (360p) takılı kalıyor, bu addon bu sorunu doğrudan yüksek kalite adresini vererek çözer. Takılma olursa 1080p'yi seç.

## Bilinmesi gerekenler

- Bu addon **resmi değildir**, TRT ile bir bağlantısı yoktur. TRT 1 adı, logosu ve yayın içeriği TRT'ye aittir.
- Yayın hakları nedeniyle bazı programlar (özellikle spor karşılaşmaları) **yurt dışından açılmayabilir**. Bu, TRT'nin kendi kısıtlamasıdır.
- TRT yayın adresini değiştirirse addon çalışmayı durdurabilir. Böyle bir durumda [issue](https://github.com/brk094-debug/trt-addon/issues) açabilirsin.

## Dosya yapısı

Addon tamamen statik JSON dosyalarından oluşur ve GitHub Pages üzerinde çalışır, sunucu gerektirmez:

```
manifest.json               addon tanımı
catalog/tv/trt.json         katalog (kanal listesi)
meta/tv/trt_trt1.json       kanal bilgisi
stream/tv/trt_trt1.json     yayın adresleri (1440p, 1080p)
```

Yayın adresi değişirse yalnızca `stream/tv/trt_trt1.json` dosyasını güncellemek yeterlidir.
