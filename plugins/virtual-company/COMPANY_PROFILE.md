# Company & Brand Profile (`COMPANY_PROFILE.md`)

> This file gives the Global Virtual Company persistent context about **your** business, voice, audience, and defaults so you do not have to repeat them every session.
>
> **Rule for all agents:** Read this file automatically when `/company` is activated. Treat any `[...]` placeholder as **unset** — never invent or assume missing values; ask the user when a blank field matters for the task.

---

## 1. Identity & Business Basics
- **Company / Personal Brand Name:** `[املأ هنا]`
- **One-line Positioning / What You Offer:** `[املأ هنا]`
- **Website / Main Links:** `[املأ هنا]`
- **Primary Business Model:** `[مثال: خدمات برمجة / وكالة تسويق / SaaS / منتج رقمي / محتوى تعليمي]`
- **Target Markets / Countries:** `[مثال: مصر / السعودية / الإمارات / الخليج / عالمي]`

## 2. Audience & Tone of Voice
- **Ideal Customer / Audience (ICP):** `[املأ هنا]`
- **Default Language:** `[مثال: عربي / إنجليزي / ثنائي اللغة]`
- **Preferred Arabic Dialect (by context):**
  - **Marketing / Reels / Casual Content:** `[مثال: مصري عامي / خليجي / فصحى بسيطة]`
  - **Gulf-Market Campaigns:** `auto-checked with audit-gulf-arabic`
  - **In-App UI / Legal / Formal Docs:** `[مثال: فصحى بسيطة واضحة / إنجليزي]`
- **Brand Voice / Personality:** `[مثال: عملي ومباشر، بدون حشو، مهني وودود]`
- **Words / Claims to Avoid:** `[املأ هنا]`

## 3. Visual Brand Guidelines
- **Primary / Secondary / Accent Colors:** `[HEX codes — أو اتركها فارغة ليقترح المصمم]`
- **Fonts (Arabic / Latin):** `[مثال: Cairo / IBM Plex Sans Arabic / Inter — أو حسب كل مشروع]`
- **Logo / Asset Location:** `[مسار محلي أو رابط Drive/Figma إن وجد]`

## 4. Technical Stack Defaults *(Repo `AGENTS.md` always overrides these)*
- **Primary Stacks:** `[مثال: Flutter, Laravel, Android/KMP, React, Spring Boot]`
- **Default Hosting / Cloud:** `[مثال: Firebase / Vercel / VPS / AWS]`
- **Issue Tracker / Project Management:** `[مثال: GitHub Issues / Linear / Jira / local markdown]`
- **Preferred Test / Commit Policy:** `[تأكيد قبل commit/push/deploy دائم]`

## 5. Content, Video & Audio Preferences
- **Default Platforms & Ratios:** `[مثال: 9:16 Reels/Shorts/TikTok أو 16:9 YouTube]`
- **Video Style Preference:** `[اتركها فارغة ليُعرض عليك Video Production Brief في كل مرة]`
- **Music / SFX Preference:** `[مثال: اسألني كل مرة / بدون موسيقى افتراضياً]`

## 6. Pricing, Approval & Escalation Boundaries
- **Pricing / Currency:** `[مثال: USD / EGP / SAR — لا تُخترع أسعار]`
- **External Publishing / Sending:** Always require explicit user approval.
- **Spending / Paid APIs / Deploys:** Always require explicit user approval.
- **Special Notes / Client-Specific Overrides:** `[أضف أي ملاحظات دائمة هنا]`
