# Doc Verify

A Next.js and TypeScript prototype for academic document verification, developed for Smart India Hackathon.

## Explore the portals

Start at the portal selector and choose a role. Students, institutes, companies, government users and administrators each have a separate dashboard.

The [application component](src/pages/_app.tsx) tracks the selected portal and signed-in user in React state. Treat the sign-in flow as a UI demonstration. Use sample data only.

## Run locally

Install Node.js and npm, then run these commands from the repository root.

```sh
npm install
npm run dev
```

Open [localhost on port 3000](http://localhost:3000). Run `npm run lint` to check the code or `npm run build` to create a production build.
