# Google AI Studio-এর জন্য Android App তৈরির সম্পূর্ণ নির্দেশনা

তুমি একজন Senior Android Engineer। এই ZIP-এর সম্পূর্ণ source code আগে পরীক্ষা করো। এখানে `app.py`, `br_engine.py`, protobuf ফাইল, `templates/` এবং `assets/` আছে। এটি একটি Python `aiohttp` backend + web dashboard; এটি নিজে Android Studio project নয়।

## লক্ষ্য
এই বিদ্যমান TOM / HAMIM BHAI Guild Bot সিস্টেমের জন্য একটি আসল Native Android অ্যাপ তৈরি করো। অ্যাপটি হবে backend-এর mobile client; Python bot engine-কে Android-এ port বা বাদ দেবে না। Backend আলাদাভাবে Railway/অন্য hosting-এ চলবে। Android অ্যাপ API দিয়ে সেটির সঙ্গে যোগাযোগ করবে।

## প্রথমে source audit
1. ZIP-এর সব ফাইল পড়ে বর্তমান feature, request/response JSON, authentication, session cookie এবং error handling বুঝে নাও।
2. `app.py`-এর route definitions-কে API contract হিসেবে ধরো। পাওয়া route-গুলোর মধ্যে রয়েছে:
   - GET: `/api/ping`, `/api/stats`, `/api/state`, `/api/progress`, `/api/teams`, `/api/clan/info`, `/api/auth/me`, `/api/user/squad_info`, `/api/user/history`, `/api/notices`
   - POST: `/api/logs/clear`, `/api/create_team`, `/api/account/add`, `/api/account/delete`, `/api/account/refresh`, `/api/account/pause`, `/api/account/pause_all`, `/api/account/restart`, `/api/team/action`, `/api/team/delete`, `/api/clan/reset_baseline`, `/api/auth/register`, `/api/auth/login`, `/api/auth/logout`, `/api/user/redeem`, `/api/user/start_guild`, `/api/user/change_password`
   - Admin API: `/api/admin/login`, `/api/admin/coupon/create`, `/api/admin/coupon/delete`, `/api/admin/coupons`, `/api/admin/users`, `/api/admin/user/action`, `/api/admin/credits/add`, `/api/admin/notices`, `/api/admin/notice/create`, `/api/admin/notice/dismiss`, `/api/admin/stats`, `/api/admin/history`, `/api/admin/squads`, `/api/admin/settings`, `/api/admin/bulk`, `/api/admin/logs`
3. উপরোক্ত তালিকা প্রাথমিক route inventory; source-এ থাকা request body, query params, response fields, role checks এবং বাস্তব আচরণ যাচাই না করে কোনো API call বানাবে না। API contract অস্পষ্ট হলে source-এ খুঁজে বের করো; অনুমান করে payload পাঠাবে না।
4. Backend-এ নেই এমন feature বা endpoint তৈরি হয়েছে বলে দাবি করবে না। API অসমর্থিত হলে সুন্দরভাবে “এই ফিচারটি backend-এ নেই” দেখাবে।

## Android প্রযুক্তি
- Kotlin + Jetpack Compose + Material 3।
- MVVM, Repository pattern, Coroutines + Flow।
- Retrofit + OkHttp; JSON serialization backend-এর বাস্তব format অনুযায়ী।
- Android `minSdk` 26 বা যুক্তিসঙ্গত compatible মান।
- Navigation Compose, ViewModel, lifecycle-aware state।
- সব network operation background-এ; loading, empty, success, error state থাকবে।
- Screen rotation ও process recreation-এ গুরুত্বপূর্ণ UI state যথাসম্ভব সংরক্ষণ।
- Clean, compile-ready Android Studio project তৈরি করো; শুধু UI mockup বা pseudo-code নয়।

## App branding ও UI
- App name: `TOM GUILD BOT`
- Header/brand-এ source-এর `HAMIM BHAI` / TOM পরিচিতি সামঞ্জস্য রেখে দেখাবে।
- `assets/logo.png`-কে app launcher icon এবং app-এর logo হিসেবে ব্যবহার করার উপযোগী resource-এ রূপান্তর করো; ছবিটি না থাকলে placeholder বানিয়ে সেটি স্পষ্ট বলবে।
- Premium dark UI: charcoal/black background, warm ivory/gold accent, subtle emerald status accent।
- Mobile-first layout, বড় tap target, readable Bangla/English text, responsive cards।
- Bottom navigation: Home, Guilds/Teams, Accounts, Activity, Profile; Admin role থাকলে Admin section দেখাবে।
- UI-তে সুন্দর loading skeleton/progress indicator, confirmation dialog, snackbar এবং offline/error banner রাখবে।

## প্রয়োজনীয় স্ক্রিন
1. Splash / backend connection check।
2. Login ও Sign Up: backend `/api/auth/login`, `/api/auth/register`, `/api/auth/me`, `/api/auth/logout`-এর বাস্তব contract অনুসারে।
3. Home dashboard: backend সমর্থিত stats, online/status, match/glory summary এবং notices।
4. Guild/Team: team list, create/join/action/delete—শুধু source-এ সমর্থিত operation।
5. Bot Accounts: account list, add, pause/resume, refresh, restart, delete—backend-এর role ও payload মেনে।
6. Activity/History: logs, progress, history।
7. Profile/Settings: account info, password change, redeem code, logout।
8. Admin: users, coupons, credits, notices, settings, squads, logs, bulk action—শুধু authenticated admin-এর জন্য এবং API-তে যেগুলো সত্যিই আছে।

## API ও authentication বাধ্যতামূলক নিয়ম
- প্রথম চালুতে ব্যবহারকারীকে Backend Base URL দিতে দাও; উদাহরণ `https://YOUR-SERVICE.up.railway.app`। কোনো কাল্পনিক production URL hardcode করবে না।
- Base URL Settings-এ edit/test করা যাবে। URL validate করো এবং HTTPS-কে অগ্রাধিকার দাও।
- Backend যেভাবে `session` cookie দেয়, Android-এ OkHttp CookieJar দিয়ে cookie সংরক্ষণ ও পরবর্তী request-এ পাঠাও। `/api/auth/me` দিয়ে session যাচাই করো।
- App restart-এর পর session restore করার আচরণ source-এর cookie/session design অনুযায়ী বাস্তবায়ন করো। Backend session process-memory-তে থাকলে server restart-এ পুনরায় login লাগতে পারে—UI-তে তা handle করো।
- Password, cookie, token, API secret বা admin password source code-এ hardcode করবে না; Logcat-এও লিখবে না। Sensitive session data নিরাপদ storage-এ রাখো।
- Backend-এ থাকা default admin password বা secret-কে Android app-এ কপি করবে না।
- Network failure, timeout, invalid JSON, 401/403, 404, 5xx এবং backend unavailable হলে user-friendly error দেখাও।
- API request/response model source code দেখে নির্ভুলভাবে তৈরি করো। ভুল হলে source-এর সঙ্গে মিলিয়ে সংশোধন করো।
- destructive action-এর আগে confirmation চাইবে।
- কোনো action success দেখাবে না যতক্ষণ না backend success response দেয়।

## Security ও reliability
- Cleartext HTTP default-এ বন্ধ রাখো; developer testing-এর জন্য প্রয়োজন হলে আলাদা debug-only configuration।
- Admin screen শুধু backend-confirmed admin role-এ দেখাবে; UI hide করাই authorization নয়—backend authorization-ই চূড়ান্ত।
- Input validation, duplicate-submit prevention, safe error parsing এবং request cancellation রাখো।
- Backend API-তে প্রয়োজনীয় CORS নেই বলে Android native client-এ CORS bypass করার জন্য WebView ব্যবহার করবে না।
- User data ও credentials অপ্রয়োজনে analytics/logging-এ পাঠাবে না।

## Deliverables
1. সম্পূর্ণ Android Studio project directory।
2. `settings.gradle.kts`, root/app `build.gradle.kts`, `AndroidManifest.xml`, Kotlin source, Compose screens, API client, models, repositories, ViewModels, resources, launcher icon।
3. `README.md`-এ Android Studio-তে open, Gradle sync, build APK, install এবং backend URL সেট করার ধাপ বাংলায় লিখবে।
4. `local.properties`, signing key, secret বা ব্যক্তিগত credential ZIP-এ দেবে না।
5. Project compile করে build error থাকলে ঠিক করবে। শেষে debug APK তৈরি করা সম্ভব হলে APK-ও দেবে; না পারলে নির্ভুল build command দেবে।
6. Backend source-এ প্রয়োজনীয় API/bug fix থাকলে আলাদা তালিকা দেবে; বিদ্যমান backend behavior নীরবে পরিবর্তন করবে না।

## কাজের পদ্ধতি
- প্রথমে সম্পূর্ণ source audit করো, তারপর API contract ও feature matrix তৈরি করো।
- এরপর Android project তৈরি করো; শুধু পরিকল্পনা দিয়ে থেমে যেও না।
- প্রতিটি screen বাস্তব API-র সঙ্গে wire করো। Fake/demo data production UI-তে দেখাবে না।
- প্রয়োজনীয় তথ্য source-এ না থাকলে স্পষ্টভাবে প্রশ্ন করো; credential বা password চাইবে না।
- শেষ উত্তরে কোন কোন ফিচার কাজ করছে, কোনগুলো backend-নির্ভর/অসমর্থিত, build করার নিয়ম এবং APK কোথায় আছে তা জানাও।
