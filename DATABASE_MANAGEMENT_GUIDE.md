# Lost & Found - Database Management Guide

## Overview
Your Lost & Found platform uses **PostgreSQL** hosted on **Neon** - a serverless database platform. This guide shows you how to manage your database.

---

## Part 1: Viewing Your Database

### Option 1: Neon Dashboard (Easiest)

**Step 1: Open Neon Console**
- Go to: https://console.neon.tech/
- Sign in with your email
- Select your project: "Lost and Found"

**Step 2: View Tables**
- Click on your project
- On the left sidebar, you'll see: **Browser**
- Expand it to see all your tables:
  - `users` - All registered users
  - `documents` - All found documents
  - `claims` - User claims on documents
  - `transactions` - Payment records
  - `phone_verifications` - Phone verification records

**Step 3: View Table Data**
- Click any table name (e.g., "documents")
- You'll see all the data in that table
- You can scroll right/left to see all columns
- Click any row to view/edit details

### Option 2: SQL Query (Advanced)

To view specific data, you can run SQL queries in Neon:

**View all users:**
\`\`\`sql
SELECT id, email, full_name, verified_phone, created_at FROM users;
\`\`\`

**View all uploaded documents:**
\`\`\`sql
SELECT id, document_type, status, location_found, posted_date FROM documents;
\`\`\`

**View all payments:**
\`\`\`sql
SELECT id, amount, status, payment_method, created_at FROM transactions;
\`\`\`

---

## Part 2: Understanding Your Database Tables

### 1. USERS Table
**Purpose:** Stores information about all registered users (finders and seekers)

**Columns:**
- `id` - Unique user identifier
- `email` - User email address
- `phone_number` - User phone (optional)
- `password_hash` - Encrypted password
- `full_name` - User's full name
- `verified_phone` - Is phone verified? (true/false)
- `verified_email` - Is email verified? (true/false)
- `avatar_url` - Profile picture link
- `bio` - User description
- `created_at` - When user registered
- `updated_at` - Last update time

**Example query to find a user:**
\`\`\`sql
SELECT * FROM users WHERE email = 'john@example.com';
\`\`\`

### 2. DOCUMENTS Table
**Purpose:** Stores all found documents uploaded by finders

**Columns:**
- `id` - Document unique ID
- `finder_id` - ID of person who found it
- `document_type` - Type (passport, license, etc.)
- `document_image_url` - Photo of document
- `description` - Finder's description
- `location_found` - Where it was found
- `status` - Current status (available/claimed/expired)
- `found_date` - When it was found
- `posted_date` - When it was uploaded
- `amount_charged` - Recovery fee in FRW

**Example query to find available documents:**
\`\`\`sql
SELECT * FROM documents WHERE status = 'available' ORDER BY posted_date DESC;
\`\`\`

### 3. CLAIMS Table
**Purpose:** Tracks when seekers claim documents

**Columns:**
- `id` - Claim ID
- `document_id` - Which document
- `claimant_id` - Who claimed it
- `claimed_date` - When claimed
- `status` - Claim status (pending/verified/completed/rejected)
- `proof_text` - Proof of ownership

**Example query to see pending claims:**
\`\`\`sql
SELECT c.id, d.document_type, u.email, c.status FROM claims c
JOIN documents d ON c.document_id = d.id
JOIN users u ON c.claimant_id = u.id
WHERE c.status = 'pending';
\`\`\`

### 4. TRANSACTIONS Table
**Purpose:** Tracks all payments

**Columns:**
- `id` - Transaction ID
- `claimant_id` - Who paid
- `finder_id` - Who receives payment
- `document_id` - Which document
- `amount` - Payment amount in FRW
- `payment_method` - How they paid (MTN Mobile Money)
- `transaction_ref` - Payment reference number
- `status` - Payment status (pending/completed/failed)
- `created_at` - When payment started
- `completed_at` - When payment finished

**Example query to see today's payments:**
\`\`\`sql
SELECT * FROM transactions 
WHERE DATE(created_at) = CURRENT_DATE
ORDER BY created_at DESC;
\`\`\`

### 5. PHONE_VERIFICATIONS Table
**Purpose:** Tracks phone number verification attempts

**Columns:**
- `id` - Verification record ID
- `user_id` - Which user
- `phone_number` - Phone being verified
- `verification_code` - OTP code sent
- `code_expires_at` - When code expires
- `verified` - Is verified? (true/false)
- `created_at` - When verification started

---

## Part 3: Common Management Tasks

### Task 1: Check How Many Users You Have

**Run this query:**
\`\`\`sql
SELECT COUNT(*) as total_users FROM users;
\`\`\`

**To see them by status:**
\`\`\`sql
SELECT 
  COUNT(*) as total,
  SUM(CASE WHEN verified_phone THEN 1 ELSE 0 END) as phone_verified,
  SUM(CASE WHEN verified_email THEN 1 ELSE 0 END) as email_verified
FROM users;
\`\`\`

### Task 2: Find Your Top Finders (Most Documents Uploaded)

\`\`\`sql
SELECT 
  u.id,
  u.full_name,
  u.email,
  COUNT(d.id) as documents_uploaded,
  COUNT(CASE WHEN d.status = 'available' THEN 1 END) as still_available
FROM users u
LEFT JOIN documents d ON u.id = d.finder_id
GROUP BY u.id, u.full_name, u.email
ORDER BY documents_uploaded DESC
LIMIT 10;
\`\`\`

### Task 3: Check Total Revenue (Money You Earned)

\`\`\`sql
SELECT 
  COUNT(*) as total_transactions,
  SUM(amount) as total_revenue,
  AVG(amount) as average_payment,
  SUM(CASE WHEN status = 'completed' THEN amount ELSE 0 END) as confirmed_revenue
FROM transactions;
\`\`\`

### Task 4: Find Unclaimed Documents (Still Available)

\`\`\`sql
SELECT 
  d.id,
  d.document_type,
  u.full_name as finder_name,
  d.location_found,
  d.posted_date,
  d.amount_charged
FROM documents d
JOIN users u ON d.finder_id = u.id
WHERE d.status = 'available'
ORDER BY d.posted_date DESC;
\`\`\`

### Task 5: See Pending Claims Waiting for Payment

\`\`\`sql
SELECT 
  c.id as claim_id,
  d.document_type,
  u1.full_name as seeker_name,
  u2.full_name as finder_name,
  d.amount_charged,
  c.claimed_date
FROM claims c
JOIN documents d ON c.document_id = d.id
JOIN users u1 ON c.claimant_id = u1.id
JOIN users u2 ON d.finder_id = u2.id
WHERE c.status = 'pending'
ORDER BY c.claimed_date DESC;
\`\`\`

### Task 6: Check Failed Payments

\`\`\`sql
SELECT 
  t.id,
  u1.email as seeker_email,
  u2.email as finder_email,
  t.amount,
  t.status,
  t.created_at
FROM transactions t
JOIN users u1 ON t.claimant_id = u1.id
JOIN users u2 ON t.finder_id = u2.id
WHERE t.status = 'failed'
ORDER BY t.created_at DESC;
\`\`\`

### Task 7: Find Recently Registered Users

\`\`\`sql
SELECT 
  id,
  full_name,
  email,
  phone_number,
  verified_phone,
  created_at
FROM users
ORDER BY created_at DESC
LIMIT 20;
\`\`\`

---

## Part 4: How to Run Queries

### Method 1: Using Neon Dashboard

**Step 1:** Go to https://console.neon.tech/

**Step 2:** Click "SQL Editor" in the left menu

**Step 3:** Paste one of the queries from above

**Step 4:** Click "Execute" button (or press Ctrl+Enter)

**Step 5:** View the results below

### Method 2: Using Your App

Your app also has access to the database through your code. The database connection is in:
- File: `lib/db.ts`
- It connects using your `DATABASE_URL` environment variable

---

## Part 5: Database Health Checks

### Check 1: Database Connection Status

**Query:**
\`\`\`sql
SELECT version();
\`\`\`

If this returns a version number, your database is connected properly.

### Check 2: Check Table Sizes

\`\`\`sql
SELECT 
  table_name,
  pg_size_pretty(pg_total_relation_size(table_schema||'.'||table_name)) as size
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY pg_total_relation_size(table_schema||'.'||table_name) DESC;
\`\`\`

### Check 3: Find Slow Queries

If your app is slow, check: https://console.neon.tech/ → Monitoring

---

## Part 6: Backing Up Your Data

Neon automatically backs up your data, but you can also:

**Option 1: Export via Neon**
1. Go to Neon console
2. Look for "Backup" option
3. Download SQL dump

**Option 2: Query and Save Results**
- Run any SELECT query
- Export results as CSV/JSON

---

## Part 7: Important Rules

**DO:**
- ✅ Run SELECT queries (they don't change anything)
- ✅ Create backups before running UPDATE/DELETE
- ✅ Use the Neon dashboard regularly
- ✅ Monitor database performance

**DON'T:**
- ❌ Delete tables accidentally
- ❌ Delete user records without backup
- ❌ Modify schema (table structure) without testing first
- ❌ Share your DATABASE_URL with anyone

---

## Part 8: Need Help?

**If your database is not working:**

1. Check DATABASE_URL in `.env.local`
2. Verify Neon connection: `SELECT version();`
3. Check if all 5 tables exist
4. Look at error messages in your app

**Common Issues:**

| Issue | Solution |
|-------|----------|
| "Connection refused" | Check if DATABASE_URL is correct |
| "Table not found" | Run the SQL schema from `scripts/init-db.sql` |
| "Too many connections" | Restart your app or wait a few minutes |
| "Payment not recording" | Check transactions table for errors |

---

## Summary

Your database has:
- **5 tables** storing all platform data
- **Automatic backups** by Neon
- **Easy access** through Neon dashboard
- **Direct SQL access** for advanced queries

Use this guide to manage, monitor, and understand your Lost & Found platform data!
