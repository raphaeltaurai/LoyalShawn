LoyaltAi
Project is live at:

**Live Demo:** 'https://loyaltai.vercel.app/'

## 🎯 Overview

LoyaltyAI is a comprehensive, AI-powered customer loyalty platform that helps businesses create, manage, and optimize customer loyalty programs. The platform combines traditional loyalty mechanics with AI-driven insights to deliver personalized customer experiences and maximize engagement.

### Key Capabilities

- **Multi-tenant Architecture**: Support for multiple businesses with isolated data
- **AI-Powered Analytics**: Intelligent insights and recommendations
- **Geolocation Services**: Location-based rewards and check-ins
- **Real-time Processing**: Instant point calculations and reward redemptions
- **Comprehensive Dashboard**: Admin, management, and customer interfaces
- **JotForm Chatbot Integration**: AI-powered customer support

## ✨ Features

### 🏢 Business Features
- **Loyalty Program Management**: Create and customize loyalty programs
- **Reward System**: Flexible reward creation and management
- **Geofencing**: Location-based rewards and check-ins
- **Analytics Dashboard**: Comprehensive business insights
- **Multi-location Support**: Manage multiple business locations

### 👤 Customer Features
- **Points Tracking**: Real-time point balance and history
- **Reward Redemption**: Browse and redeem available rewards
- **Tier System**: Automatic tier progression based on spending
- **Check-in Rewards**: Location-based bonus points
- **Purchase History**: Detailed transaction records

### 🤖 AI Features
- **Intelligent Recommendations**: AI-powered reward suggestions
- **Predictive Analytics**: Customer behavior forecasting
- **Personalized Experiences**: Tailored offers and communications
- **Chatbot Support**: JotForm AI agent for customer assistance

## 🛠 Tech Stack

### Frontend
- **Next.js 15.2.4** - React framework with App Router
- **React 19** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **Lucide React** - Icon library

### Backend
- **Next.js API Routes** - Server-side API endpoints
- **Prisma** - Database ORM
- **PostgreSQL** - Primary database
- **Supabase** - Authentication and real-time features

### AI & Analytics
- **Custom AI Engine** - Loyalty program intelligence
- **JotForm Chatbot** - Customer support automation
- **Recharts** - Data visualization

### Development Tools
- **pnpm** - Package manager
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Vercel** - Deployment platform

## 🏗 Architecture

### Project Structure
```
loyaltyAI/
├── app/                    # Next.js App Router
│   ├── (auth)/            # Authentication routes
│   ├── admin/             # Admin dashboard
│   ├── api/               # API endpoints
│   ├── dashboard/         # Customer dashboard
│   ├── management/        # Management interface
│   └── layout.jsx         # Root layout
├── components/            # React components
│   ├── ui/               # Reusable UI components
│   ├── auth-provider.tsx # Authentication context
│   ├── header.tsx        # Navigation header
│   └── ...               # Feature components
├── lib/                  # Utility libraries
│   ├── generated/        # Prisma client
│   ├── loyalty-engine.ts # Core loyalty logic
│   ├── auth.ts          # Authentication utilities
│   └── ...              # Other utilities
├── prisma/              # Database schema and migrations
├── public/              # Static assets
└── styles/              # Global styles
```

### Data Flow
1. **Authentication**: Supabase handles user authentication
2. **API Requests**: Next.js API routes process requests
3. **Database**: Prisma ORM manages PostgreSQL operations
4. **Business Logic**: Loyalty engine processes transactions
5. **Real-time Updates**: Supabase provides live data sync

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- pnpm package manager
- PostgreSQL database
- Supabase account

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/raphaeltaurai/LoyalShawn
   cd loyaltyAI
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Environment Setup**
   Create a `.env.local` file:
   ```env
   # Database
   POSTGRES_URL_NON_POOLING="postgresql://..."
   
   # Supabase
   NEXT_PUBLIC_SUPABASE_URL="your-supabase-url"
   NEXT_PUBLIC_SUPABASE_ANON_KEY="your-supabase-anon-key"
   SUPABASE_SERVICE_ROLE_KEY="your-service-role-key"
   
   # JWT
   JWT_SECRET="your-jwt-secret"
   ```

4. **Database Setup**
   ```bash
   # Generate Prisma client
   pnpm prisma generate
   
   # Run migrations
   pnpm prisma migrate dev
   
   # Seed database (optional)
   pnpm db:seed
   ```

5. **Start Development Server**
   ```bash
   pnpm dev
   ```

6. **Open Application**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Available Scripts

| Script | Description |
|--------|-------------|
| `pnpm dev` | Start development server |
| `pnpm build` | Build for production |
| `pnpm start` | Start production server |
| `pnpm lint` | Run ESLint |
| `pnpm db:migrate` | Run database migrations |
| `pnpm db:generate` | Generate Prisma client |
| `pnpm db:seed` | Seed database with sample data |

## 📚 API Documentation

### Authentication Endpoints

#### POST `/api/auth/login`
Authenticate user and return JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "token": "jwt-token",
  "user": {
    "id": "user-id",
    "email": "user@example.com",
    "name": "User Name",
    "role": "customer"
  }
}
```

### Loyalty Program Endpoints

#### GET `/api/analytics`
Get loyalty program analytics for a tenant.

**Query Parameters:**
- `tenantId` (required): Tenant identifier

**Response:**
```json
{
  "totalCustomers": 1250,
  "totalPoints": 45000,
  "activeRewards": 15,
  "monthlyTransactions": 450
}
```

#### POST `/api/transactions`
Create a new transaction and award points.

**Request Body:**
```json
{
  "userId": "user-id",
  "amount": 50.00,
  "location": "Store Location",
  "paymentMethod": "credit_card"
}
```

### Reward Endpoints

#### GET `/api/rewards`
Get available rewards for a tenant.

#### POST `/api/rewards/redeem`
Redeem a reward for points.

## 🗄 Database Schema

### Core Models

#### Tenant
Multi-tenant architecture support.
```sql
model Tenant {
  id        String     @id @default(cuid())
  slug      String     @unique
  name      String
  createdAt DateTime   @default(now())
  geofences Geofence[]
  programs  Program[]
  rewards   Reward[]
  users     User[]
  purchases Purchase[]
}
```

#### User
User accounts with role-based access.
```sql
model User {
  id           String        @id @default(cuid())
  email        String        @unique
  name         String
  role         String
  passwordHash String?
  picture      String?
  tenantId     String
  createdAt    DateTime      @default(now())
  transactions Transaction[]
  purchases    Purchase[]
  tenant       Tenant        @relation(fields: [tenantId], references: [id])
}
```

#### Program
Loyalty program configuration.
```sql
model Program {
  id                  String   @id @default(cuid())
  tenantId            String
  name                String
  pointsPerDollar     Int      @default(2)
  birthdayBonus       Int      @default(250)
  checkInBonusPoints  Int      @default(50)
  checkInRadiusMeters Int      @default(150)
  createdAt           DateTime @default(now())
  tenant              Tenant   @relation(fields: [tenantId], references: [id])
}
```

#### Transaction
Customer purchase transactions.
```sql
model Transaction {
  id             String   @id @default(cuid())
  userId         String
  tenantId       String
  amount         Float
  pointsEarned   Int
  pointsRedeemed Int      @default(0)
  location       String
  timestamp      DateTime @default(now())
  paymentMethod  String
  user           User     @relation(fields: [userId], references: [id])
}
```

## 🧩 Components

### Core Components

#### AuthProvider
Manages authentication state and user sessions.
```tsx
<AuthProvider>
  <App />
</AuthProvider>
```

#### LoyaltyDashboard
Main customer dashboard with points, rewards, and transactions.
```tsx
<LoyaltyDashboard userId={userId} tenantId={tenantId} />
```

#### AdminDashboard
Administrative interface for program management.
```tsx
<AdminDashboard tenantId={tenantId} />
```

#### PurchaseForm
Transaction processing and point calculation.
```tsx
<PurchaseForm 
  userId={userId}
  onTransactionComplete={handleTransaction}
/>
```

### UI Components

All UI components are built with Radix UI primitives and styled with Tailwind CSS:

- **Button**: Accessible button component
- **Card**: Content container with shadow
- **Dialog**: Modal dialogs and popovers
- **Form**: Form components with validation
- **Table**: Data display tables
- **Toast**: Notification system

## 🚀 Deployment

### Vercel Deployment

1. **Connect Repository**
   - Link your GitHub repository to Vercel
   - Configure build settings

2. **Environment Variables**
   Set the following in Vercel dashboard:
   ```
   POSTGRES_URL_NON_POOLING
   NEXT_PUBLIC_SUPABASE_URL
   NEXT_PUBLIC_SUPABASE_ANON_KEY
   SUPABASE_SERVICE_ROLE_KEY
   JWT_SECRET
   ```

3. **Build Configuration**
   The build script automatically:
   - Generates Prisma client
   - Builds Next.js application
   - Optimizes for production

4. **Database Setup**
   - Ensure PostgreSQL database is accessible
   - Run migrations: `pnpm prisma migrate deploy`

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `POSTGRES_URL_NON_POOLING` | PostgreSQL connection string | Yes |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | Yes |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous key | Yes |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key | Yes |
| `JWT_SECRET` | JWT signing secret | Yes |

## 🤝 Contributing

### Development Workflow

1. **Fork the repository**
2. **Create feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make changes and test**
4. **Commit changes**
   ```bash
   git commit -m "Add amazing feature"
   ```
5. **Push to branch**
   ```bash
   git push origin feature/amazing-feature
   ```
6. **Create Pull Request**

### Code Standards

- **TypeScript**: Use strict typing
- **ESLint**: Follow linting rules
- **Prettier**: Consistent code formatting
- **Testing**: Write tests for new features
- **Documentation**: Update docs for changes

### Commit Convention

Use conventional commits:
```
feat: add new feature
fix: resolve bug
docs: update documentation
style: formatting changes
refactor: code restructuring
test: add tests
chore: maintenance tasks
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: [Project Wiki](https://github.com/raphaeltaurai/loyaltyAI/wiki)
- **Issues**: [GitHub Issues](https://github.com/raphaeltaurai/loyaltyAI/issues)
- **Discussions**: [GitHub Discussions](https://github.com/raphaeltaurai/loyaltyAI/discussions)
- **Live Chat**: JotForm chatbot integrated in the application

## 🙏 Acknowledgments

- **Next.js Team** - Amazing React framework
- **Vercel** - Deployment platform
- **Supabase** - Backend-as-a-Service
- **Prisma** - Database toolkit
- **Radix UI** - Accessible components
- **Tailwind CSS** - Utility-first CSS

---

**Built with ❤️ by the LoyaltyAI Team**

