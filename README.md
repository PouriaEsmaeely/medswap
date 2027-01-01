![Medswap](docs/cover.jpg)

<div dir="rtl">

# Medswap

پلتفرم معرفی پزشکان جایگزین در فرانسه. پزشک تاریخ غیبتش را ثبت می‌کند و پزشک جایگزین برای همان تاریخ پیدا می‌شود.

**سایت:** [medswap-ten.vercel.app](https://medswap-ten.vercel.app)<br>
**نقش من:** Front-end، با همکاری حسین عبدلی<br>
**تکنولوژی‌ها:** Vue.js، Vite، Tailwind CSS

## این ریپو دو بخش دارد

- **صفحه معرفی (`src/`):** سایت آنلاین بالا، ساخته‌شده با Vue 3
- **برنامه (`medswap-app/`):** نسخه Next.js با SQLite، شامل ثبت غیبت، جستجو، درخواست همکاری، تقویم و پیام‌رسان

</div>

## English

Medswap helps doctors in France find a replacement for the dates they are away. I worked on the front-end together with Hossein Abdoli.

### Run locally

Landing page (Vue 3, Vite):

```bash
npm install
npm run dev
```

Application (Next.js, SQLite) with demo data:

```bash
cd medswap-app
npm install
npm run seed
npm run dev -- -p 3001
```

`npm run seed` resets the local database.

### Credits

This is a fork of [ABDOLI-Hossein/Medswap](https://github.com/ABDOLI-Hossein/Medswap).
