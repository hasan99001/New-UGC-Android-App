# Unique Gadget Collection (UGC) — Orange Edition

এটি আপনার দেওয়া Android WebView দোকান-ম্যানেজমেন্ট অ্যাপের আপডেটেড সোর্স প্রজেক্ট। বিদ্যমান পণ্য/স্টক, বিক্রি, কাস্টমার, বকেয়া, মেমো, রিপোর্ট, প্রিন্টার এবং JSON ব্যাকআপ/রিস্টোর ফিচার রেখে মোবাইল UI-তে কমলা-সোনালি/ক্রিম থিম, কার্ড, দ্রুত অ্যাকশন ও নিচের ৪-আইটেম নেভিগেশন যোগ করা হয়েছে।

## Build
1. Android Studio-তে প্রজেক্ট ফোল্ডার Open করুন।
2. Gradle Sync শেষ হলে Build → Build APK(s) চাপুন।
3. `app/build/outputs/apk/debug/app-debug.apk` ফাইল ফোনে ইনস্টল করুন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- এই পরিবেশে Android SDK/Gradle build চালিয়ে APK তৈরি বা বাস্তব ফোনে পরীক্ষা করা যায়নি।
- UI-টি আপনার দেওয়া রেফারেন্সের কমলা/ক্রিম ভিজ্যুয়াল ভাষা অনুসরণ করে; তবে আপনার আসল অ্যাপটি দোকান-ম্যানেজমেন্ট অ্যাপ, তাই রেফারেন্সের consumer shopping app-এর wishlist/product category/product detail/cart screen হুবহু নয়।
- Google Drive OAuth/automatic sync যুক্ত নয়; ক্লাউড ব্যাকআপে Android document picker দিয়ে JSON ফাইল সংরক্ষণ হয়।
- Bluetooth printer compatibility প্রিন্টারের মডেল/firmware অনুযায়ী পরীক্ষা করতে হবে।
- প্রথমবার চালু হলে অ্যাডমিন পাসওয়ার্ড সেট করুন।
