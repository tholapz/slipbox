# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Slipbox is a PromptPay payment verification system built with Bun and Elysia. It allows users to receive bills, make PromptPay transfers via QR code, and verify payments by scanning or uploading their payment slips. Payment data is stored in Grist (spreadsheet database).

## Development Commands

```bash
# Start development server with hot reload
bun run dev

# Start production server
bun run start

# Run tests
bun test
```

The application runs on port 3000 by default (http://localhost:3000).

## Architecture

### Core Flow
1. **Bill Display** (`GET /bills/:billId`) - Shows bill details and multi-step payment UI
2. **Payment Submission** (`POST /bills/:billId`) - Accepts QR code payload from slip, verifies payment
3. **Verification** - Calls external slip verification API, validates amount/receiver, updates Grist

### Key Components

**Bill.ts** - Grist database operations for bill records
- `loadBill(billId)` - Fetch bill by ID
- `updateBill(bill, updates)` - Update bill status/fields
- `isAlreadyPaid(discriminator)` - Check if slip already used (prevents reuse)

**verifyBill.ts** - Main verification orchestrator
- Calls `verifySlip()` to validate with external API
- Runs `validateVerifiedSlip()` to check amount/receiver match
- Updates bill status to `paid`, `verificationFailed`, or `verificationPending`

**verifySlip.ts** - Payment validation logic
- `verifySlip(payload)` - Calls external API with QR code data
- `validateVerifiedSlip()` - Validates amount (within 0.005 tolerance), receiver name, and account/PromptPay ID
- `matchWithMask()` - Matches account numbers with 'X' wildcards

**validatePayload.ts** - Pre-validation of QR payload format before API call

**pageResponse.ts** - HTML page renderer with Bootstrap, custom styling, and external scripts

**pageScroller.ts** - Multi-page UI component for 3-step payment flow (Bill Details → Transfer → Upload Slip)

### Bill Status States
- `unpaid` - Initial state
- `verificationPending` - Slip submitted, being verified
- `verificationFailed` - Verification failed (wrong amount, receiver, or duplicate slip)
- `paid` - Successfully verified and paid

### Frontend Features
- Uses ZXing library (loaded from CDN) to decode QR codes from uploaded images
- Supports both file upload and camera scanning via external service
- Client-side QR decoding extracts PromptPay payload before submission
- Multi-page scroller UI with animations

## Environment Variables

Required environment variables:
- `GRIST_DOC_URL` - Grist document API URL
- `SLIP_VERIFY_API_URL` - External slip verification API endpoint
- `SLIP_VERIFY_AUTHORIZATION` - Auth token for verification API
- `PROMPTPAY_ID` - PromptPay ID for generating payment QR codes
- `OWNER_ACCOUNT_NAME` - Pipe-separated list of accepted receiver names (e.g., "THAI|THAI PANGSAKULYANONT")
- `OWNER_ACCOUNT_NO` - Bank account number (supports 'X' wildcard matching)

## Dependencies
- **Elysia** - Web framework
- **Bun** - Runtime and package manager
- **grist-api** - Grist database client
- **promptpay-qr** - Generate PromptPay QR codes
- **promptparse** - Parse and validate Thai bank slip QR codes
- **ofetch** - HTTP client for API calls
- **@thai/html** - HTML templating with streaming support
