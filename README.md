# Lesi Iskole — PayHere policy website

A separate React + Vite website with public pages for About, Contact, Refund & Return Policy, Privacy Policy, and Terms & Conditions.

## 1. Configure company details
Edit `src/siteConfig.js` before publishing. Replace every `REPLACE_...` value with verified company information:
- official company name exactly as shown on the Certificate of Incorporation
- business email and telephone number
- registered/business address
- support hours (if applicable)

Do not submit the site to PayHere while placeholders remain.

## 2. Run locally
```bash
npm install
npm run dev
```

## 3. Build
```bash
npm run build
```

## 4. Deploy to Vercel
1. Push this folder to a new GitHub repository.
2. Import that repository into Vercel.
3. Framework preset: Vite (usually detected automatically).
4. Build command: `npm run build`
5. Output directory: `dist`
6. Deploy, then connect your chosen domain in Vercel.

## Public policy URLs
- `/refund-policy`
- `/privacy-policy`
- `/terms-and-conditions`
- `/about`
- `/contact`

## Important policy review
The policy text is a practical starting draft based on a digital education/LMS business. Review it against your actual course access rules, refund practices, data flows, retention periods, payment provider setup, and applicable Sri Lankan legal requirements before publishing. Never claim that data is collected, stored, shared, or deleted in a way that does not match your actual systems.

The website does not process payments. PayHere checkout and payment verification must remain in your existing application/backend integration.
