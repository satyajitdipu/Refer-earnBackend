# Refer & Earn – Backend

The API behind a "refer a friend to a course" page. It saves referrals to MySQL and lists them back to the front end ([Refer-earnFrontend](https://github.com/satyajitdipu/Refer-earnFrontend)).

## Stack

Node.js, Express, Prisma ORM, MySQL.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/referrals` | Returns every referral |
| `POST` | `/api/referrals` | Saves a new referral |

`POST` body:

```json
{
  "referrerName": "Asha",
  "referrerEmail": "asha@example.com",
  "refereeName": "Ravi",
  "refereeEmail": "ravi@example.com",
  "courseName": "Full Stack Web Development",
  "message": "You should take this course"
}
```

All fields except `message` are required; a missing field returns `400`.

## Data model

`Referral`: id, referrerName, referrerEmail, refereeName, refereeEmail, courseName, optional message, createdAt. See `prisma/schema.prisma`.

## Running it

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file with your MySQL connection string:
   ```
   DATABASE_URL="mysql://USER:PASSWORD@localhost:3306/refer_earn"
   ```
3. Apply the migrations and start the server (port 5000 by default):
   ```bash
   npx prisma migrate deploy
   node server.js
   ```

## Next steps

- Send a confirmation email when a referral is made (nodemailer is installed but not wired in yet)
- Check that emails are valid and block duplicate referrals
