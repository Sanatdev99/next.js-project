# Next.js Invoices Dashboard

Admin dashboard for managing invoices and customers, built with the Next.js App Router while working through the official Next.js course.

## Features

- **Dashboard layout** with a side navigation that highlights the active page
- **Invoices and customers pages** using nested routes
- **Invoice status badges** (paid or pending)
- **Typed data models** for invoices, customers and revenue
- **Optimized fonts** with `next/font`

## Tech stack

- Next.js (App Router) and TypeScript
- React
- Tailwind CSS
- Heroicons and clsx

## Project structure

```
app/
  dashboard/
    customers/   Customers page
    invoices/    Invoices page
    layout.tsx   Dashboard layout with side navigation
  lib/           Data types, placeholder data, status badge
  ui/            Logo, fonts, navigation components
```

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Author

Built by [Sanat Abdalov](https://www.linkedin.com/in/sanat-abdalov-03b488192). Portfolio: [sanatdev99.github.io](https://sanatdev99.github.io)
