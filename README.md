<h1 align="center" > Event Ticket System </h1>
<p align="center">
<img  width="150" height="150" src="/public/icon.png">
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,postgres,prisma" alt="Technology Stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NextAuth.js-000000?style=for-the-badge&logo=auth0&logoColor=white" />
  <img src="https://img.shields.io/badge/bcryptjs-4A90E2?style=for-the-badge&logo=letsencrypt&logoColor=white" />
  <img src="https://img.shields.io/badge/QR_Code-2496ED?style=for-the-badge&logo=qrcode&logoColor=white" />
  <img src="https://img.shields.io/badge/html5--qrcode-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/jsPDF-FF0000?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" />
  <img src="https://img.shields.io/badge/Zod-3068B7?style=for-the-badge&logo=zod&logoColor=white" />
</p>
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

## License

No licence has currently been specified for this project.


