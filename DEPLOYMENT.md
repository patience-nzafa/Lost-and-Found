# Deployment Guide

## Pre-Deployment Checklist

- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Database backed up
- [ ] HTTPS configured
- [ ] Domain name ready
- [ ] Payment APIs tested (sandbox)
- [ ] Error logging setup
- [ ] Analytics configured

## Vercel Deployment (Recommended)

### Step 1: Push to GitHub

\`\`\`bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/lost-and-found.git
git push -u origin main
\`\`\`

### Step 2: Connect to Vercel

1. Go to vercel.com
2. Import your GitHub repository
3. Click "Import"

### Step 3: Configure Environment

In Vercel dashboard:

1. Go to Settings → Environment Variables
2. Add all variables from .env.local
3. For production, use live MTN credentials

### Step 4: Deploy

1. Click "Deploy"
2. Wait for build to complete
3. Visit your deployment URL

### Step 5: Test Production

- Register new account
- Upload document
- Test payment flow
- Verify all features work

## Self-Hosted Deployment

### Requirements

- VPS with 2GB+ RAM
- Ubuntu 20.04+ or similar
- SSH access
- Domain name (with DNS access)

### Step 1: Setup Server

\`\`\`bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Create database user
sudo -u postgres createuser lafu_user
sudo -u postgres createdb -O lafu_user lost_and_found
\`\`\`

### Step 2: Clone Application

\`\`\`bash
# Clone repository
git clone https://github.com/yourusername/lost-and-found.git
cd lost-and-found

# Install dependencies
npm install

# Build
npm run build
\`\`\`

### Step 3: Setup Environment

\`\`\`bash
# Create .env.production
cat > .env.production.local << EOF
DATABASE_URL=postgresql://lafu_user:password@localhost/lost_and_found
JWT_SECRET=your-production-secret
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://yourdomain.com
EOF
\`\`\`

### Step 4: Setup Nginx

\`\`\`bash
# Install Nginx
sudo apt install -y nginx

# Create config
sudo nano /etc/nginx/sites-available/lost-and-found

# Add:
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
    }
}

# Enable site
sudo ln -s /etc/nginx/sites-available/lost-and-found /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
\`\`\`

### Step 5: Setup SSL

\`\`\`bash
# Install Certbot
sudo apt install -y certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com

# Auto-renewal (automatic with Certbot)
\`\`\`

### Step 6: Setup PM2

\`\`\`bash
# Install PM2
sudo npm install -g pm2

# Start application
pm2 start npm --name "lost-and-found" -- start

# Setup startup
pm2 startup
pm2 save

# Monitor
pm2 status
pm2 logs
\`\`\`

## Database Migration

### From Development to Production

\`\`\`bash
# Backup dev database
pg_dump $DEV_DATABASE_URL > backup.sql

# Restore to production
psql $PROD_DATABASE_URL < backup.sql

# Verify
psql $PROD_DATABASE_URL -c "SELECT COUNT(*) FROM users"
\`\`\`

## Monitoring & Maintenance

### Daily Checks

\`\`\`bash
# Check application status
pm2 status

# Check logs
pm2 logs

# Database connection
psql $DATABASE_URL -c "SELECT 1"
\`\`\`

### Weekly Tasks

1. Review error logs
2. Check payment transactions
3. Backup database
4. Update dependencies

### Monthly Tasks

1. Security audit
2. Performance review
3. Database optimization
4. Dependency updates

## Scaling

### Horizontal Scaling

1. Setup load balancer (AWS ELB, etc.)
2. Run multiple instances of application
3. Share database connection

### Database Scaling

1. Setup read replicas
2. Implement connection pooling
3. Optimize slow queries

## Troubleshooting

### Application won't start

\`\`\`bash
# Check logs
pm2 logs

# Verify environment variables
cat .env.production.local

# Rebuild
npm run build
pm2 restart all
\`\`\`

### Database connection fails

\`\`\`bash
# Test connection
psql $DATABASE_URL -c "SELECT 1"

# Check credentials in .env
cat .env.production.local | grep DATABASE
\`\`\`

### High CPU/Memory usage

1. Check active processes: \`pm2 monit\`
2. Check database queries
3. Optimize indexes
4. Implement caching

## Rollback Plan

\`\`\`bash
# If deployment fails
git revert HEAD
npm run build
pm2 restart all

# Restore database from backup
psql $DATABASE_URL < backup.sql
\`\`\`

## Support

For deployment issues:
- Email: support@lostandfound.com
- Documentation: See README.md
- Emergency: Contact team immediately

---

Deployment Guide v1.0 | Last Updated: November 2024
\`\`\`
