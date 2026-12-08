# Neon Database Setup - Complete Step-by-Step Guide

## Your Current Status
✅ Neon Account: Connected
✅ DATABASE_URL: Already configured in `.env.local`
❌ Tables: Not created yet (0/5 tables)

## Step 1: Verify Your Connection (2 minutes)

Your DATABASE_URL is already configured. It looks like:
\`\`\`
postgresql://neondb_owner:npg_taKb3Hl1idXs@ep-lucky-night-adlrw1ea-pooler.c-2.us-east-1.aws.neon.tech/neondb?sslmode=require
\`\`\`

This means you're connected to Neon!

## Step 2: Create Database Tables (3 minutes)

You have TWO options:

### Option A: Using Neon Dashboard (Easiest - Recommended)
1. Go to https://console.neon.tech/
2. Log in with your Neon account
3. Click on your project name
4. Click on "SQL Editor" in the left sidebar
5. Click "New Query"
6. Copy the SQL below and paste it into the editor:

\`\`\`sql
-- Users table
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(255),
  phone_number VARCHAR(20),
  user_type VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Documents table
CREATE TABLE IF NOT EXISTS documents (
  id SERIAL PRIMARY KEY,
  finder_id INTEGER NOT NULL REFERENCES users(id),
  document_type VARCHAR(100) NOT NULL,
  description TEXT,
  photo_url VARCHAR(500),
  location VARCHAR(255),
  found_date TIMESTAMP,
  status VARCHAR(50),
  price_frw INTEGER,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (finder_id) REFERENCES users(id)
);

-- Claims table
CREATE TABLE IF NOT EXISTS claims (
  id SERIAL PRIMARY KEY,
  document_id INTEGER NOT NULL REFERENCES documents(id),
  claimant_id INTEGER NOT NULL REFERENCES users(id),
  status VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (document_id) REFERENCES documents(id),
  FOREIGN KEY (claimant_id) REFERENCES users(id)
);

-- Transactions table
CREATE TABLE IF NOT EXISTS transactions (
  id SERIAL PRIMARY KEY,
  claim_id INTEGER NOT NULL REFERENCES claims(id),
  amount_frw INTEGER NOT NULL,
  status VARCHAR(50),
  reference_code VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (claim_id) REFERENCES claims(id)
);

-- Phone verifications table
CREATE TABLE IF NOT EXISTS phone_verifications (
  id SERIAL PRIMARY KEY,
  phone_number VARCHAR(20) NOT NULL,
  otp_code VARCHAR(6),
  is_verified BOOLEAN DEFAULT FALSE,
  attempts INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP
);
\`\`\`

7. Click the **Execute** or **Run** button (usually blue button)
8. Wait for the message: "Query executed successfully"
9. Check the left sidebar - you should see 5 new tables

### Option B: Using Command Line (If you're comfortable with terminal)
1. Open your terminal
2. Run this command (replace the URL with your DATABASE_URL from `.env.local`):
\`\`\`bash
psql "postgresql://neondb_owner:npg_taKb3Hl1idXs@ep-lucky-night-adlrw1ea-pooler.c-2.us-east-1.aws.neon.tech/neondb?sslmode=require" < scripts/create-tables.sql
\`\`\`

3. If successful, you'll see: `CREATE TABLE` messages

## Step 3: Verify Tables Were Created (1 minute)

1. Go back to Neon Dashboard
2. In the left sidebar, you should see 5 tables:
   - ✅ users
   - ✅ documents
   - ✅ claims
   - ✅ transactions
   - ✅ phone_verifications

If you see all 5, you're done!

## Step 4: Test Your Database Connection (2 minutes)

1. Go back to your app in v0
2. Run it locally: `npm run dev`
3. Go to http://localhost:3000
4. Click "Register" button
5. Try creating a test account with:
   - Email: test@example.com
   - Password: TestPassword123
   - Name: Test User

If registration works, your database is connected!

## Troubleshooting

### Issue: "Syntax error near 'CREATE TABLE'"
**Solution:** 
- Copy and paste only the SQL code
- Make sure there's no extra text in the editor
- Try copying just the first CREATE TABLE statement first to test

### Issue: "Permission denied"
**Solution:**
- Check that your DATABASE_URL is correct
- Make sure you're using the connection string with password included

### Issue: "Relation already exists"
**Solution:**
- This means tables already exist (good!)
- Remove `IF NOT EXISTS` and try again, or just proceed to test

### Issue: Still getting "0 tables"
**Solution:**
- Refresh your Neon dashboard page (F5)
- Wait 10 seconds and check again
- Try executing the SQL again

## Next Steps

Once tables are created:
1. Your registration/login will work
2. Users can upload documents
3. Payment system will be active
4. Phone verification will work

That's it! Your Lost & Found platform is now ready to use!
