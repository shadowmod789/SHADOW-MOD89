# TOM GUILD BOT — Android preparation

এই ZIP-এ মূল Python `aiohttp` backend এবং web dashboard রয়েছে। এটি সরাসরি Android Studio project বা APK নয়।

## Google AI Studio-তে ব্যবহার
1. ZIP extract করে সম্পূর্ণ project/source Google AI Studio-তে upload করো (যদি একবারে সব ফাইল নেওয়া না যায়, folder/file batch-এ দাও)।
2. `ANDROID_APP_PROMPT_BN.md` খুলে সম্পূর্ণ নির্দেশনা কপি করে AI Studio-তে দাও।
3. AI Studio-কে অবশ্যই source audit করে Kotlin/Jetpack Compose Android Studio project তৈরি করতে বলবে।
4. তৈরি Android project Android Studio-তে খুলে Gradle Sync করে Build > Build APK(s) চালাও।

## গুরুত্বপূর্ণ
- Python backend আলাদাভাবে Railway বা অন্য hosting-এ deploy করে চালু রাখতে হবে।
- Android অ্যাপ backend-এর API client হবে; এই ZIP একা APK তৈরি করে না।
- Backend Base URL অ্যাপের Settings-এ বসাতে হবে।
- API route-এর তালিকা prompt-এ দেওয়া হলেও request/response schema source code থেকে যাচাই করা আবশ্যক।
- Admin password, API token বা ব্যক্তিগত credential Android source code-এ hardcode করবে না।
