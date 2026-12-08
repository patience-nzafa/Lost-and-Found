# Setup Guide - Lost & Found Platform

## Quick Start Setup (15 minutes)

### Step 1: Database Setup

**Using Neon (Recommended)**
1. Go to [neon.tech](https://neon.tech)
2. Create free account
3. Create new project named "lost-and-found"
4. Copy connection string: `postgresql://...`

**Using Supabase**
1. Go to [supabase.com](https://supabase.com)
2. Create project
3. Go to Settings → Database → Connection String
4. Copy connection string

**Using Local PostgreSQL**
\`\`\`bash
createdb lost_and_found
psql lost_and_found < scripts/init-db.sql
\`\`\`

### Step 2: MTN Mobile Money API Setup

1. Visit [MTN Developer Portal](https://www.mtn.co.ug/business/developer-portal)
2. Sign up for business account
3. Create API application
4. Get:
   - API Key
   - API Secret
   - API URL

### Step 3: Environment Configuration

Create `.env.local` file:

\`\`\`env
# Required
DATABASE_URL=postgresql://user:password@host/lost_and_found
JWT_SECRET=generate_random_secret_key_here

# MTN Mobile Money (get from MTN Portal)
MTN_API_KEY=your_mtn_api_key
MTN_API_SECRET=your_mtn_api_secret
MTN_API_URL=https://api.mtn.com/collection/v1_0

# Optional - SMS Verification
SMS_API_KEY=your_sms_key_if_using_sms
SMS_API_URL=your_sms_provider_url

# File Storage (Optional)
BLOB_READ_WRITE_TOKEN=your_vercel_blob_token

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000
\`\`\`

### Step 4: Install & Run

\`\`\`bash
# Install dependencies
npm install

# Run database migrations
node scripts/init-db.sql

# Start dev server
npm run dev
\`\`\`

Access at `http://localhost:3000`

## Testing the Application

### Test Accounts
Use these to test the platform:

**Finder Account**
- Email: finder@test.com
- Password: Test123!

**Seeker Account**
- Email: seeker@test.com
- Password: Test123!

### Test Payment Flow

1. Login as Seeker
2. Go to Search
3. Find a document
4. Click "Claim Document"
5. Verify ownership
6. Proceed to payment
7. Use test MTN number: +256701234567
8. Confirm in simulator

## Deployment Instructions

### Deploy to Vercel (Recommended)

\`\`\`bash
# 1. Push code to GitHub
git add .
git commit -m "Initial commit"
git push origin main

# 2. Visit vercel.com and connect GitHub repo
# 3. Set environment variables in Vercel dashboard
# 4. Click Deploy
\`\`\`

### Deploy to Your Server

\`\`\`bash
# Build
npm run build

# Create systemd service
sudo systemctl enable lost-and-found
sudo systemctl start lost-and-found

# Or use PM2
npm install -g pm2
pm2 start npm -- start
pm2 save
pm2 startup
\`\`\`

## Troubleshooting

### Database Connection Error
\`\`\`
Error: connect ECONNREFUSED
\`\`\`
**Solution:** Check DATABASE_URL is correct and database is running

### MTN Payment Failing
**Solution:** 
- Verify API credentials in .env.local
- Check you're using sandbox credentials for testing
- Verify phone number format (+256...)

### Port Already in Use
\`\`\`bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9
\`\`\`

## Production Checklist

- [ ] Change JWT_SECRET to random value
- [ ] Enable HTTPS
- [ ] Setup SSL certificates
- [ ] Configure database backups
- [ ] Setup monitoring/alerting
- [ ] Enable rate limiting
- [ ] Setup logging
- [ ] Configure email service
- [ ] Test payment in live mode
- [ ] Setup automated tests

## Performance Optimization

\`\`\`javascript
// In next.config.mjs
export default {
  reactCompiler: true,  // Enable React Compiler
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'blob.vercel-storage.com' }
    ]
  }
}
\`\`\`

## Security Hardening

1. **Upgrade Password Hashing**
\`\`\`bash
npm install bcryptjs
# Update lib/auth.ts to use bcrypt
\`\`\`

2. **Setup Rate Limiting**
\`\`\`bash
npm install express-rate-limit
\`\`\`

3. **Enable CORS Protection**
\`\`\`bash
npm install cors
\`\`\`

4. **Add CSRF Protection**
\`\`\`bash
npm install csrf
\`\`\`

## Monitoring & Maintenance

### Daily
- Check error logs
- Monitor payment transactions
- Verify database backups

### Weekly
- Review user metrics
- Check system performance
- Update dependencies

### Monthly
- Security audit
- Database optimization
- Performance review

## Support Contacts

- Technical Support: support@lostandfound.com
- Business: business@lostandfound.com
- Emergency: emergency@lostandfound.com

---

For additional help, visit our documentation at `/docs` or contact support.
