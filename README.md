# CirculaID

A mobile application that connects individuals with local service providers, making it easier to discover skills, arrange services, and manage hiring requests in one place.

CirculaID also gives service providers a platform to showcase their skills, communicate with potential clients, and build their professional reputation through customer reviews.

## How It Works

Imagine someone looking for a local service provider to repair a leaking sink.

1. **Discover** — Browse available service providers, explore their skills, and review customer feedback.
2. **Request** — Submit a hiring request with the required service details and location.
3. **Coordinate** — Communicate directly with the service provider and agree on pricing.
4. **Complete** — Confirm the completed work, generate a receipt, and leave a review.

## Key Features

- **Dual-Role Accounts** — Switch between client and service provider views.
- **Service Listings** — Publish skills and discover available services.
- **Hiring Management** — Accept, decline, and monitor service requests.
- **In-App Messaging** — Coordinate service details and negotiate pricing.
- **AI-Generated Review Summaries** — Summarize customer feedback to help clients evaluate service providers.
- **Transaction Management** — Simulate payments, confirm completed work, and generate digital receipts.
- **Ratings and Reviews** — Share feedback and build service provider reputation.

## Technology Stack

| Category | Technology |
| --- | --- |
| Mobile | React Native, Expo, Expo Router |
| Language | TypeScript |
| UI Components | React Native Paper |
| Backend | Supabase, Edge Functions |
| Database | PostgreSQL |
| AI Integration | Google Gemini API |

## Current Status

The core service discovery, hiring, messaging, and review workflows have been implemented.

Payment transactions currently use simulated funds to demonstrate the complete hiring and payment workflow without processing real money.

## Development

<details>
<summary>Installation and Setup</summary>

### Install dependencies

```bash
npm install
```

### Environment configuration

Create a local `.env` file in the project root.

```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Configure a Supabase development project using the database migrations available in this repository.

AI-powered features require the corresponding Supabase Edge Functions and a server-side Gemini API key.

### Start the application

```bash
npm start
```

### Run lint checks

```bash
npm run lint
```

</details>
