# College ERP — Backend (MongoDB Atlas)

## Quick start
```bash
npm install
# Copy .env.example to .env and set MONGODB_URI + JWT secrets
npm run db:generate
npm run db:push
npm run seed
npm run dev
```

Server: `http://localhost:3000`
Health: `http://localhost:3000/health`

## MongoDB Atlas setup
1. Create a MongoDB Atlas cluster and database user.
2. Add your IP address under Network Access.
3. Copy the Node.js driver URI and set `MONGODB_URI` in `.env`.
4. URL-encode special characters in the password.
5. Run `npm run db:generate` and `npm run db:push` to generate Prisma Client and create/update collections and indexes.

MongoDB Atlas supports the transactions used by the application. The removed SQL migration folder was PostgreSQL-specific; use `prisma db push` for this MongoDB schema.

## Environment
See `.env.example` for all settings. Redis, SMTP and Cloudinary are optional integrations. Keep real credentials out of source control.

## Demo accounts
| Role | Email | Password |
|---|---|---|
| Admin | admin@college.edu | Admin@123 |
| Teacher | teacher@college.edu | Teacher@123 |
| Student | student@college.edu | Student@123 |
| Accounts | accounts@college.edu | Accounts@123 |

Change demo passwords before production use.
