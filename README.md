# DataBridge

A reporting tool for marketing agencies: data from several sources, one report per client.

<img src=".github/assets/poster.svg" width="100%" alt="DataBridge. A reporting tool for marketing agencies: data from several sources, one report per client. Describe the sources of a client: ads, web statistics, orders. A pipeline cleans them and compares ad figures with real orders. The agency sends a report in its own colours.">

## How it works

1. Describe the sources of a client: ads, web statistics, orders.
2. A pipeline cleans them and compares ad figures with real orders.
3. The agency sends a report in its own colours.

## What is inside

- Separate spaces for each agency and client
- Pipelines with their steps and logs
- Dashboards, goals, alerts and report templates
- Scheduled reports and activity history

## Good to know

A demo with prepared data. The connections to Meta Ads, Google Ads and Analytics are drawn in the interface but not connected to the real services.

## Run it

```bash
npm install
echo DATABASE_URL="postgresql://user:password@localhost:5432/app" > .env
npx prisma db push
npm run db:seed
npm run dev        # http://localhost:3000
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Next.js, Prisma, PostgreSQL, Tailwind CSS.

Read more: [Architecture](ARCHITECTURE_BLUEPRINT.md).

---

Made by [Selma Haci](https://github.com/selmahacii).
