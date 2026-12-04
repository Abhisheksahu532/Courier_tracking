# CourierTrack

CourierTrack is a role-based courier management web application for tracking shipments and coordinating package workflows between customers, office managers, and administrators.

> **Note:** The current implementation uses an in-browser mock API and temporary in-memory data rather than a backend server or database.

## Features

- Public package tracking by tracking number
- Package status timeline and delivery details
- Customer package creation and tracking
- Office manager package status updates and courier assignments
- Administrator package approvals and operational metrics
- Role-based routing for customers, office managers, administrators, and couriers
- Persistent authentication state through Zustand

## Tech Stack

- **Framework & Build:** React 18, TypeScript, Vite
- **Routing & State:** React Router, TanStack React Query, Zustand
- **HTTP & Forms:** Axios, React Hook Form, Zod
- **Styling & Icons:** Tailwind CSS, Lucide React

## Project Structure

```text
src/
├── components/
│   ├── Layout.tsx         # Shared navigation, footer, and page layout
│   └── PrivateRoute.tsx   # Role and authentication route protection
├── lib/
│   └── api.ts             # Mock authentication and application API
├── pages/
│   ├── LoginPage.tsx
│   ├── TrackingPage.tsx
│   ├── CustomerDashboard.tsx
│   ├── OfficeManagerDashboard.tsx
│   └── AdminDashboard.tsx
├── store/
│   └── auth.ts            # Persisted Zustand authentication store
├── types/
│   └── index.ts           # Shared domain and status types
├── App.tsx                # Application routes and query provider
├── main.tsx               # React application entry point
└── flow.mmd               # Courier workflow diagram
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
git clone [https://github.com/Abhisheksahu532/Courier_tracking.git](https://github.com/Abhisheksahu532/Courier_tracking.git)
cd Courier_tracking
npm install
```

### Development

```bash
npm run dev
```

Open the URL displayed by Vite, typically `http://localhost:5173`.

### Production Build

```bash
npm run build
npm run preview
```

### Lint

```bash
npm run lint
```

## Demo Accounts

The mock credentials are defined in `src/lib/api.ts`. All demo passwords are **`1234`**.

| Role | Username | Password |
| :--- | :--- | :--- |
| Administrator | `admin` | `1234` |
| Mumbai Office Manager | `mumbai_manager` | `1234` |
| Bangalore Office Manager | `bangalore_manager` | `1234` |
| Customer | `john_customer` | `1234` |

## Package Tracking

A package included by default has the tracking number:

```text
TN20240001
```

### Package Statuses

- `PENDING`
- `REGISTERED`
- `IN_TRANSIT`
- `AT_HUB`
- `OUT_FOR_DELIVERY`
- `DELIVERED`
- `CANCELLED`

## Current Limitations

- Data is stored in memory and resets when the page reloads.
- Authentication uses mock users and a mock JWT token.
- API calls in `src/lib/api.ts` are simulated; no backend endpoints are configured.
- Courier assignment and delivery actions are partially implemented.
- Customer package creation always assigns the same hard-coded sender.
- Package filtering is not connected to real customer or courier identities.
