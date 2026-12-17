# LarsunLab Full-Stack Platform

Multi-portal web platform for **LarsunLab**, consisting of a **Next.js 16** public portal (`larsunlab_userpage/`), a **Next.js** admin dashboard (`larsunlab_adminpage/`), and a **Node.js + Prisma** backend (`backend/`).

## Tech Stack

- Next.js 16 & React 19 (TypeScript)
- Tailwind CSS & Framer Motion
- Node.js (ESM) & Prisma ORM

## Project Structure

- `larsunlab_userpage/` — Public Next.js web interface (`larsun-ui`)
- `larsunlab_adminpage/` — Admin Next.js portal (`larsun-admin`)
- `backend/` — Node.js API, Prisma schema, and admin seed scripts

## Getting Started

```bash
git clone https://github.com/krishna-tech1/larsunlab-platform.git
cd larsunlab-platform/backend && npm install && npm run dev
cd ../larsunlab_userpage && npm install && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
