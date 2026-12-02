BDR AI Assistant — Android project

এটি আপনার দেওয়া Cloud Run ওয়েব অ্যাপকে Android WebView অ্যাপের মধ্যে খোলে।
এটি এখনো APK নয়; Android Studio দিয়ে Build করতে হবে।

Build করার নিয়ম:
1. Android Studio ইনস্টল করুন।
2. এই ZIP Extract করুন।
3. Android Studio > Open > Extract করা BDR_AI_Assistant_Android ফোল্ডার নির্বাচন করুন।
4. Gradle Sync শেষ হতে দিন।
5. Build > Build Bundle(s) / APK(s) > Build APK(s) চাপুন।
6. APK তৈরি হলে ফোনে ইনস্টল করে পরীক্ষা করুন।

গুরুত্বপূর্ণ:
- অ্যাপটি চালাতে ইন্টারনেট লাগবে।
- মূল ওয়েবসাইটের Cloud Run cookie/security authentication বাধা থাকলে প্রথমে Chrome-এ ওয়েবসাইট খুলে cookie permission/authentication সম্পন্ন করতে হতে পারে।
- এই প্রজেক্টটি ওয়েব অ্যাপের Android wrapper; AI-এর backend বা Gemini API এতে নতুন করে তৈরি করা হয়নি।
- Google Play Store-এ দেওয়ার আগে privacy policy, app content, testing, signing এবং Play Console-এর নিয়ম পূরণ করতে হবে।

GitHub দিয়ে ফোন থেকে APK build:
1. GitHub-এ New repository তৈরি করুন (Public বা Private)।
2. ZIP Extract করা ফোল্ডারের ভেতরের সব ফাইল ও .github ফোল্ডার repository-তে upload করুন।
   খেয়াল রাখবেন: app, .github, build.gradle, settings.gradle ফাইলগুলো repository root-এ থাকবে।
3. Repository > Actions খুলুন। "Build BDR AI Assistant APK" workflow বেছে Run workflow চাপুন।
4. কাজ শেষ হলে workflow run-এর নিচে Artifacts থেকে BDR-AI-Assistant-debug-apk ডাউনলোড করুন।
5. ZIP extract করে app-debug.apk ইনস্টল করুন।

প্রথম build-এর জন্য GitHub Actions চালু থাকতে হবে। এটি debug APK; Play Store release signing নয়।
