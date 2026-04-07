# AI Finance Platform

A modern personal finance management platform built with Next.js, Prisma, and AI-powered features. Track transactions, manage budgets, and gain financial insights with an intuitive dashboard.

## 🎯 Features

- **Dashboard**: Real-time financial overview with charts and analytics
- **Transaction Management**: Create, view, and manage financial transactions
- **Account Management**: Multiple account support with detailed account information
- **Budget Tracking**: Set and monitor budgets across different categories
- **Email Notifications**: Automated email updates for financial events
- **Authentication**: Secure authentication via Clerk
- **Security**: Arcjet integration for advanced security features
- **Workflow Automation**: Inngest for background jobs and event processing

## 🛠 Tech Stack

### Frontend
- **Next.js** 14+ - React framework for production
- **React** 18+ - UI library
- **Tailwind CSS** - Utility-first CSS framework
- **ShadCN/UI** - Accessible UI component library
- **React Hook Form** - Form state management
- **Zod** - Schema validation

### Backend
- **Next.js API Routes** - Serverless backend
- **Prisma** - ORM for database management
- **PostgreSQL** - Database

### Services & Libraries
- **Clerk** - Authentication and user management
- **Arcjet** - Security library
- **Inngest** - Workflow and event orchestration
- **Node Mailer** - Email sending

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn
- PostgreSQL database
- Clerk account (for authentication)
- Arcjet account (for security features)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd ai-finance-platform
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Set Up Environment Variables

Create a `.env.local` file in the root directory and add:

```env
# Database
DATABASE_URL=your_postgresql_url
DIRECT_URL=your_direct_postgresql_url

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_key
CLERK_SECRET_KEY=your_clerk_secret

# Arcjet Security
ARCJET_KEY=your_arcjet_key

# Email Configuration
SMTP_HOST=your_smtp_host
SMTP_PORT=your_smtp_port
SMTP_USER=your_smtp_user
SMTP_PASSWORD=your_smtp_password
SMTP_FROM=your_email@domain.com

# Inngest
INNGEST_SIGNING_KEY=your_inngest_key
INNGEST_EVENT_KEY=your_inngest_event_key
```

### 4. Set Up Database

```bash
# Run Prisma migrations
npx prisma migrate dev

# Seed the database (optional)
npm run seed
```

### 5. Run Development Server

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```
ai-finance-platform/
├── app/                          # Next.js app directory
│   ├── (auth)/                   # Authentication routes
│   │   ├── sign-in/
│   │   └── sign-up/
│   ├── (main)/                   # Main app routes
│   │   ├── account/              # Account management pages
│   │   ├── dashboard/            # Dashboard pages
│   │   └── transaction/          # Transaction pages
│   ├── api/                      # API routes
│   │   ├── inngest/              # Workflow endpoints
│   │   └── seed/                 # Data seeding endpoints
│   ├── layout.js                 # Root layout
│   └── page.js                   # Home page
├── actions/                      # Server actions
│   ├── account.js
│   ├── budget.js
│   ├── dashboard.js
│   ├── transaction.js
│   ├── send-email.js
│   └── seed.js
├── components/                   # React components
│   ├── ui/                       # UI components (shadcn/ui)
│   ├── header.jsx
│   └── hero.jsx
├── hooks/                        # Custom React hooks
│   └── use-fetch.js
├── lib/                          # Utility libraries
│   ├── prisma.js                 # Prisma client
│   ├── checkUser.js
│   ├── arcjet.js
│   ├── utils.js
│   └── inngest/                  # Inngest configuration
├── prisma/                       # Database schema & migrations
│   ├── schema.prisma
│   └── migrations/
├── emails/                       # Email templates
│   └── template.jsx
├── data/                         # Static data
│   ├── categories.js
│   └── landing.js
├── public/                       # Static assets
└── package.json
```

## 📚 Available Scripts

```bash
# Development
npm run dev          # Start development server

# Production
npm run build        # Build for production
npm start            # Start production server

# Database
npx prisma studio   # Open Prisma Studio
npx prisma migrate dev  # Create new migration

# Seed data
npm run seed         # Seed database with sample data
```

## 🔐 Environment Variables Explained

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string (with connection pooling) |
| `DIRECT_URL` | Direct PostgreSQL connection (for migrations) |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk public key for frontend |
| `CLERK_SECRET_KEY` | Clerk secret key for backend |
| `ARCJET_KEY` | Arcjet API key for security |
| `INNGEST_*` | Inngest keys for workflow automation |

## 🔄 Workflow & Actions

### Server Actions
- `account.js` - Account operations
- `budget.js` - Budget management
- `dashboard.js` - Dashboard data
- `transaction.js` - Transaction handling
- `send-email.js` - Email sending
- `seed.js` - Database seeding

### API Routes
- **Inngest**: Background job processing
- **Seed**: Endpoints for seeding test data

## 🗄 Database Schema

The application uses Prisma ORM with PostgreSQL. Key models include:
- User (via Clerk integration)
- Account
- Transaction
- Budget
- Category

See `prisma/schema.prisma` for detailed schema.

## 🚨 Security Features

- **Clerk**: Secure authentication with social login support
- **Arcjet**: Rate limiting and bot protection
- **CSRF Protection**: Built-in Next.js protections
- **Data Validation**: Zod schema validation on all inputs

## 📧 Email Configuration

The platform supports automated email notifications. Configure SMTP settings in `.env.local`:

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=noreply@yourapp.com
```

## 🤝 Contributing

1. Create a feature branch (`git checkout -b feature/amazing-feature`)
2. Commit your changes (`git commit -m 'Add amazing feature'`)
3. Push to the branch (`git push origin feature/amazing-feature`)
4. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 💬 Support

For issues and questions, please open an issue in the repository.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org)
- [Prisma](https://www.prisma.io)
- [Clerk](https://clerk.com)
- [ShadCN/UI](https://ui.shadcn.com)
- [Tailwind CSS](https://tailwindcss.com)
