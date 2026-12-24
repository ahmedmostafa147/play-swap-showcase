![PlaySwap](docs/banner.jpg)

# PlaySwap

A platform where Android developers test each other's apps to meet Google Play's closed testing requirement: 12 testers for 14 days in a row. Arabic, right to left.

**بلاي سواب: منصة لمطوّري أندرويد يختبروا تطبيقات بعض عشان يعدّوا شرط الـ 12 مختبِر لمدة 14 يوم.**

**Live:** [playswap.online](https://playswap.online)

> The source code is private; this page shows what the product does.

## Screens

| Desktop | Mobile |
|---|---|
| <img src="docs/home.jpg" width="620" alt="Home page on desktop"> | <img src="docs/home-mobile.jpg" width="200" alt="Home page on mobile"> |

## How it works

1. A developer signs up, earns points by testing other apps, and spends points to publish their own.
2. Testers join an app and send proof every day: two screenshots and feedback.
3. The app owner accepts or rejects each day. Rejected days can be disputed.
4. After 12 testers finish 14 days, the campaign is complete.

## Engineering

- Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Supabase
- **Points as a ledger:** every grant and deduction is a row, and the balance is always calculated from those rows
- **Rules live in the database:** joining, daily approval, rewards and payments run as Postgres functions, so a double click cannot pay twice
- **Row Level Security on every table**, with a test suite that attempts every write a browser could make with the public key
- A separate admin dashboard for reviewing apps, payments and disputes
