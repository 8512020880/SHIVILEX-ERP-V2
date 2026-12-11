BHARAT BUSINESS ERP - ANDROID APP (OFFLINE)
============================================

Ye poora Android project hai. App internet ke bina chalta hai, data phone me hi rehta hai.

APK BANANE KE 2 TARIKE
----------------------
Tarika 1: GitHub se (Android Studio ki zaroorat nahi)
  1. github.com par free account banayein aur ek naya repository banayein.
  2. Is folder ki SARI files (".github" folder samet) repository me upload karein
     (Add file > Upload files; PC ke browser se folder drag-drop karna aasan hai).
  3. Repository me "Actions" tab kholein > "Build APK" > "Run workflow".
  4. 5-10 minute baad run complete hone par "BharatERP-apk" download karein.
     Zip kholne par app-debug.apk milegi.
  5. Phone me APK install karein (Settings me "Unknown sources / Install unknown apps" allow karna padega).

Tarika 2: Android Studio se
  1. Android Studio me is folder ko "Open" karein.
  2. Menu: Build > Build APK(s).

ICON BADALNA
------------
  - "icon.png" ko apni 512x512 PNG image se replace karein, phir dobara build karein.
    (GitHub wale tarike me build ke waqt sab sizes apne aap ban jate hain.)
  - App ka naam badalna ho to app/src/main/res/values/strings.xml me app_name badlein.

DATA KE BAARE ME
----------------
  - Data app ke andar (phone ki private storage) save hota hai.
  - Backup: app me Data & Backup > Backup dabayein. File phone ke Downloads/BharatERP folder me save hoti hai.
  - Restore / data padhna: Data & Backup > Restore (ya "Data file(s) choose") se backup file chunein.
  - App uninstall ya "Clear data" karne par data hat jata hai, isliye uninstall se pehle Backup zaroor lein.
  - PDF aur Excel Downloads/BharatERP me save hote hain. Share button se WhatsApp wagairah par seedhi bhej sakte hain.

NAYA VERSION
------------
  - app/src/main/assets/index.html wahi app hai. Isme naya version daal kar dobara build karein,
    ya app ke andar Data & Backup > App Update se update file upload karein.
