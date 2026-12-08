# Complete Installation Guide

## System Requirements

- **Node.js**: 18.0 or higher
- **npm**: 9.0 or higher
- **PostgreSQL**: 12+ (or Neon free tier)
- **RAM**: 2GB minimum
- **Disk**: 500MB minimum

## Installation Steps

### 1. Clone Repository

\`\`\`bash
git clone <your-repository-url>
cd lost-and-found
npm install
\`\`\`

### 2. Database Setup

#### Using Neon (Recommended for Beginners)

1. Visit https://neon.tech
2. Sign up for free account
3. Create new project
4. Copy connection string
5. Run database setup:

\`\`\`bash
# Create .env.local first (see step 3)
# Then run:
psql $DATABASE_URL < scripts/init-db.sql
\`\`\`

#### Using Supabase

1. Go to https://supabase.com
2. Create project
3. Go to Settings → Database
4. Copy PostgreSQL connection string
5. Create .env.local with DATABASE_URL
6. Run: \`psql $DATABASE_URL < scripts/init-db.sql\`

#### Using Local PostgreSQL

\`\`\`bash
# Create database
createdb lost_and_found

# Run schema
psql lost_and_found < scripts/init-db.sql

# Test connection
psql lost_and_found -c "SELECT 1"
\`\`\`

### 3. Environment Configuration

Create \`.env.local\` in project root:

\`\`\`env
# Database (Required)
DATABASE_URL=postgresql://user:password@host:5432/lost_and_found

# JWT Authentication (Required)
JWT_SECRET=generate-a-random-secret-key-at-least-32-characters-long

# Application URL (Required)
NEXT_PUBLIC_APP_URL=http://localhost:3000

# MTN Mobile Money (Optional - for payments)
MTN_API_KEY=your_sandbox_key
MTN_API_SECRET=your_sandbox_secret
MTN_API_URL=https://sandbox.mtn.co.ug/collection/v1_0

# SMS Service (Optional - for phone verification)
SMS_API_KEY=your_sms_key
SMS_API_URL=your_sms_provider_url

# File Storage (Optional - for document images)
BLOB_READ_WRITE_TOKEN=your_vercel_blob_token
\`\`\`

**Generating JWT_SECRET:**
\`\`\`bash
# Mac/Linux
openssl rand -base64 32

# Or use this online: https://generate-random.org/
\`\`\`

### 4. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 5. Start Development Server

\`\`\`bash
npm run dev
\`\`\`

Visit: **http://localhost:3000**

## Verification Checklist

After installation, verify:

- [ ] Application loads at http://localhost:3000
- [ ] Can navigate to /auth/register
- [ ] Can create an account
- [ ] Can login
- [ ] Can upload a document (finder)
- [ ] Can search documents (seeker)
- [ ] Dashboard loads
- [ ] No console errors

## Troubleshooting

### Issue: "Cannot find module '@neondatabase/serverless'"

**Solution:**
\`\`\`bash
npm install
npm run dev
\`\`\`

### Issue: "Database connection refused"

**Check:**
1. DATABASE_URL is correct in .env.local
2. Database exists and is running
3. Firewall allows connection
4. Username/password are correct

**Test:**
\`\`\`bash
psql $DATABASE_URL -c "SELECT 1"
\`\`\`

### Issue: "Port 3000 already in use"

**Solution:**
\`\`\`bash
# Kill process
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 npm run dev
\`\`\`

### Issue: "JWT_SECRET not provided"

**Solution:**
1. Generate secret: \`openssl rand -base64 32\`
2. Add to .env.local
3. Restart server: \`npm run dev\`

## Development Commands

\`\`\`bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Type checking
npm run type-check

# Linting
npm run lint
\`\`\`

## Project Structure

\`\`\`
lost-and-found/
├── app/
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Homepage
│   ├── globals.css             # Global styles
│   ├── api/
│   │   ├── auth/              # Auth endpoints
│   │   ├── documents/         # Document APIs
│   │   └── payments/          # Payment APIs
│   ├── auth/                  # Auth pages
│   ├── finder/                # Finder features
│   ├── search/                # Search page
│   ├── document/              # Document detail
│   ├── payment/               # Payment processing
│   ├── dashboard/             # User dashboard
│   ├── profile/               # User profile
│   ├── about/                 # About page
│   ├── faq/                   # FAQ page
│   ├── contact/               # Contact page
│   └── support/               # Support page
├── components/
│   ├── header.tsx
│   ├── footer.tsx
│   └── ui/
├── lib/
│   ├── db.ts                  # Database connection
│   ├── auth.ts                # Auth utilities
│   ├── api-client.ts          # API client
│   ├── uuid.ts                # UUID generator
│   ├── mtn-payment.ts         # MTN integration
│   └── phone-verification.ts  # Phone verification
├── public/                    # Static assets
├── scripts/
│   ├── init-db.sql           # Database schema
│   └── setup.sh              # Setup script
├── .env.local                 # Environment variables
├── package.json
├── tsconfig.json
├── next.config.mjs
└── README.md
\`\`\`

## Testing

### Create Test Accounts

\`\`\`bash
# Account 1 - Finder
Email: finder@test.com
Password: Test123!
Phone: +256701234567

# Account 2 - Seeker
Email: seeker@test.com
Password: Test123!
Phone: +256702345678
\`\`\`

### Test Workflow

1. **Register & Verify**
   - Create account at /auth/register
   - Verify phone number (test: any 6-digit code)

2. **Upload Document (as Finder)**
   - Go to /finder/upload
   - Select document type
   - Upload photo
   - Submit

3. **Search & Claim (as Seeker)**
   - Go to /search
   - Find document
   - Click to view details
   - Answer verification questions
   - Proceed to payment (test flow)

## Performance Tips

1. **Database Indexes**: Already included in schema
2. **Image Optimization**: Configure Vercel Blob or similar
3. **Caching**: Use Next.js built-in caching
4. **API Rate Limiting**: Implement on production

## Security Checklist

- [ ] Changed JWT_SECRET from default
- [ ] Database password is strong
- [ ] HTTPS enabled in production
- [ ] Environment variables not committed to git
- [ ] Phone verification implemented
- [ ] Payment verification working
- [ ] Input validation on all forms
- [ ] SQL injection protection (via parameterized queries)

## Production Deployment

### Deploy to Vercel

1. Push code to GitHub
2. Connect repository at vercel.com
3. Set environment variables
4. Click Deploy

**Environment Variables on Vercel:**
\`\`\`
DATABASE_URL=your_production_db
JWT_SECRET=your_production_secret
MTN_API_KEY=production_key
MTN_API_SECRET=production_secret
MTN_API_URL=https://api.mtn.co.ug/collection/v1_0
NEXT_PUBLIC_APP_URL=https://yourdomain.com
\`\`\`

### Deploy to Custom Server

\`\`\`bash
# Build
npm run build

# Create systemd service (Linux)
sudo nano /etc/systemd/system/lost-and-found.service

# Add:
[Unit]
Description=Lost & Found Platform
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/lost-and-found
Environment="NODE_ENV=production"
ExecStart=/usr/bin/npm start
Restart=on-failure

[Install]
WantedBy=multi-user.target

# Start service
sudo systemctl enable lost-and-found
sudo systemctl start lost-and-found
\`\`\`

## Database Backup

\`\`\`bash
# Backup database
pg_dump $DATABASE_URL > backup.sql

# Restore from backup
psql $DATABASE_URL < backup.sql
\`\`\`

## Monitoring

### Logs
- Check application logs: \`npm run dev\` output
- Database logs: Check database provider dashboard
- Error tracking: Implement Sentry or similar

### Health Checks
\`\`\`bash
# Check application
curl http://localhost:3000

# Check database
psql $DATABASE_URL -c "SELECT 1"
\`\`\`

## Support

- **Documentation**: See README.md and SETUP_GUIDE.md
- **Issues**: GitHub issues or email support@lostandfound.com
- **FAQ**: http://localhost:3000/faq
- **Contact**: http://localhost:3000/contact

---

Installation Guide v1.0 | Last Updated: November 2024
\`\`\`
