# Pocket Billionaire: Derleme Rehberi

Önce Node.js (LTS) kur, sonra bu klasörde `npm install` çalıştır.

## Windows (.exe)
Windows bilgisayarda:
    npm run build:win
Çıktı `dist/` klasöründe: kurulum dosyası (Setup .exe) ve taşınabilir (portable) .exe.
Denemek için: `npm start`

## Logo ve ikon
Uygulama ikonu `build/icon.ico` (Windows) ve `resources/icon.png` (Android/iPhone) dosyalarında, Pocket Billionaire logosudur. Electron'un varsayılan ikonu kullanılmaz.
Android ve iPhone ikonlarını ve açılış görselini oluşturmak için, `cap add` komutlarından SONRA şunu çalıştır:
    npm run icons

## Android (.apk)
Android Studio ve JDK gerekir.
    npx cap add android
    npx cap sync android
    npx cap open android
Android Studio'da: Build > Build Bundle(s) / APK(s) > Build APK(s).
Mağazaya yüklemek için Build > Generate Signed Bundle (.aab) kullan.

## iPhone (.ipa)
Sadece Mac + Xcode ile yapılır. Apple hesabı gerekir (kendi cihazında denemek için ücretsiz hesap yeterli, App Store için ücretli Developer hesabı).
    npx cap add ios
    npx cap sync ios
    npx cap open ios
Xcode'da Signing & Capabilities kısmından takımını seç, sonra Product > Archive > Distribute App ile .ipa al.

## Oyunu güncellemek
`www/index.html` dosyasını değiştir, sonra `npx cap sync` çalıştır.
