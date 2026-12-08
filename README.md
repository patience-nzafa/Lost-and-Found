# Lost & Found Platform

A comprehensive web application that connects finders and losers of important documents. Finders upload photos of found documents, and people who lost documents can search and claim them by verifying ownership and making a secure payment via MTN Mobile Money.

## Features

- ✅ User Authentication (Signup/Login)
- ✅ Document Upload System (for Finders)
- ✅ Advanced Document Search & Filtering
- ✅ Ownership Verification Process
- ✅ MTN Mobile Money Payment Integration
- ✅ Phone Number Verification
- ✅ User Dashboard & Profile Management
- ✅ Transaction History
- ✅ Security & Trust Features

## Tech Stack

- **Frontend**: React/Next.js 16 with TypeScript
- **Database**: PostgreSQL (Neon or Supabase)
- **Authentication**: JWT Tokens
- **Payment**: MTN Mobile Money API
- **File Storage**: Vercel Blob (for document images)
- **Styling**: Tailwind CSS v4

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn package manager
- PostgreSQL database (Neon/Supabase recommended)
- MTN Mobile Money API credentials
- SMS verification service (optional)

### Installation

1. **Clone and Install Dependencies**
\`\`\`bash
git clone <repository>
cd lost-and-found
npm install
\`\`\`

2. **Setup Environment Variables**
Create a `.env.local` file in the root directory:

\`\`\`env
# Database
DATABASE_URL=postgresql://user:password@host:5432/lost_and_found

# Authentication
JWT_SECRET=your_super_secret_jwt_key_change_this

# MTN Mobile Money API
MTN_API_KEY=your_mtn_api_key
MTN_API_SECRET=your_mtn_api_secret
MTN_API_URL=https://api.mtn.com/collection/v1_0

# SMS Service (Optional)
SMS_API_KEY=your_sms_api_key
SMS_API_URL=your_sms_provider_url

# File Storage
BLOB_READ_WRITE_TOKEN=your_vercel_blob_token

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000
\`\`\`

3. **Setup Database**
\`\`\`bash
# Run the database initialization script
node scripts/init-db.sql
# Or if using psql directly:
psql -h your_db_host -U username -d lost_and_found -f scripts/init-db.sql
\`\`\`

4. **Start Development Server**
\`\`\`bash
npm run dev
\`\`\`

Visit `http://localhost:3000` to access the application.

## Project Structure

\`\`\`
lost-and-found/
├── app/
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Homepage
│   ├── globals.css             # Global styles
│   ├── api/                    # API routes
│   │   ├── auth/              # Authentication endpoints
│   │   ├── documents/         # Document management endpoints
│   │   └── payments/          # Payment endpoints
│   ├── auth/                  # Authentication pages
│   │   ├── login/
│   │   ├── register/
│   │   └── verify-phone/
│   ├── finder/                # Finder features
│   │   ├── upload/            # Upload documents
│   │   └── dashboard/         # Finder dashboard
│   ├── search/                # Search documents
│   ├── document/              # Document detail view
│   ├── payment/               # Payment processing
│   ├── dashboard/             # User dashboard
│   └── profile/               # User profile
├── components/
│   ├── header.tsx             # Navigation header
│   ├── footer.tsx             # Footer
│   └── ui/                    # Reusable UI components
├── lib/
│   ├── db.ts                  # Database connection
│   ├── auth.ts                # Authentication utilities
│   ├── mtn-payment.ts         # MTN payment integration
│   └── phone-verification.ts  # Phone verification
└── public/                    # Static assets

\`\`\`

## Database Schema

### Users Table
\`\`\`sql
- id: Primary Key
- email: Unique email address
- phone_number: Optional verified phone
- password_hash: Hashed password
- full_name: User's full name
- verified_phone: Boolean
- verified_email: Boolean
- avatar_url: Profile picture URL
- bio: User bio
- created_at: Account creation timestamp
\`\`\`

### Documents Table
\`\`\`sql
- id: Primary Key
- finder_id: Foreign Key to users
- document_type: Type of document
- document_image_url: Photo URL
- description: Details about the document
- location_found: Where it was found
- status: available/claimed/expired
- found_date: When it was found
- posted_date: When it was uploaded
- amount_charged: Recovery fee
\`\`\`

### Transactions Table
\`\`\`sql
- id: Primary Key
- claimant_id: Foreign Key to users
- finder_id: Foreign Key to users
- document_id: Foreign Key to documents
- amount: Payment amount
- payment_method: MTN or other methods
- transaction_ref: Unique reference
- status: pending/completed/failed
- created_at: Transaction creation
- completed_at: Completion timestamp
\`\`\`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### Documents
- `POST /api/documents/upload` - Upload found document
- `GET /api/documents/list` - List documents with filters
- `GET /api/documents/[id]` - Get document details
- `POST /api/documents/[id]/claim` - Claim a document

### Payments
- `POST /api/payments/initiate` - Initiate MTN payment
- `POST /api/payments/verify` - Verify payment status
- `GET /api/payments/[transactionId]` - Get transaction details

## Integration Setup

### MTN Mobile Money
1. Sign up at [MTN API](https://www.mtn.co.ug/business/developer-portal)
2. Create an API consumer
3. Get your API key and secret
4. Add to `.env.local`
5. Test with sandbox credentials first

### Database Setup (Neon)
1. Create account at [Neon](https://neon.tech)
2. Create a new project and database
3. Copy the connection string
4. Add as DATABASE_URL in `.env.local`

## Security Best Practices

- ✅ Passwords hashed using SHA-256 (upgrade to bcrypt in production)
- ✅ JWT tokens for session management
- ✅ Verification requirements before payments
- ✅ Transaction tracking and verification
- ✅ Phone number verification
- ✅ HTTPS for all payments
- ✅ Input validation on all forms

## Development

### Running Tests
\`\`\`bash
npm run test
\`\`\`

### Building for Production
\`\`\`bash
npm run build
npm start
\`\`\`

### Environment Variables by Environment
\`\`\`
Development: .env.local
Production: Set in deployment platform (Vercel, etc.)
\`\`\`

## Deployment

### Vercel Deployment
1. Push code to GitHub
2. Connect repository to Vercel
3. Set environment variables in Vercel dashboard
4. Deploy

### Custom Server
1. Build the application: `npm run build`
2. Start production server: `npm start`
3. Setup reverse proxy (nginx/Apache)
4. Configure SSL certificates

## Document Types Supported

- Driving License
- Passport
- Bank Cards
- Land Documents
- Student Cards
- National ID
- Other Important Documents

## Fees & Pricing

Default recovery fees by document type:
- Driving License: FRW 5,000
- Passport: FRW 10,000
- Bank Card: FRW 2,500
- Land Document: FRW 15,000
- Student Card: FRW 2,000
- National ID: FRW 3,000
- Other: FRW 2,500

## Support & Help

- FAQ: `/faq`
- Contact: `/contact`
- Help Center: `/support`
- Email: support@lostandfound.com

## License

MIT License - feel free to use this code for your project.

## Contributing

Contributions are welcome! Please fork and submit pull requests.

## Changelog

### v1.0.0 - Initial Release
- User authentication system
- Document upload and management
- Search functionality
- MTN payment integration
- Phone verification
- User dashboard
- Security features

## Support

For issues and questions, please open a GitHub issue or contact support.
