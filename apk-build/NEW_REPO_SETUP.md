# MISKAT WIRE Version 4.3 (V4.3) — নতুন GitHub Account, নতুন Repository ও Release APK গাইড

## ১. AI Studio-তে অ্যাপ Publish করুন (সবচেয়ে জরুরি)
1. AI Studio-র উপরের ডানদিকের **Publish** বাটনে ক্লিক করে নতুন **V4.3** ভার্সনটি লাইভ করুন।
2. লাইভ সার্ভার URL: `https://mishkat-bd-8900.ai.studio`
3. Publish না করলে APK পুরোনো সার্ভার লোড করবে এবং নতুন **Social Media → TikTok** API রুটগুলো পাবে না।

## ২. (ঐচ্ছিক) TikTok Account Login Kit (OAuth 2.0 + PKCE) সেটআপ
> নোট: Android APK-তে ইন-অ্যাপ TikTok এবং যেকোনো পাবলিক TikTok ভিডিও লিংক প্লেয়ার কোনো Key ছাড়াই কাজ করে। নিজের TikTok প্রোফাইল ও ভিডিও তালিকা কানেক্ট করতে চাইলে:
1. [TikTok Developer Portal](https://developers.tiktok.com/)-এ একটি App তৈরি করুন এবং **Login Kit** ও **Display API** যুক্ত করুন।
2. **Redirect URI** হিসেবে নিচের ২টি URL যোগ করুন:
   - Development URL: `https://ais-dev-i554vvxtxnpuiq4exnal2i-243572886018.asia-east1.run.app/auth/callback`
   - Shared/Deployed URL: `https://ais-pre-i554vvxtxnpuiq4exnal2i-243572886018.asia-east1.run.app/auth/callback`
3. AI Studio → **Settings → Secrets**-এ সেট করুন:
   - `TIKTOK_CLIENT_KEY` — আপনার TikTok App Client Key
   - `TIKTOK_CLIENT_SECRET` — আপনার TikTok App Client Secret
   - (ঐচ্ছিক) `TIKTOK_SCOPES` — ডিফল্ট `user.info.basic,user.info.profile,user.info.stats,video.list`

## ৩. নতুন GitHub Account ও সম্পূর্ণ নতুন Repository সেটআপ
1. নতুন GitHub Account খুলে লগইন করুন।
2. **New repository** → নাম দিন যেমন `miskat-wire-v4-3` → **Create repository**।
3. AI Studio থেকে প্রজেক্টের সম্পূর্ণ Source Code নতুন Repository-তে Push/Sync করুন।
4. **গুরুত্বপূর্ণ:** AI Studio sync অনেক সময় `.github/workflows/` ফোল্ডার বাদ দেয়। তাই GitHub-এ ম্যানুয়ালি:
   - **Add file → Create new file** → নাম দিন: `.github/workflows/build-apk.yml`
   - `apk-build/build-android-apk.yml` ফাইলের সম্পূর্ণ কনটেন্ট কপি করে পেস্ট করুন এবং **Commit** করুন।

## ৪. (ঐচ্ছিক কিন্তু স্থায়ী আপডেটের জন্য সুপারিশকৃত) Release Signing Keystore Secrets
GitHub Repo → **Settings → Secrets and variables → Actions → New repository secret**:
- `KEYSTORE_BASE64`: আপনার `.jks`/`.keystore` ফাইলের base64 স্ট্রিং
- `KEYSTORE_PASSWORD`: Keystore password
- `KEY_ALIAS`: Key alias
- `KEY_PASSWORD`: Key password
*(এগুলো না দিলেও Workflow স্বয়ংক্রিয়ভাবে একটি নিরাপদ temporary release keystore তৈরি করে signed, installable APK বানাবে—তবে ভবিষ্যতে আপডেট আগের APK-এর ওপর ইনস্টল করতে চাইলে স্থায়ী keystore সেভ করে রাখা ভালো।)*

## ৫. (ঐচ্ছিক) Background Push Notification (FCM)
- GitHub Secret `GOOGLE_SERVICES_JSON`: `com.miskatwire.chat`-এর `google-services.json`।

## ৬. MISKAT WIRE v4.3 Signed Release APK Build ও Download
1. GitHub Repo → **Actions** ট্যাব → **Build MISKAT WIRE APK v4.3 (Release)** নির্বাচন করুন।
2. **Run workflow** ক্লিক করুন (URL: `https://mishkat-bd-8900.ai.studio`)।
3. Build ও signature verification সফল হলে **Artifacts** থেকে **`MISKAT-WIRE-v4.3-Release-APK`** ডাউনলোড করে unzip করুন।
4. ভেতরে পাবেন: **`MISKAT-WIRE-v4.3-release.apk`** (`versionName: 4.3`, `versionCode: 431+`, signed release build)।

## ৭. ফোনে V4.3 টেস্ট চেকলিস্ট
1. **Settings → Social Media → TikTok**:
   - **Open TikTok In-App** ট্যাপ করলে অ্যাপের ভিতরেই ফুল-স্ক্রিন TikTok খুলছে কিনা এবং `‹ Back` / `✕` চাপলে সরাসরি MISKAT WIRE-এ ফিরছে কিনা যাচাই করুন।
   - যেকোনো পাবলিক TikTok ভিডিও লিংক পেস্ট করে **Play** চাপলে অ্যাপের ভিতরেই অফিসিয়াল প্লেয়ার চালু হচ্ছে কিনা দেখুন।
   - (Secrets সেট করার পর) **Connect TikTok Account** দিয়ে প্রোফাইল ও ভিডিও তালিকা দেখুন।
2. **পুরোনো সব ফিচার:** Chat, Login, Biometric Chat Lock, Privacy (`Everyone`/`My Contacts`/`Nobody`), Blue Seen Ticks, First-Emoji Send, Exact Last Seen, Voice/Video Call, Reaction, Notifications এবং Back Button আগের মতোই কাজ করছে কিনা যাচাই করুন।
