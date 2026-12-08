# MTN Mobile Money Payment Integration Guide

## Overview

This guide explains how to integrate and test MTN Mobile Money payments in the Lost & Found platform.

## MTN API Endpoints

### Request to Pay (Money In)
Used when a document seeker wants to pay the finder.

**Endpoint:** `POST /collection/v1_0/requesttopay`

**Request Body:**
\`\`\`json
{
  "amount": "100000",
  "currency": "EUR",
  "externalId": "transaction-ref-12345",
  "payer": {
    "partyIdType": "MSISDN",
    "partyId": "+256701234567"
  },
  "payerMessage": "Document Recovery Payment",
  "payeeNote": "Payment for recovered passport"
}
\`\`\`

**Response:**
\`\`\`json
{
  "financialTransactionId": "12345678",
  "resourceUrl": "/collection/v1_0/requesttopay/12345678"
}
\`\`\`

### Check Transaction Status
Used to verify payment completion.

**Endpoint:** `GET /collection/v1_0/requesttopay/{referenceId}`

**Headers:**
\`\`\`
X-Reference-Id: {referenceId}
Authorization: Bearer {apiKey}
\`\`\`

**Response:**
\`\`\`json
{
  "financialTransactionId": "12345678",
  "status": "SUCCESSFUL",
  "reason": null,
  "amount": "100000",
  "currency": "EUR",
  "externalId": "transaction-ref-12345",
  "payer": {
    "partyIdType": "MSISDN",
    "partyId": "+256701234567"
  },
  "payerMessage": "Document Recovery Payment",
  "payeeNote": "Payment for recovered passport"
}
\`\`\`

## Testing MTN Payments

### Sandbox Testing

1. **Get Sandbox Credentials**
   - API Key: Available in sandbox environment
   - API Secret: Available in sandbox environment
   - API URL: `https://sandbox.mtn.co.ug/collection/v1_0`

2. **Test Phone Numbers**
   \`\`\`
   Valid test numbers:
   - +256701234567
   - +256702345678
   - +256703456789
   \`\`\`

3. **Testing Responses**
   \`\`\`
   For testing, MTN simulator returns:
   - Status: SUCCESSFUL
   - Status: FAILED (on specific test numbers)
   \`\`\`

## Integration Steps

### 1. Environment Variables
\`\`\`env
MTN_API_KEY=your_sandbox_api_key
MTN_API_SECRET=your_sandbox_api_secret
MTN_API_URL=https://sandbox.mtn.co.ug/collection/v1_0
\`\`\`

### 2. Payment Flow Implementation

\`\`\`typescript
// api/payments/initiate/route.ts
async function initiatePayment(amount, phoneNumber) {
  // Generate unique reference
  const referenceId = generateUUID();
  
  // Prepare request
  const payload = {
    amount: amount.toString(),
    currency: "EUR",
    externalId: referenceId,
    payer: {
      partyIdType: "MSISDN",
      partyId: phoneNumber,
    },
    payerMessage: "Lost & Found Document Recovery",
    payeeNote: "Payment for recovered document"
  };
  
  // Send to MTN API
  const response = await fetch(
    `${process.env.MTN_API_URL}/requesttopay`,
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${process.env.MTN_API_KEY}`,
        "X-Reference-Id": referenceId,
        "X-Secret": process.env.MTN_API_SECRET,
      },
      body: JSON.stringify(payload),
    }
  );
  
  return await response.json();
}
\`\`\`

### 3. Payment Status Verification

\`\`\`typescript
// api/payments/verify/route.ts
async function verifyPayment(referenceId) {
  const response = await fetch(
    `${process.env.MTN_API_URL}/requesttopay/${referenceId}`,
    {
      method: "GET",
      headers: {
        "Authorization": `Bearer ${process.env.MTN_API_KEY}`,
        "X-Secret": process.env.MTN_API_SECRET,
      },
    }
  );
  
  const data = await response.json();
  
  if (data.status === "SUCCESSFUL") {
    // Update database
    // Mark transaction as completed
    // Notify finder
  }
  
  return data;
}
\`\`\`

## Webhook Setup

### Receiving Payment Notifications

MTN sends webhooks when payments complete:

\`\`\`typescript
// api/webhooks/mtn/route.ts
export async function POST(request) {
  const { referenceId, status, amount } = await request.json();
  
  // Verify webhook signature
  const signature = request.headers.get("x-mtn-signature");
  if (!verifySignature(signature)) {
    return new Response("Unauthorized", { status: 401 });
  }
  
  // Update payment status
  if (status === "SUCCESSFUL") {
    await updatePaymentStatus(referenceId, "completed");
  }
  
  return new Response("OK", { status: 200 });
}
\`\`\`

## Error Handling

### Common Errors

\`\`\`
ResourceNotFoundException
- Transaction reference not found
- Check referenceId is correct

InvalidParametersException
- Phone number format invalid
- Use MSISDN format: +256XXXXXXXXX

ServiceUnavailableException
- MTN API temporarily down
- Implement retry logic with exponential backoff

UnauthorizedException
- API credentials invalid
- Check MTN_API_KEY and MTN_API_SECRET
\`\`\`

### Retry Logic

\`\`\`typescript
async function retryPaymentCheck(referenceId, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await verifyPayment(referenceId);
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      
      // Wait before retry (exponential backoff)
      await new Promise(r => 
        setTimeout(r, Math.pow(2, i) * 1000)
      );
    }
  }
}
\`\`\`

## Production Deployment

### Before Going Live

1. **Get Production Credentials**
   - Request live credentials from MTN
   - Complete KYC verification
   - Sign merchant agreement

2. **Update Environment**
   \`\`\`env
   MTN_API_URL=https://api.mtn.co.ug/collection/v1_0
   # Use production API key and secret
   \`\`\`

3. **Update Phone Format**
   - Production requires valid MTN numbers
   - Format: +256XXXXXXXXX (Uganda)
   - Adjust for your region

4. **Settlement Configuration**
   - Setup merchant settlement account
   - Configure payment routes
   - Test full transaction flow

## Monitoring & Logging

\`\`\`typescript
// Log all payment activities
console.log({
  timestamp: new Date(),
  event: 'payment_initiated',
  referenceId,
  amount,
  phoneNumber: maskPhoneNumber(phoneNumber),
  status: 'pending'
});

// Monitor transaction completion
console.log({
  timestamp: new Date(),
  event: 'payment_completed',
  referenceId,
  amount,
  status: 'success',
  completionTime: endTime - startTime + 'ms'
});
\`\`\`

## Support

- MTN Technical Support: https://www.mtn.co.ug/business/developer-portal
- Contact: developer@mtn.co.ug
- Emergency: +256XX XXXXXXX

---

Last Updated: November 2024
