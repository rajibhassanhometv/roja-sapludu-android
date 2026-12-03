# রোজার সাপ-লুডু — Android APK প্রজেক্ট

এই প্রজেক্টে আপনার HTML গেমটি (`app/src/main/assets/index.html`) সম্পূর্ণভাবে যুক্ত করা হয়েছে।

## পদ্ধতি ১: Android Studio দিয়ে সরাসরি APK তৈরি
1. এই ZIP ফাইলটি Extract করুন।
2. **Android Studio** খুলে **Open** সিলেক্ট করে ফোল্ডারটি খুলুন।
3. Gradle Sync শেষ হলে মেনু থেকে **Build → Build Bundle(s) / APK(s) → Build APK(s)** ক্লিক করুন।
4. তৈরি হওয়া `app-debug.apk` ফাইলটি ফোনে পাঠিয়ে ইনস্টল করুন।

## পদ্ধতি ২: কম্পিউটারে Android Studio না থাকলে (GitHub Actions দিয়ে ফ্রি APK)
1. GitHub-এ একটি নতুন Repository তৈরি করে এই ফাইলগুলো আপলোড করুন।
2. Repository-এর **Actions** ট্যাবে যান এবং **Build Android APK** workflow চালান (অথবা কোড push করলেই অটো চলবে)।
3. ২ মিনিট পর **Artifacts** সেকশন থেকে সরাসরি `app-debug.apk` ডাউনলোড করুন!

## কমান্ড লাইন দিয়ে (Gradle ইনস্টল থাকলে)
```bash
gradle assembleDebug
```
APK পাওয়া যাবে: `app/build/outputs/apk/debug/app-debug.apk`
