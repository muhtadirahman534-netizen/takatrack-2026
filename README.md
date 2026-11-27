# TakaTrack — হিসাবট্র্যাক

বাংলা-প্রথম, অফলাইন-সক্ষম ব্যক্তিগত আয়–খরচ ও সঞ্চয় ম্যানেজার — কোনো অ্যাকাউন্ট বা সার্ভার ছাড়াই।

> OnnoPoth Product Building Competition (Using AI) — ২৭ নভেম্বর ২০২৬। অ্যাপ্রুভড আইডিয়া: **TakaTrack – AI-Powered Personal Finance Management Platform**।

## সমস্যা ও ব্যবহারকারী

অনেক বাংলাভাষী শিক্ষার্থী, ফ্রিল্যান্সার ও ছোট ব্যবসায়ী মাসের আয়–খরচ, বাজেট আর সঞ্চয় নিজের ফোনে সহজে ট্র্যাক করতে পারেন না। ইংরেজি-প্রধান অ্যাপগুলোতে সাইনআপ লাগে, ইন্টারনেট লাগে, আর বাংলা বোঝা কঠিন। **TakaTrack (হিসাবট্র্যাক)** এই সমস্যার সমাধান করে — সম্পূর্ণ বাংলায়, অফলাইনে, নিজের ব্রাউজারেই।

## প্রধান ফিচার

1. **ড্যাশবোর্ড** — ব্যালেন্স, আয়, খরচ ও সঞ্চয় এক নজরে (৳/টাকা)।
2. **লেনদেন ব্যবস্থাপনা** — আয়/খরচ যোগ, সম্পাদনা, মুছে ফেলা, খোঁজা, ফিল্টার ও CSV এক্সপোর্ট।
3. **বাজেট ও সঞ্চয়ের লক্ষ্য** — মাসিক ক্যাটাগরি বাজেট এবং savings goal ট্র্যাকিং।
4. **বাংলা/ইংরেজি + লাইট/ডার্ক থিম** — ভাষা ও থিম টগল; সব ডাটা ব্রাউজারের `localStorage`-এ। অফলাইন AI-সহকারী (rule-based)।
5. **PWA** — ইনস্টল বাটন, অফলাইন ক্যাশে, standalone মোড, Android APK ডাউনলোড (`apk/TakaTrack.apk`)।

## প্রযুক্তি

HTML, CSS, JavaScript (ES6+), Service Worker, Web App Manifest, `localStorage`। কোনো backend/API key প্রয়োজন নেই — তাই `.env` ফাইলের কোনো মান সেট করতে হবে না।

## চালানো ও ডেপ্লয়

```bash
# কোনো build step নেই — স্ট্যাটিক ফাইল
# Vercel: Add New → Project → repo import → Deploy (Framework: Other)
```

লোকালে পরীক্ষা করতে যেকোনো static server ব্যবহার করুন, অথবা `index.html` সরাসরি-browser-এ খুলুন (PWA ইনস্টলের জন্য HTTPS লাগবে)।

## AI টুল কীভাবে ব্যবহার করা হয়েছে

| কাজ | টুল | কীভাবে |
|---|---|---|
| কোড লেখা (HTML/CSS/JS) | OpenCode (Claude) | প্রম্পট দিয়ে মডিউল তৈরি, বাংলা i18n layer, CRUD logic |
| ডিজাইন/থিম | OpenCode (Claude) | গ্রিন প্যালেট, light/dark, mobile-first responsive layout |
| ডিবাগিং | OpenCode (Claude) | console error ও logic bug বিশ্লেষণ ও ফিক্স |
| ডকুমেন্টেশন | OpenCode (Claude) | README, submission text, competition plan |
| (ঐচ্ছিক) UI রিভিউ | ChatGPT / Cursor | স্ক্রিনশট ভিত্তিক পরামর্শ |

## স্ক্রিনশট

> ডেমো/সাবমিশনের জন্য ২টি স্ক্রিনশট `screenshots/` ফোল্ডারে রাখুন, তারপর নিচের লাইনগুলো আনকমেন্ট করুন।

```markdown
![Dashboard](screenshots/dashboard.png)
![Analytics](screenshots/analytics.png)
```

## টিম

- **Muhtadi Rahman** — টিম লিডার (একা অংশগ্রহণ)

## লিংক

- GitHub: https://github.com/muhtadirahman534-netizen/takatrack-2026
- Live (Vercel): _deploy-এর পর এখানে Vercel link দিন_
- Android APK: `apk/TakaTrack.apk`
