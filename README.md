# Curious Idiot (Tone Control) – Android app

## APK kaise banaye (auto)
1. GitHub pe new repo banao.
2. Is zip ko unzip karo aur **andar ki saari files/folders upload karo** — `.github` folder bhi (hidden hota hai, phone me "show hidden files" on karo).
   Agar `.github` upload nahi ho paya: repo me *Add file → Create new file*, naam likho `.github/workflows/build.yml` aur uska content paste karo.
3. Upload/commit hote hi **Actions** tab me "Build APK" apne aap chalne lagta hai (~5 min).
4. Khatam hone par repo ke **Releases** (right side) me `CuriousIdiot.apk` milega — seedha download karke install karo.
   (Backup: Actions → run → Artifacts → `CuriousIdiot-apk`.)

Manual run: Actions → Build APK → Run workflow.

App screen: `app/src/main/assets/index.html` (browser me preview ho jata hai).
