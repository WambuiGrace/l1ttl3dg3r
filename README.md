# L1ttl3dg3r — Intelligent Receipt Tracker

An AI-powered SaaS application that lets users upload PDF receipts, 
automatically extracts structured data using AI agents, and manages 
usage through tiered billing plans.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Framework | Next.js 15 (App Router) |
| UI | React 19, TailwindCSS 4, shadcn/ui |
| Auth | Clerk |
| Backend & Database | Convex |
| AI Agent Workflows | Inngest |
| Billing & Plans | Schematic |
| Drag & Drop | dnd-kit |

---

## What's Built

### Authentication
- Clerk handles all auth — sign up, sign in, session management
- Middleware protects routes server-side
- The Header component conditionally renders navigation based on 
  auth state (My Receipts + Manage Plan when signed in; 
  Login when signed out)
- Convex queries are scoped to the authenticated user's Clerk ID

### PDF Upload
- Drag-and-drop dropzone (`PDFDropzone`) built with dnd-kit
- Accepts PDF files only (validated by MIME type and extension)
- Upload is gated by the user's active plan entitlement 
  (`scans` feature flag via Schematic) — shows remaining 
  scans and blocks upload when the limit is exceeded
- Files are uploaded to Convex file storage via a server action
- Receipt metadata (filename, size, MIME type, upload timestamp) 
  is written to the database immediately after upload with 
  status set to `pending`

### Database Schema (Convex)
Receipts table stores two categories of fields:

**Storage fields** (populated on upload):
- `userId`, `fileName`, `fileId`, `uploadedAt`, `size`, `mimeType`

**Extracted fields** (populated after AI processing — not yet active):
- `merchantName`, `merchantAddress`, `merchantContact`
- `transactionDate`, `transactionAmount`, `currency`
- `receiptSummary`, `fileDisplayName`
- `items[]` — array of line items with name, quantity, 
  unit price, and total price

**Status** — `pending` | `processed` | `error`

### Backend Mutations & Queries (Convex)
- `generateUploadUrl` — issues a short-lived upload URL for the client
- `storeReceipt` — inserts a new receipt document into the database
- `updateReceiptStatus` — updates processing status (auth-checked)
- `updateReceiptWithExtractedData` — writes AI-extracted fields 
  and marks receipt as `processed` (auth-checked)
- `deleteReceipt` — removes the receipt document and its stored 
  file (auth-checked)
- `getReceipts` — returns all receipts for the current user
- `getReceiptById` — returns a single receipt (auth-checked)
- `getReceiptDownloadUrl` — returns a temporary download URL for 
  the stored PDF

### Receipt List
- Table view of all uploaded receipts (`ReceiptList` component)
- Columns: file icon, name, upload date, file size, 
  total amount, status
- Status displayed as colour-coded badges: 
  yellow (pending), green (processed), red (error)
- Rows are clickable and navigate to the receipt detail page

### Billing & Plan Management
- Schematic provider wraps the app and identifies the user 
  on mount (by Clerk user ID and display name)
- `useSchematicEntitlement("scans")` gates the upload button 
  — shows allocation used and disables upload when exceeded
- `/manage-plan` page renders Schematic's customer portal 
  embed so users can view and change their subscription
- Temporary access tokens for the portal are issued 
  server-side via a Next.js server action

### Pages
| Route | Description |
|---|---|
| `/` | Marketing landing page — hero, features, pricing tiers |
| `/receipts` | Upload dropzone + receipt list table |
| `/manage-plan` | Schematic billing portal embed |

### Server Actions
| Action | Purpose |
|---|---|
| `uploadPDF` | Validates, uploads file, stores metadata in DB |
| `getTemporaryAccessToken` | Issues Schematic portal token |
| `getFileDownloadUrl` | Fetches a download URL for a stored PDF |

---

## Project Structure

```
l1ttl3dg3r/
├── app/                    # Next.js App Router pages
│   ├── page.tsx            # Landing / marketing page
│   ├── receipts/           # Receipt upload + list
│   ├── manage-plan/        # Billing portal
│   └── api/inngest/        # Inngest webhook endpoint
├── components/
│   ├── PDFDropzone.tsx     # Upload component
│   ├── ReceiptList.tsx     # Receipt table
│   ├── Header.tsx          # Navigation
│   ├── schematic/          # Billing embed components
│   └── ui/                 # shadcn/ui base components
├── convex/
│   ├── schema.ts           # Database schema
│   ├── receipts.ts         # Queries and mutations
│   └── auth.config.ts      # Clerk JWT config
├── actions/                # Next.js server actions
├── inngest/                # Inngest client (AI workflows)
└── lib/                    # Utilities and Convex HTTP client
```

---

## Environment Variables

```env
NEXT_PUBLIC_CONVEX_URL=
CLERK_JWT_ISSUER_DOMAIN=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_SCHEMATIC_KEY=
SCHEMATIC_API_KEY=
NEXT_PUBLIC_SCHEMATIC_CUSTOMER_PORTAL_COMPONENT_ID=
```

---

## Running the Project

```bash
# Install dependencies
pnpm install

# Start both Next.js and Convex dev servers
pnpm dev
```

`pnpm dev` runs a pre-step that syncs the Convex schema first 
(`convex dev --until-success`), then starts the Next.js frontend 
and Convex backend watcher in parallel.
