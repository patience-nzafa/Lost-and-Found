# Getting Started with Lost & Found Platform

Welcome! This guide will help you get started with the Lost & Found platform in the simplest way possible.

## What is Lost & Found?

A platform where:
- **Finders** upload photos of documents they find and get paid when someone claims them
- **Seekers** search for their lost documents, verify ownership, and pay a recovery fee
- **Everyone** benefits from honest connections and secure transactions

## Fastest Start (5 minutes)

### 1. Prerequisites

- Node.js 18+: https://nodejs.org
- Free database: https://neon.tech

### 2. Setup Database (2 minutes)

1. Go to Neon.tech, create account
2. Create new project
3. Copy connection string (looks like: `postgresql://...`)

### 3. Install & Run (3 minutes)

\`\`\`bash
# Clone
git clone <url>
cd lost-and-found

# Install
npm install

# Create .env.local
cat > .env.local << 'EOF'
DATABASE_URL=<paste-your-neon-connection-string>
JWT_SECRET=test-secret-key-change-this-in-production
NEXT_PUBLIC_APP_URL=http://localhost:3000
EOF

# Initialize database
psql $DATABASE_URL < scripts/init-db.sql

# Run!
npm run dev
\`\`\`

Visit: http://localhost:3000

## Basic Usage

### Create an Account

1. Click "Sign Up"
2. Enter email and password
3. Verify phone number (test: enter any 6 digits)
4. Done! ✅

### As a Finder (Upload Documents)

1. Click "Upload Document"
2. Select document type (Passport, License, etc)
3. Take/upload a photo
4. Add location where found (e.g., "Central Market")
5. Submit

💰 You get paid when someone claims your document!

### As a Seeker (Find Your Documents)

1. Click "Search Documents"
2. Browse or filter by type
3. Find your document
4. Click to view details
5. Answer verification questions (prove it's yours)
6. Pay recovery fee via MTN
7. Done! Get your document back!

## File Structure Overview

\`\`\`
app/
├── page.tsx              👈 Homepage
├── auth/                 👈 Login/Register
├── finder/upload/        👈 Upload documents
├── search/               👈 Search documents
├── payment/              👈 Payment processing
└── dashboard/            👈 Your dashboard
\`\`\`

## Useful Links

- **Homepage**: http://localhost:3000
- **Register**: http://localhost:3000/auth/register
- **Login**: http://localhost:3000/auth/login
- **Search**: http://localhost:3000/search
- **Upload**: http://localhost:3000/finder/upload
- **Dashboard**: http://localhost:3000/dashboard
- **FAQ**: http://localhost:3000/faq
- **Support**: http://localhost:3000/support

## Common Issues & Quick Fixes

### "Cannot connect to database"
\`\`\`bash
# Check your DATABASE_URL
cat .env.local | grep DATABASE_URL

# Test connection
psql $DATABASE_URL -c "SELECT 1"
\`\`\`

### "Port 3000 in use"
\`\`\`bash
PORT=3001 npm run dev
\`\`\`

### "Module not found"
\`\`\`bash
npm install
npm run dev
\`\`\`

## What's Next?

1. ✅ Application is running
2. 📝 Create test accounts (finder + seeker)
3. 📸 Upload a test document
4. 🔍 Search and find it
5. 💳 Test payment flow
6. 🚀 Deploy to production

## Customization

### Change Colors
Edit `app/globals.css`:
\`\`\`css
--primary: oklch(0.467 0.234 264.376);  /* Blue */
--secondary: oklch(0.549 0.248 84.429); /* Yellow */
\`\`\`

### Change Logo/Branding
Edit `components/header.tsx` and `app/page.tsx`

### Add Your Company Name
Search for "Lost & Found" and replace with your name

## Important Notes

⚠️ **Development Settings** (Change for Production!)
- JWT_SECRET: Generate a random 32-char string
- Database password: Use strong password
- Enable HTTPS on production
- Setup proper error logging

## Performance

The platform includes:
- ✅ Optimized images
- ✅ Database indexes
- ✅ Caching
- ✅ Responsive design

## Testing Features

### Test Account 1 (Finder)
- Email: finder@test.com
- Password: Test123!

### Test Account 2 (Seeker)
- Email: seeker@test.com
- Password: Test123!

## Documentation

- 📖 **README.md** - Full documentation
- 🚀 **QUICK_START.md** - Quick reference
- 📝 **SETUP_GUIDE.md** - Detailed setup
- 💳 **PAYMENT_INTEGRATION.md** - Payment setup
- 🌐 **DEPLOYMENT.md** - Production deployment

## Getting Help

- Check FAQ: http://localhost:3000/faq
- Contact page: http://localhost:3000/contact
- Email: support@lostandfound.com
- GitHub Issues: [Your repo]

## Video Tutorial

[Link to video when available]

---

**You're all set!** 🎉

Start with:
\`\`\`bash
npm run dev
\`\`\`

Then visit http://localhost:3000

Have fun! 🚀
\`\`\`
