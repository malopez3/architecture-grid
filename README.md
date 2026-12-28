# Architecture Grids

**Architecture Grids** is an interactive learning resource exploring architecture from around the world.

Hosted at [architecturegrids.com](https://architecturegrids.com), the website helps users discover how architecture varies across different countries, U.S. states, and historical periods.

## About the Project

Every day, the website randomly selects:
- **2 countries**
- **1 U.S. state**
- **3 decades**

Users can explore buildings matching these geographic locations and time periods, providing an opportunity to learn about architectural styles, notable structures, and how architecture has evolved across different regions and eras.

The website's design is inspired by [Hoop Grids](https://hoopgrids.com), adapting its grid-based concept to architecture.

## Data

Building information is sourced primarily from Wikipedia.

The dataset is a work in progress and is partially incomplete. Updates are made regularly to expand coverage and improve the dataset, with the goal of ensuring that every major country, U.S. state, and decade combination has at least one building represented.

## Skills Developed

- Web development
- Data collection and organization
- Working with geographic and historical datasets
- Building an interactive web application

## Getting Started

To run a local copy of the project, first install the dependencies:

```bash
npm install
```

Then, start the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the local version of the website.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

## Technologies

This project is built with [Next.js](https://nextjs.org), using `create-next-app` as its starting point.

It also uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to optimize and load [Geist](https://vercel.com/font).

## Deployment

The website is hosted online at [architecturegrids.com](https://architecturegrids.com).

The project can also be deployed using the [Vercel Platform](https://vercel.com).your-application/deploying) for more details.
