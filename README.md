# React Firebase Stripe App

A React application integrating **Firebase** for authentication and **Stripe** for subscription billing.  
It demonstrates a complete subscription flow: login, plan selection, payment, and webhook-based subscription management.

---

##  Features

- Firebase Authentication (Email/Password, OAuth optional)  
- Stripe integration for subscription payments  
- Webhook handling with Firebase Cloud Functions  
- Subscription-based access control  
- Modular React + TypeScript project structure  

---

##  Project Structure

```

React-Firebase-Stripe-App/
├── public/                  # Static assets
├── src/
│   ├── components/          # Reusable UI components
│   ├── pages/               # Route-level components
│   ├── services/            # Firebase & Stripe helpers
│   ├── contexts/            # Context providers (Auth, Subscription)
│   ├── routes/              # Routing & protected routes
│   ├── App.tsx              # Main App with Router
│   └── index.tsx            # Entry point
├── functions/               # Firebase Cloud Functions (Stripe webhooks, backend)
├── .env                     # Environment variables (ignored in git)
├── firebase.json            # Firebase configuration
├── package.json
├── tsconfig.json
└── README.md

````

---

##  Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/inders2290-source/React-Firebase-Stripe-App.git
cd React-Firebase-Stripe-App
````

### 2. Install dependencies

```bash
npm install
cd functions
npm install
cd ..
```

### 3. Configure environment variables

Create a `.env` file in both the **root** and **functions/** folder.

**Root `.env`:**

```env
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
```

**functions/.env:**

```env
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_webhook_secret
```

### 4. Run locally

```bash
npm start
```

The app runs at: [http://localhost:3000](http://localhost:3000)

### 5. Deploy Firebase Functions

```bash
cd functions
firebase deploy --only functions
```

---

##  Subscription Flow

1. User signs up or logs in with Firebase Auth
2. User selects a subscription plan → Stripe Checkout opens
3. Stripe processes payment → webhook triggers Firebase Function
4. Firestore updates subscription status
5. App checks subscription and grants premium access if active

---

