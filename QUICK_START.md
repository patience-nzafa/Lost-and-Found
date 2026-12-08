# Quick Start Guide - Lost & Found Platform

Get up and running in 5 minutes!

## Prerequisites

- Node.js 18+ installed
- npm or yarn
- PostgreSQL database (or create on Neon)
- MTN API credentials (optional for testing)

## Step 1: Clone & Install (1 minute)

\`\`\`bash
# Clone repository
git clone <your-repo-url>
cd lost-and-found

# Install dependencies
npm install
\`\`\`

## Step 2: Setup Database (2 minutes)

### Option A: Using Neon (Recommended - Free)

1. Go to https://neon.tech
2. Create account and new project
3. Copy connection string
4. In project root, create `.env.local`:

\`\`\`env
DATABASE_URL=postgresql://user:password@region.neon.tech/dbname?sslmode=require
JWT_SECRET=your-secret-key-min-32-chars-long-change-this
NEXT_PUBLIC_APP_URL=http://localhost:3000
\`\`\`

5. Run database setup:
\`\`\`bash
psql $DATABASE_URL < scripts/init-db.sql
\`\`\`

### Option B: Using Local PostgreSQL

\`\`\`bash
# Create database
createdb lost_and_found

# Setup tables
psql lost_and_found < scripts/init-db.sql

# Update .env.local
DATABASE_URL=postgresql://localhost/lost_and_found
JWT_SECRET=your-secret-key-change-this
NEXT_PUBLIC_APP_URL=http://localhost:3000
\`\`\`

## Step 3: Run Application (1 minute)

\`\`\`bash
npm run dev
\`\`\`

Visit: **http://localhost:3000**

## Step 4: Test the Platform (1 minute)

### Create Test Accounts

1. Go to http://localhost:3000/auth/register
2. Create finder account:
   - Email: finder@test.com
   - Password: Test123!
   - Phone: +256701234567

3. Create seeker account:
   - Email: seeker@test.com
   - Password: Test123!
   - Phone: +256702345678

### Test Basic Flow

**As Finder:**
1. Login with finder account
2. Go to "Upload Document"
3. Select "Driving License"
4. Upload a photo or use placeholder
5. Add location: "Central Market"
6. Click "Upload Document"

**As Seeker:**
1. Login with seeker account
2. Go to "Search Documents"
3. Click on the uploaded document
4. Verify ownership (enter any info)
5. Proceed to payment (test flow)

## Environment Variables Reference

### Required
\`\`\`env
DATABASE_URL=postgresql://...          # Your database URL
JWT_SECRET=your-secret-key             # Min 32 characters
NEXT_PUBLIC_APP_URL=http://localhost:3000
\`\`\`

### Optional (Payment Integration)
\`\`\`env
MTN_API_KEY=your_key
MTN_API_SECRET=your_secret
MTN_API_URL=https://sandbox.mtn.co.ug/collection/v1_0
\`\`\`

## Troubleshooting

### Database connection fails
\`\`\`bash
# Test connection
psql $DATABASE_URL -c "SELECT 1"

# If fails, check:
# 1. DATABASE_URL is correct
# 2. Network/firewall allows connection
# 3. Database exists
\`\`\`

### Port 3000 already in use
\`\`\`bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 npm run dev
\`\`\`

### Module not found errors
\`\`\`bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
\`\`\`

## Next Steps

1. **Customize**: Update colors/branding in `app/globals.css`
2. **Add MTN Integration**: Get credentials from MTN Portal
3. **Deploy**: Push to Vercel or your server
4. **Monitor**: Setup error logging and analytics

## Useful Commands

\`\`\`bash
# Development
npm run dev              # Start dev server

# Build
npm run build           # Build for production
npm start              # Start production server

# Linting
npm run lint           # Check code quality

# Database
psql $DATABASE_URL < scripts/init-db.sql   # Reset database
\`\`\`

## File Structure

\`\`\`
lost-and-found/
├── app/                 # Next.js app directory
├── lib/                 # Utilities and helpers
├── components/          # Reusable components
├── public/             # Static assets
├── scripts/            # Database scripts
└── .env.local          # Environment variables
\`\`\`

## Support

- **FAQ**: http://localhost:3000/faq
- **Contact**: http://localhost:3000/contact
- **Docs**: Check README.md and SETUP_GUIDE.md

---

**You're all set!** Start exploring the platform at http://localhost:3000 🎉
\`\`\`
