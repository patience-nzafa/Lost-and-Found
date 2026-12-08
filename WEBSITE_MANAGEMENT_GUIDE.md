# Lost & Found Website - Complete Management Guide

## Table of Contents
1. [User Roles & Access](#user-roles--access)
2. [For Document Finders](#for-document-finders)
3. [For Document Seekers/Losers](#for-document-seekers)
4. [Payment Management](#payment-management)
5. [Dashboard Features](#dashboard-features)
6. [Troubleshooting](#troubleshooting)

---

## User Roles & Access

### Role 1: Finder (Person who found the document)
- Upload photos of found documents
- View dashboard with their uploads
- Receive payments when documents are claimed
- Manage their profile and phone verification

### Role 2: Seeker/Loser (Person who lost the document)
- Search for lost documents by type and location
- View document details
- Verify document ownership
- Pay for recovery using MTN Mobile Money
- Track claims and payment history

### Role 3: Platform User (Your role - Website Owner)
- Monitor all transactions
- Track revenue from document recovery fees
- Manage user accounts
- Handle disputes and support

---

## For Document Finders

### Step 1: Register/Login
1. Visit: http://localhost:3000 or your deployed URL
2. Click "Found a Document?" or "Sign Up Now"
3. Enter your information:
   - Full Name
   - Email Address
   - Password (min 8 characters)
   - Phone Number (Rwanda format: +250...)
4. Click "Register"
5. You'll receive verification code via SMS
6. Enter the code to activate your account

### Step 2: Upload Found Documents
1. Go to Dashboard → "Upload Document"
2. Fill in document details:
   - **Document Type** (Passport, ID, Driving License, etc.)
   - **Description** (what you found, condition, etc.)
   - **Location Found** (where you discovered it)
   - **Upload Photo** (clear photo of the document)
3. Click "Submit"
4. Document appears on the platform with a unique ID
5. You receive a "Document Finder" badge on profile

### Step 3: Track Earnings
1. Go to Dashboard
2. View "My Uploads" section showing:
   - Document uploaded (with photo)
   - Current status (Available/Claimed/Paid)
   - Payment amount if claimed
   - Date uploaded
3. When claimed and paid:
   - You receive payment via MTN Mobile Money
   - Payment appears in "Transaction History"
   - Document marked as "Completed"

### Step 4: Manage Profile
1. Click "Profile" in navigation
2. Update information:
   - Phone number
   - Account details
   - View verification status
   - View your documents uploaded
   - View total earnings

---

## For Document Seekers

### Step 1: Browse & Search
1. Visit Homepage
2. Click "Search Documents" (no login needed initially)
3. Filter by:
   - **Document Type** (dropdown menu)
   - **Location** (select region)
4. View available documents with:
   - Photo of document
   - Document details
   - Location found
   - Recovery fee (in FRW)

### Step 2: Find Your Document
1. Browse the results
2. Click on a document to view:
   - Full photo
   - Complete details
   - Finder's information
   - Recovery price
   - "Claim This Document" button

### Step 3: Claim Your Document (Ownership Verification)
1. Click "Claim This Document"
2. You'll be prompted to login (or register if new)
3. Provide proof of ownership:
   - Answer security questions (e.g., last 4 digits of ID)
   - Describe identifying marks on document
   - Confirm personal information
4. Submit verification
5. If verified: Proceed to payment
6. If not verified: Try again or contact support

### Step 4: Pay & Recover
1. After ownership verified, click "Proceed to Payment"
2. Review payment details:
   - Document type
   - Recovery fee (in FRW)
   - MTN number to charge
3. Click "Pay with MTN Mobile Money"
4. Enter your MTN mobile number (+250...)
5. You'll receive USSD prompt on your phone
6. Approve the charge
7. After payment succeeds:
   - Document marked as "Claimed"
   - Finder receives payment
   - You receive contact details to arrange pickup

### Step 5: Arrange Pickup
1. After successful payment, you get:
   - Finder's verified phone number
   - Finder's location
   - Document reference number
2. Contact finder directly to arrange pickup
3. Meet safely in public location
4. Receive your document
5. Both parties confirm transaction complete

---

## Payment Management

### How Money Works

**Recovery Fees (You Pay as Seeker):**
\`\`\`
Passport              → 1,000 FRW
Driving License       → 500 FRW
National ID           → 300 FRW
Student Card          → 200 FRW
Bank Cards            → 250 FRW
Land Documents        → 1,500 FRW
Other Important Docs  → 250 FRW
\`\`\`

**Payment Flow:**
1. You pay via MTN Mobile Money
2. Platform takes 20% as service fee
3. Finder receives 80% of the fee
4. Payment is instant and automatic

### Track Payments

**As a Finder:**
1. Dashboard → "Transaction History"
2. See all payments received
3. View payment dates and amounts
4. Print transaction receipts

**As a Seeker:**
1. Dashboard → "My Claims"
2. See all documents claimed
3. View payment confirmations
4. Download payment receipts

### Payment Issues

**If payment fails:**
1. Check MTN mobile money balance
2. Ensure correct phone number format (+250...)
3. Try payment again
4. Contact support if issue persists

**If payment succeeded but status doesn't update:**
1. Wait 2-3 minutes for verification
2. Refresh the page
3. Check "Pending Transactions"
4. Contact support with transaction reference

---

## Dashboard Features

### Finder Dashboard

**My Uploads Section:**
- List of all documents you've uploaded
- Status (Active/Claimed/Completed)
- Number of views per document
- Earnings from each document

**Transaction History:**
- All payments received
- Payment dates and amounts
- Payment method
- Payment status

**Earnings Summary:**
- Total documents uploaded
- Total earnings (FRW)
- Pending payments
- Completed transactions

**Profile Management:**
- Update personal information
- Verify/update phone number
- View verification status
- Download earnings report

### Seeker Dashboard

**My Claims Section:**
- Documents you've claimed
- Claim status (Pending/Verified/Completed)
- Document photos and details
- Payment status
- Finder contact info (after payment)

**Search History:**
- Recent searches
- Saved documents (favorites)
- Recently viewed documents

**Transaction History:**
- All payments made
- Payment status
- Document references
- Receipts and confirmations

**Profile Management:**
- Update personal information
- Verify/update phone number
- View account security
- Download claim history

---

## How to Use Key Features

### Feature 1: Phone Verification

**Why needed:**
- Ensures you're a real person
- Prevents fraud and abuse
- Required for payments

**How to verify:**
1. Register your account
2. System sends SMS with verification code
3. Enter code in "Verify Phone" page
4. Account becomes verified
5. You can now upload/claim documents

**If code doesn't arrive:**
1. Wait 2-3 minutes
2. Request new code
3. Check SMS spam folder
4. Contact support

### Feature 2: Document Uploads

**Supported document types:**
- Passports
- Driving Licenses
- National IDs
- Bank Cards
- Student Cards
- Land Documents
- Other Important Documents

**Photo requirements:**
- Clear, readable photo
- All document details visible
- Good lighting
- JPEG or PNG format
- Maximum 5MB file size

### Feature 3: Search & Filters

**Filter options:**
1. **Document Type** - Select specific document
2. **Location** - Filter by province/district
3. **Date Range** - Filter by upload date
4. **Status** - Available, Claimed, Completed

**Search tips:**
- Use specific document type for best results
- Narrow location to your area
- Check recent uploads first
- View document details before claiming

### Feature 4: Ownership Verification

**Verification process:**
1. Select document to claim
2. Answer identity questions:
   - Last 4 digits of document number
   - Your date of birth
   - Specific marks/numbers on document
3. Submit answers
4. System verifies
5. If verified → Proceed to payment
6. If not verified → Try again or contact support

**Tips for verification:**
- Answer accurately based on your actual document
- Have your document details ready
- Don't guess the answers
- Use actual personal information

---

## Navigation Guide

### Main Menu (Top Navigation)

1. **Home** - Platform homepage
2. **Found a Document?** - Go to upload page
3. **Search Documents** - Browse all documents
4. **Dashboard** - Your personal dashboard
5. **Profile** - Manage your account
6. **About** - Learn about platform
7. **FAQ** - Frequently asked questions
8. **Support** - Contact support
9. **Logout** - Sign out

### Quick Access

**For Finders:**
- Upload Document (quick upload new found document)
- My Dashboard (view your uploads and earnings)
- Profile (manage account)

**For Seekers:**
- Browse Documents (quick search)
- My Dashboard (view your claims)
- Profile (manage account)

---

## Common Tasks & How to Complete Them

### Task 1: Upload a Passport You Found
1. Click "Found a Document?" on homepage
2. Select "Passport" from document type
3. Upload clear photo of passport
4. Fill in where you found it
5. Add any useful details (condition, location specifics)
6. Click "Upload Now"
7. Document goes live immediately
8. You can view it in "My Uploads"

### Task 2: Find Your Lost National ID
1. Click "Search Documents" on homepage
2. Filter by "National ID"
3. Filter by your location (province/district)
4. Browse results
5. Click document that looks like yours
6. Verify it's yours by answering questions
7. Pay recovery fee (300 FRW via MTN)
8. Contact finder to arrange pickup

### Task 3: Check Your Earnings (as Finder)
1. Login to your account
2. Click "Dashboard"
3. Find "Earnings Summary" section
4. View total earned and recent payments
5. Click "Transaction History" to see details
6. Download earnings report if needed

### Task 4: Track a Claim (as Seeker)
1. Login to your account
2. Click "Dashboard"
3. Go to "My Claims" section
4. Find the document you claimed
5. View current status
6. See payment confirmation
7. Get finder's contact info

### Task 5: Update Your Phone Number
1. Click "Profile" in navigation
2. Find "Phone Number" section
3. Click "Change Phone Number"
4. Enter new number in +250 format
5. Receive verification code via SMS
6. Enter code to confirm
7. Phone number updated

---

## Important Information

### Document Status Meanings

- **Active** - Uploaded and waiting for someone to claim
- **Claimed** - Someone claims this is their document
- **Verification Pending** - Awaiting ownership verification
- **Verified** - Ownership confirmed, waiting for payment
- **Paid** - Payment received, transaction complete
- **Completed** - Document recovered, transaction done

### Payment Status Meanings

- **Pending** - Payment processing (usually 1-3 minutes)
- **Processing** - MTN verifying payment
- **Successful** - Payment complete and verified
- **Failed** - Payment didn't go through, try again
- **Disputed** - Issue with payment, contact support

---

## Troubleshooting

### Problem: Can't Register Account

**Solution:**
1. Check internet connection
2. Use different email address
3. Ensure password is 8+ characters
4. Use correct phone format: +250XXXXXXXXX
5. Clear browser cache and try again
6. Contact support if still failing

### Problem: Phone Verification Code Not Received

**Solution:**
1. Wait 2-3 minutes (SMS can be slow)
2. Check spam/junk SMS folder
3. Request new code
4. Check phone number is correct
5. Try adding country code: +250XXXXXXXXX
6. Contact support for help

### Problem: Payment Failed

**Solution:**
1. Check MTN mobile money balance
2. Ensure you have enough credit
3. Verify phone number is registered with MTN
4. Try payment again
5. Try different MTN mobile number
6. Wait a few minutes and retry

### Problem: Can't Find My Document

**Solution:**
1. Use specific document type filter
2. Search in multiple nearby locations
3. Check if already claimed (status: Completed)
4. Adjust search date range
5. Contact support with document details
6. Post request for help in support

### Problem: Ownership Verification Failed

**Solution:**
1. Double-check document details accuracy
2. Have physical document available when answering
3. Use exact personal information
4. Try verification again
5. If still failing, contact support
6. Provide supporting documents as proof

### Problem: Can't Download Receipt

**Solution:**
1. Ensure you're logged in
2. Go to Transaction History
3. Find the transaction
4. Click "Download Receipt"
5. If button missing, wait 24 hours and try
6. Contact support for digital copy

### Problem: Finder Won't Respond

**Solution:**
1. Wait 24 hours for response
2. Send follow-up message
3. Contact support with document reference
4. Platform can help mediate
5. In case of fraud, report to support
6. You may get refund if unable to recover

---

## Support & Help

**How to Contact Support:**
1. Click "Support" in footer or menu
2. Fill in issue details
3. Attach relevant screenshots
4. Submit ticket
5. Support responds within 24 hours

**What to Include in Support Request:**
- Your issue/problem
- Document reference number (if applicable)
- Transaction reference (if applicable)
- Screenshots of the issue
- Phone number for contact
- Preferred contact method (email/SMS)

**Common Support Topics:**
- Registration and login issues
- Payment problems
- Document upload errors
- Verification failures
- Account recovery
- Dispute resolution
- General inquiries

---

## Tips & Best Practices

### For Finders - Maximize Your Earnings:
1. Upload clear, readable photos
2. Add detailed descriptions
3. Include exact location where found
4. Upload immediately (fresh documents get more views)
5. Keep your profile complete and verified
6. Respond quickly to seeker messages
7. Be honest about document condition

### For Seekers - Recover Documents Safely:
1. Search regularly (new documents uploaded daily)
2. Answer verification questions accurately
3. Don't meet alone - meet in public places
4. Bring ID for final verification
5. Don't pre-pay outside platform
6. Use platform payment system for safety
7. Report any suspicious behavior

### For All Users - Stay Safe:
1. Never share passwords or verification codes
2. Don't conduct business outside the platform
3. Report suspicious users to support
4. Keep your phone number updated
5. Use strong, unique passwords
6. Verify before payment/collection
7. Trust your instincts - if something feels wrong, it probably is

---

## Frequently Asked Questions (FAQ)

**Q: Is the platform really free to use?**
A: Registration and searching are free. Only seekers pay a small recovery fee when claiming a document.

**Q: How long does payment take?**
A: Usually 1-3 minutes after you approve MTN charge.

**Q: What if I can't find my document?**
A: Try different searches, ask support for help, or post a request.

**Q: How do I know if a finder is trustworthy?**
A: All finders are phone-verified. Check their profile and reviews.

**Q: Can I edit my document after uploading?**
A: No, but you can delete and re-upload if needed.

**Q: What happens if payment fails?**
A: Try again. If still failing, contact support for troubleshooting.

**Q: Can I upload multiple documents at once?**
A: No, one at a time. But it only takes 1 minute per document.

**Q: Are my documents really secure?**
A: Yes! All data encrypted, phone-verified users only, ownership verified before payment.

---

## Getting Started Checklist

- [ ] Create account (Finder or Seeker role)
- [ ] Verify phone number with SMS code
- [ ] Complete your profile
- [ ] For Finders: Upload first document
- [ ] For Seekers: Search for lost document
- [ ] Understand payment process
- [ ] Know support contact details
- [ ] Read Terms & Conditions
- [ ] Join the community responsibly

---

**Last Updated:** December 2024
**Version:** 1.0
**For Technical Support:** Contact support@lostandfound.rw
