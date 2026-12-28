# শাওলিন ও উশু সাধনা — Android APK বিল্ড করার সবচেয়ে সহজ উপায়

## উপায় ১: পিসিতে Android Studio ছাড়াই (GitHub Actions অটো-APK)
1. GitHub-এ একটি নতুন ফ্রি রিপোজিটরি খুলে এই ZIP-এর ভেতরের সব ফাইল (`.github` ফোল্ডারসহ) আপলোড করো।
2. রিপোজিটরির **Actions** ট্যাবে গিয়ে **"Build Android APK"** ওয়ার্কফ্লো চালু করো।
3. ৩–৪ মিনিট পর শেষ হলে **Artifacts** থেকে সরাসরি **`Shaolin-Wushu-Sadhana-APK`** (`app-debug.apk`) ডাউনলোড করে ফোনে ইনস্টল করে নাও!

## উপায় ২: নিজের পিসিতে Android Studio দিয়ে
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
এরপর **Build > Build Bundle(s) / APK(s) > Build APK(s)** ক্লিক করো।

## উপায় ৩: কোড ছাড়াই ২ মিনিটে PWA → APK
`www/` ফোল্ডারটি `app.netlify.com/drop`-এ আপলোড করে লিংকটি `pwabuilder.com`-এ দিলেই সরাসরি `.apk` ডাউনলোড করতে পারবে।
