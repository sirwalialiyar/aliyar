# Aliyar Platform — Next.js starter

A responsive multi-purpose platform UI prototype built with Next.js, React and TypeScript.

## Included in this starter
- Dashboard shell with responsive sidebar
- English, Persian and Pashto interface switching
- Dark/light appearance switching
- AI workspace mock UI
- Private messaging mock UI
- Files/projects, marketplace and wallet screens
- Admin control-center mock UI
- Settings screen

## Run locally
1. Install Node.js 20.9 or newer.
2. Extract this folder.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open `http://localhost:3000`.

## Important implementation status
This is a front-end starter/prototype. Demo interactions are local to the browser and are not real authentication, AI inference, messaging, file storage, notifications, payments, or admin authorization.

Before production, connect a backend (for example Supabase or a custom API), implement server-side authentication and role-based access, secure file storage, real-time messaging, notification delivery, payment-provider integration, audit logging, rate limits, backups and security monitoring. Never trust client-side role checks for admin access. Configure secrets only in server-side environment variables.

## Deployment
The app can be deployed to a Next.js-compatible host. Add a custom domain later through the hosting provider's domain settings; the app itself does not depend on a purchased domain.
