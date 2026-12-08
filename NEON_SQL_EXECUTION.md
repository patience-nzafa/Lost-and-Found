# How to Run SQL in Neon - Step by Step

## Problem You Might See
If you see: `ERROR: syntax error at or near "To"`

This means there's extra text in the query editor. **ALWAYS DELETE EVERYTHING FIRST!**

---

## STEP-BY-STEP GUIDE

### Step 1: Open Your Neon Dashboard
1. Go to https://console.neon.tech
2. Log in with your email
3. Click on your **Project Name** (e.g., "neon-db" or "lost-found")
4. Click on **SQL Editor** (left sidebar)

### Step 2: Clear the Query Editor
1. You'll see a text area with some pre-filled text
2. **Delete ALL text** - Select All (Ctrl+A or Cmd+A) then press Delete
3. The text area should be completely empty now

### Step 3: Copy the SQL Code
1. Go back to your v0 project files
2. Open `scripts/create-tables.sql`
3. **Select ALL the text** (Ctrl+A or Cmd+A)
4. **Copy it** (Ctrl+C or Cmd+C)

### Step 4: Paste into Neon
1. Click in the empty text area in Neon
2. **Paste the SQL** (Ctrl+V or Cmd+V)
3. Make sure ALL the code is there (you should see 6 CREATE TABLE statements)

### Step 5: Execute the SQL
1. Click the **"Execute" button** (green button with play icon) at the bottom
2. **Wait 3-5 seconds** for it to run
3. You should see: **"Query executed successfully"** ✅

### Step 6: Verify Tables Were Created
1. Click on **Tables** in the left sidebar
2. You should see 5 tables:
   - users
   - documents
   - claims
   - transactions
   - phone_verifications

If you see all 5 tables, you're done! ✅

---

## Common Issues

### Issue: "ERROR: syntax error at or near "To""
- **Fix**: Delete ALL text first, then paste fresh SQL

### Issue: "ERROR: relation already exists"
- **Fix**: This is fine! It means the tables already exist. You can ignore this.

### Issue: Nothing happens when I click Execute
- **Fix**: Make sure the SQL text is actually in the editor (paste again)

### Issue: I don't see the Execute button
- **Fix**: Scroll down in the Neon window - the button is at the bottom

---

## After Tables Are Created

Once you see all 5 tables, your database is ready! Now:

1. Add your `DATABASE_URL` to `.env.local` (you should already have this)
2. Restart your app: `npm run dev`
3. Try to register a new user

Done! 🎉
