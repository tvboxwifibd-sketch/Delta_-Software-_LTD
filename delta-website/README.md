# Delta Software LTD — ওয়েবসাইট ও হটস্পট পোর্টাল

ডেল্টা সফটওয়্যার লিমিটেড (রংপুর শাখা) — ফাইবার ইন্টারনেট ওয়েবসাইট + Wi-Fi হটস্পট লগইন পেজ।
সম্পূর্ণ **স্ট্যাটিক সাইট** — কোনো বিল্ড স্টেপ নেই, কোনো npm প্যাকেজ নেই, কোনো এক্সটার্নাল CDN নেই।
লোগো ও ম্যানেজারের ছবি HTML-এর ভেতরেই base64 হিসেবে বসানো, তাই অফলাইনেও পুরো সাইট চলে।

---

## ১. ফাইল ম্যাপ

```
delta-website/
├── index.html          ← মূল ওয়েবসাইট (হোম, প্যাকেজ, স্পিড টেস্ট, কভারেজ, পেমেন্ট, রিভিউ, ম্যানেজার, ফুটার)
├── hotspot/
│   └── index.html      ← Delta Hotspot পোর্টাল (ভাউচার লগইন)
├── assets/
│   ├── manager.webp    ← ব্রাঞ্চ ম্যানেজারের ছবি (মূল কপি, HTML-এ inline করা)
│   └── delta-logo.png  ← লোগো (মূল কপি)
├── vercel.json         ← রুটিং, সিকিউরিটি হেডার, ক্যাশ নিয়ম
├── robots.txt
├── sitemap.xml
├── 404.html
└── README.md
```

| পেজ | URL |
|---|---|
| হোম | `/` |
| হটস্পট পোর্টাল | `/hotspot` |

> `cleanUrls` চালু, তাই `/hotspot/index.html` নয় — `/hotspot` লিখলেই হবে।

---

## ২. Vercel-এ ডিপ্লয় (৩ উপায়)

### উপায় ১ — Vercel CLI (সবচেয়ে দ্রুত)

```bash
cd delta-website
npm i -g vercel
vercel          # প্রিভিউ ডিপ্লয়
vercel --prod   # লাইভ ডিপ্লয়
```

প্রশ্ন আসলে: *Set up and deploy?* → **Y**, *Detected framework* → **Other**, *Build command* → **খালি রাখুন**, *Output directory* → **`.`** ।

### উপায় ২ — GitHub → Vercel (রিপো ইতিমধ্যেই তৈরি)

```bash
cd delta-website
git remote add origin git@github.com:<আপনার-ইউজার>/delta-website.git
git branch -M main
git push -u origin main
```

তারপর [vercel.com/new](https://vercel.com/new) → রিপো সিলেক্ট → Framework Preset: **Other**,
Build Command আর Output Directory **খালি** → **Deploy**।

### উপায় ৩ — ড্র্যাগ অ্যান্ড ড্রপ

[vercel.com/new](https://vercel.com/new) → নিচের *Deploy without Git* → পুরো `delta-website` ফোল্ডার ড্রপ করুন।

---

## ৩. লোকালি চালানো

```bash
cd delta-website
python3 -m http.server 8080
# ব্রাউজার: http://localhost:8080
```

`index.html`-এ ডাবল ক্লিক করলেও চলবে, তবে `/hotspot` লিংকটা তখন কাজ করবে না (সার্ভার লাগবে)।

---

## ৪. পাবলিশের আগে যা বদলাতে হবে

| # | কী | কোথায় |
|---|---|---|
| ১ | **কভারেজ এলাকার লিস্ট** | `index.html` → `var AREAS = [...]` (JS-এ `NOTE:` কমেন্ট আছে) |
| ২ | **গ্রুপ পরিসংখ্যান** (১০০k+ / ৫৩ জেলা / ১৪৯ উপজেলা / ৯৯.৯৯%) | `index.html` → `<div class="stat-row">` — ব্রাঞ্চের একার দাবি না হলে বাদ দিন |
| ৩ | **অফিসের ঠিকানা ও সময়** | `index.html` → ফুটারের `.f-contact` ও ম্যানেজার সেকশন |
| ৪ | **গেটওয়ে** (bKash / Nagad / SSLCommerz) | `index.html` → `.gateways` |
| ৫ | **প্যাকেজের দাম** | `index.html` → প্রতি `.pkg` ব্লকে `.price` |
| ৬ | **হটস্পট ভাউচার রেট** | `hotspot/index.html` → `.plan` |
| ৭ | **হটস্পট লগইন আসল করা** | `hotspot/index.html` → `<form id="vform">`; এখন এটা শুধু ডেমো। MikroTik হটস্পট এন্ডপয়েন্ট বা প্যানেলের `/hotspot/login`-এ POST করুন |
| ৮ | **ডোমেইন** | `sitemap.xml` ও `robots.txt`-এ `https://isp.example.com` বসিয়ে দিন |

স্পিড টেস্টের গজটাও **সিমুলেটেড** — পেজেই সেটা লেখা আছে। আসল করতে আপনার সার্ভারে একটা ফাইল এন্ডপয়েন্ট লাগবে।

---

## ৫. ডিজাইন

- ব্র্যান্ড ব্লু `#14489C`, অ্যাকসেন্ট রেড `#E31E24` — এর বাইরে কোনো রঙ নেই।
- ফন্ট: সিস্টেম বাংলা ফন্ট স্ট্যাক (Hind Siliguri / Noto Sans Bengali / SolaimanLipi) — কোনো Google Fonts কল নেই।
- সব অ্যানিমেশন CSS/JS, লাইব্রেরি ছাড়া; `prefers-reduced-motion` মানে।
- মোট সাইট ~৩৩০ KB (ছবি সহ), কোনো ইমেজ রিকোয়েস্ট নেই।

বিস্তারিত সেকশন-বাই-সেকশন নোট: `DESIGN_NOTES.md` (মূল প্রজেক্টে আছে)।

---

## ৬. কী এই ফোল্ডারে **নেই**

ইচ্ছাকৃতভাবে বাদ দেওয়া হয়েছে —

- কাস্টমারের কোনো ডেটা (`radius_clients.csv`), প্যানেল বা রাউটারের পাসওয়ার্ড, কোনো API key।
- `node_modules`, বিল্ড আর্টিফ্যাক্ট, `.env`।

এই রিপো পাবলিক করলেও কোনো গ্রাহকের তথ্য ফাঁস হবে না।
