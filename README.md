# Aurex Motors

A concept landing page for an imaginary electric car brand, with a 3D car you can look at in different finishes.

## What it does

- Shows a 3D car in the browser.
- Lets visitors pick a finish and read the specs.
- Takes preorders through a form and saves the name, email and chosen model.

Aurex Motors is a design concept, not a real company.

## Stack

React, Vite, TypeScript, Tailwind CSS and Three.js (React Three Fiber) on the front. Express, PostgreSQL and Drizzle on the back.

## Run it

You need a PostgreSQL database. Set `DATABASE_URL` in your environment, then:

```bash
npm install
npm run db:push   # creates the tables
npm run dev       # http://localhost:5000
```

For production, use `npm run build` and `npm start`.
