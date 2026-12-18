# Event Ticket System

A web-based event ticket management application that allows administrators and staff to manage event tickets, track payments, and verify participant entry using QR codes.

## Features

- User authentication and role-based access.
- Admin and category staff dashboards.
- Create and manage event tickets.
- Generate unique ticket numbers.
- Generate QR codes for tickets.
- Scan and verify tickets.
- Manage payment statuses.
- Track participant check-ins.
- Generate PDF tickets.
- Maintain activity and audit logs.
- Manage multiple event categories.

## Technologies Used

- Next.js
- React
- TypeScript
- Tailwind CSS
- PostgreSQL
- Prisma ORM
- NextAuth.js
- bcryptjs
- QR Code
- html5-qrcode
- jsPDF
- Zod

## Getting Started

### Prerequisites

- Node.js
- npm
- PostgreSQL database

### Installation

1. Clone the repository:

```bash
git clone https://github.com/ukihunter/Event-ticket-system.git
```

2. Navigate to the project directory:

```bash
cd Event-ticket-system
```

3. Install dependencies:

```bash
npm install
```

4. Create a `.env` file in the root directory and configure your database connection:

```env
DATABASE_URL="your_database_connection_string"
```

5. Generate Prisma Client:

```bash
npx prisma generate
```

6. Run database migrations:

```bash
npx prisma migrate dev
```

7. Seed the database:

```bash
npm run db:seed
```

8. Start the development server:

```bash
npm run dev
```

9. Open your browser:

```text
http://localhost:3000
```

## User Roles

**Administrator**
- Manage the ticketing system.
- Manage categories and staff.
- Monitor tickets and payments.
- View system activity logs.

**Category Staff**
- Manage tickets within assigned categories.
- Create and update tickets.
- Check payment statuses.
- Scan QR codes and verify participant entry.

## Ticket Verification

Each ticket contains a unique QR code. Staff can scan the QR code to verify ticket information and record participant check-ins.

## Deployment

The application is deployed using Vercel.

**Live Website:** https://event-ticket-system-nu.vercel.app/

## Project Repository

https://github.com/ukihunter/Event-ticket-system

## Author

**Uki Hunter**

GitHub: https://github.com/ukihunter

## License

No licence has currently been specified for this project.


# Seeded Login Credentials

These accounts are automatically created when the database seed is run.

> **Important:** These are development/seed credentials. Change all passwords before using the application in production.

## Admin Account

| Role          | Email                      | Password         |
| ------------- | -------------------------- | ---------------- |
| Administrator | `admin@eventtickets.local` | `Admin@2026!X9p` |

## Category Staff Accounts

| Category    | Role           | Email                           | Password        |
| ----------- | -------------- | ------------------------------- | --------------- |
| Biology     | Category Staff | `biology@eventtickets.local`    | `Bio@2026!K7x`  |
| Mathematics | Category Staff | `math@eventtickets.local`       | `Math@2026!P4q` |
| Art         | Category Staff | `art@eventtickets.local`        | `Art@2026!R8m`  |
| Commerce    | Category Staff | `commerce@eventtickets.local`   | `Com@2026!T6v`  |
| Technology  | Category Staff | `technology@eventtickets.local` | `Tech@2026!N3z` |
| OL          | Category Staff | `ol@eventtickets.local`         | `OL@2026!W9k`   |

## Login Details

### Administrator

- **Email:** `admin@eventtickets.local`
- **Password:** `Admin@2026!X9p`
- **Role:** `ADMIN`

### Biology

- **Email:** `biology@eventtickets.local`
- **Password:** `Bio@2026!K7x`
- **Role:** `CATEGORY_STAFF`
- **Category:** `Biology`

### Mathematics

- **Email:** `math@eventtickets.local`
- **Password:** `Math@2026!P4q`
- **Role:** `CATEGORY_STAFF`
- **Category:** `Mathematics`

### Art

- **Email:** `art@eventtickets.local`
- **Password:** `Art@2026!R8m`
- **Role:** `CATEGORY_STAFF`
- **Category:** `Art`

### Commerce

- **Email:** `commerce@eventtickets.local`
- **Password:** `Com@2026!T6v`
- **Role:** `CATEGORY_STAFF`
- **Category:** `Commerce`

### Technology

- **Email:** `technology@eventtickets.local`
- **Password:** `Tech@2026!N3z`
- **Role:** `CATEGORY_STAFF`
- **Category:** `Technology`

### OL

- **Email:** `ol@eventtickets.local`
- **Password:** `OL@2026!W9k`
- **Role:** `CATEGORY_STAFF`
- **Category:** `OL`
