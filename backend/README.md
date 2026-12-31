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

## MongoDB Atlas connection troubleshooting

Set `MONGODB_URI` in `backend/.env` to the complete MongoDB Atlas connection string. It must begin with `mongodb+srv://` (or `mongodb://` for a local MongoDB server), for example:

```env
MONGODB_URI="mongodb+srv://YOUR_DB_USER:YOUR_URL_ENCODED_PASSWORD@cluster0.xxxxx.mongodb.net/college_erp?retryWrites=true&w=majority&authSource=admin"
```

Replace the placeholders with the values from Atlas → Database → Connect → Drivers. Use the Atlas **database user**, not your Atlas website login, and URL-encode special characters in the database user's password. `authSource=admin` ensures authentication uses the database where Atlas users are defined, even though the application database is `college_erp`. Do not use a PostgreSQL `postgresql://` URL.

MongoDB's Prisma connector does not support Prisma `Decimal` fields in this project. Numeric percentage, marks, and fee fields are represented as Prisma `Float` values; consider integer paise/cents for strict financial precision in a future refactor.
