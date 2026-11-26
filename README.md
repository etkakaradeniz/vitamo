# Vitamo — GitHub Pages

## Yayınlama
1. ZIP dosyasını aç. İçindeki dosyaları `vitamo-app` adlı **Public** GitHub repository’sinin köküne yükle (Add file → Upload files). Eski test index.html dosyasının üzerine yazılabilir. ZIP dosyasının kendisini yükleme.
2. Commit changes ile main dalına kaydet.
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. Pages ekranında yayımlanan adresi aç; Enforce HTTPS etkin olsun.
5. Gizli pencerede siteyi, dil geçişlerini ve politika bağlantılarını kontrol et.

## App Store Connect
Örnek taban URL: `https://KULLANICIADI.github.io/vitamo-app/` (kendi gerçek Pages adresini kullan).
- Privacy Policy URL: `privacy-en.html` (İngilizce; Türkçe: `privacy-tr.html`). Her ikisinde de dil geçişi vardır.
- Support URL: `support-en.html` veya `support.html` (Türkçe).
- Marketing URL: ana sayfa; İngilizce `index-en.html`.
- User Privacy Choices URL: `data-deletion-en.html` veya `data-deletion.html` (Türkçe).
- Terms: `terms-en.html` veya `terms-tr.html`; Apple Standard EULA bağlantısı.

## Yayın öncesi doğrulama
- Uygulama 1.0 Build 2 içindeki Türkçe ve İngilizce v150.legal metinleri temel alınmıştır; kaynakta bulunan destek e-postası kullanılmıştır.
- Destek adresinin çalıştığını ve geliştiricinin/veri sorumlusunun gerçek hukuki adı ile gerekli iletişim/adres bilgilerinin gizlilik sayfalarına eklenmesi gerekip gerekmediğini doğrula. Yasal kimlik/adres bilgisi bize verilmediği için uydurulmadı.
- Gerçek sağlayıcı sözleşmelerini, veri işleme/aktarım hukuki dayanaklarını, saklama sürelerini, çocukların verilerine ilişkin gereklilikleri ve yerel mevzuatı doğrula; gerekirse iki dilde politika metnini güncelle. Bu paket hukuki uygunluk garantisi değildir.
- Uygulama içi politika URL’sini istersen gerçek yayın adresiyle `VitamoPrivacyPolicyURL` Info.plist anahtarı üzerinden sonraki build’de bağlayabilirsin. Bu web paketi uygulamanın kodunu değiştirmez.
- Site yalnızca HTML, CSS ve iki Vitamo görseli içerir; uygulama kaynakları, Firebase yapılandırmaları, API anahtarları ve kullanıcı verileri dahil değildir.
