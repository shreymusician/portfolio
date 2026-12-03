# Shreyas R S: Personal Portfolio

My portfolio site, covering my story, projects, certifications and GitHub activity.

**Live:** https://portfolio-ebon-theta-cfoy6f6wkc.vercel.app

## Features

- Public pages for about, projects, certifications and GitHub activity
- Password-protected admin area to add and edit projects and certifications
- GitHub and YouTube data pulled through their APIs
- Animations with Framer Motion
- SEO basics: sitemap, robots file and Open Graph image

**Stack:** Next.js, React, TypeScript, MongoDB, NextAuth, Cloudinary, Framer Motion, Zod

## Run it

```bash
npm install
npm run db:init
npm run dev
```

Set these in `.env.local`: `MONGODB_URI`, `MONGODB_DB_NAME`, `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH`, `GITHUB_USERNAME`, `GITHUB_PAT`, `YOUTUBE_API_KEY`, `YOUTUBE_CHANNEL_ID`, `NEXT_PUBLIC_SITE_URL`, plus the NextAuth and Cloudinary settings.

<details>
<summary>Earlier README</summary>

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.


</details>
