# brk-releases

BRK Products merkezi güncelleme deposu (brief: 00-SISTEM-NASIL-CALISIYOR).

- **Durum kartları** (release asset, sabit URL): `releases/latest/download/<urun>-version.json`
- **Remote config** (bu branch, raw URL): `cozai-config.json` — zip dağıtmadan kural/flag güncellemesi

Uygulamalar buradan okur; insanlar brkproducts.com'a bakar.

## Güncelleme yayınlama (Coz.ai)

1. Yeni extension zip'ini hazırla, sha256 al.
2. `cozai-version.json` içinde `latest` + `min_version` + `sha256` güncelle.
3. Aynı `stable` release üzerine asset'leri değiştir:
   `gh release upload stable cozai-version.json cozai-extension.zip --clobber -R taskinkaan/brk-releases`

`min_version` = bu sürümün altındaki herkes kilitlenir (force).
