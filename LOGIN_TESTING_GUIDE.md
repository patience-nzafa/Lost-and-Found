# Lost & Found Platform - Login Testing Guide

## Test Account Created ✓

Your test account is ready to use:

**Email:** test@example.com
**Password:** password123
**Name:** Test User
**Phone:** +250788123456
**Status:** Verified

---

## How to Test Login

### Step 1: Go to Login Page
1. Open your website at http://localhost:3000
2. Click "Login" button in the header
3. You'll see the login form

### Step 2: Enter Credentials
- **Email:** test@example.com
- **Password:** password123
- Click "Login"

### Step 3: What Should Happen
✓ You should be logged in
✓ You'll be redirected to your dashboard
✓ You'll see your profile information
✓ You can upload documents or search for lost documents

---

## If Login Fails - Troubleshooting

### Issue 1: "Invalid Credentials" Error

**Cause:** Wrong email or password

**Solution:**
1. Double-check the email: `test@example.com` (exactly as shown)
2. Double-check the password: `password123` (no spaces)
3. Make sure Caps Lock is OFF
4. Try registering a new account instead

### Issue 2: "Database Connection Error"

**Cause:** Database is not responding

**Solution:**
1. Check your DATABASE_URL in `.env.local` is correct
2. Verify Neon is running at https://console.neon.tech/
3. Restart your dev server: `npm run dev`
4. Wait 5 seconds and try again

### Issue 3: "User Not Found"

**Cause:** The test user wasn't created properly

**Solution:**
1. Register a NEW account instead:
   - Go to http://localhost:3000/auth/register
   - Fill in the registration form
   - Create your own account
   - You'll be able to log in with those credentials

### Issue 4: Page Takes Too Long to Load

**Cause:** Server is slow or not responding

**Solution:**
1. Check your internet connection
2. Check if dev server is running: `npm run dev`
3. Open browser console (F12) and check for errors
4. Restart your dev server

---

## How to Register a New Account

If you don't want to use the test account:

1. Go to http://localhost:3000/auth/register
2. Fill in:
   - Full Name (your name)
   - Email (any valid email)
   - Password (at least 6 characters)
   - Phone Number (e.g., +250788123456)
3. Click "Register"
4. You'll be registered and can log in

---

## After Successful Login

Once logged in, you can:

✓ **Go to Dashboard** - See your profile and activity
✓ **Upload Documents** - If you're a finder
✓ **Search Documents** - If you're looking for your lost items
✓ **Manage Profile** - Update your information
✓ **View Transactions** - See payment history

---

## Common Questions

### Q: Can I use any email for the test account?
**A:** No, use exactly `test@example.com`

### Q: Can I change the test password?
**A:** Not easily. Better to register a new account with your own credentials.

### Q: What if registration also fails?
**A:** Check if your DATABASE_URL is correct and Neon is running.

### Q: Do I have to register to test?
**A:** No, you can use the test account: test@example.com / password123

---

## Next Steps After Testing Login

1. ✓ Test login with the test account
2. ✓ Register your own account
3. ✓ Test uploading a document (finder flow)
4. ✓ Test searching for documents (seeker flow)
5. ✓ Test payment process
6. ✓ Check your database to see data

---

## Database Verification

To verify users exist in your database:

1. Go to https://console.neon.tech/
2. Open your project
3. Click "SQL Editor"
4. Run this query:
   ```sql
   SELECT id, email, full_name, verified_phone FROM users;
   ```
5. You should see your test user and any registered accounts

---

## Getting Help

If login still doesn't work:

1. **Check console errors** - Open browser DevTools (F12)
2. **Check .env.local** - Make sure DATABASE_URL is set
3. **Restart server** - Stop and run `npm run dev` again
4. **Try registering** - Use the register page instead
5. **Check Neon** - Make sure your database is running

Good luck testing! 🚀
