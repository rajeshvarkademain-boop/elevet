# Firebase Setup Guide for ElevateHive Pricing System

## 1. Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project"
3. Name your project (e.g., "elevatehive-pricing")
4. Enable Google Analytics (optional)
5. Create project

## 2. Set up Realtime Database

1. In Firebase Console, go to "Realtime Database"
2. Click "Create Database"
3. Choose "Start in test mode" for development
4. Select your preferred location
5. Click "Done"

## 3. Configure Database Rules

Replace the default rules with:

```json
{
  "rules": {
    "plans": {
      ".read": true,
      ".write": false
    },
    "subscribers": {
      ".read": false,
      ".write": true,
      "$subscriberId": {
        ".validate": "newData.hasChildren(['email', 'name', 'plan', 'timestamp'])"
      }
    }
  }
}
```

## 4. Add Sample Data

In the Realtime Database, add this structure:

```json
{
  "plans": [
    {
      "name": "Starter",
      "price": 499,
      "features": [
        "Meta Ads Management",
        "Basic Reporting Dashboard", 
        "Email Support",
        "Monthly Strategy Review"
      ],
      "popular": false,
      "description": "Perfect for small businesses starting their digital journey"
    },
    {
      "name": "Growth",
      "price": 999,
      "features": [
        "Full Funnel Ad Management",
        "Advanced Analytics Dashboard",
        "Weekly Performance Reports", 
        "Dedicated Account Manager"
      ],
      "popular": true,
      "description": "Ideal for growing businesses ready to scale"
    },
    {
      "name": "Elite",
      "price": "Custom",
      "features": [
        "Dedicated Marketing Manager",
        "24/7 Priority Support",
        "Weekly Strategy Calls",
        "Custom Integrations"
      ],
      "popular": false,
      "description": "Enterprise solution for established brands"
    }
  ]
}
```

## 5. Get Firebase Configuration

1. Go to Project Settings (gear icon)
2. Scroll to "Your apps" section
3. Click "Add app" and select Web (</>) 
4. Register your app with nickname "ElevateHive Web"
5. Copy the configuration object

## 6. Update JavaScript Configuration

Replace the firebaseConfig object in `assets/js/pricing.js`:

```javascript
const firebaseConfig = {
    apiKey: "your-actual-api-key",
    authDomain: "your-project.firebaseapp.com",
    databaseURL: "https://your-project-default-rtdb.firebaseio.com/",
    projectId: "your-project-id",
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "123456789",
    appId: "your-app-id"
};
```

## 7. Test the System

1. Open `pricing.html` in your browser
2. Verify pricing plans load from Firebase
3. Test subscription form submission
4. Check Firebase Database for new subscriber entries

## 8. Production Deployment

For production:

1. Update database rules to be more restrictive
2. Set up Firebase Authentication if needed
3. Configure proper CORS settings
4. Add error tracking and monitoring

## Security Notes

- Never expose Firebase Admin SDK keys in frontend code
- Use Firebase Security Rules to protect data
- Validate all user inputs on both client and server side
- Consider rate limiting for subscription submissions

## Database Structure

```
your-firebase-project/
├── plans/
│   ├── 0/ (Starter plan)
│   ├── 1/ (Growth plan)
│   └── 2/ (Elite plan)
└── subscribers/
    ├── subscriber-id-1/
    │   ├── email: "user@example.com"
    │   ├── name: "John Doe"
    │   ├── plan: "Growth"
    │   ├── price: 999
    │   ├── timestamp: 1640995200000
    │   └── status: "pending"
    └── subscriber-id-2/
        └── ...
```

## Next Steps

1. Set up email notifications for new subscriptions
2. Create admin dashboard to manage subscribers
3. Integrate with payment processing (Stripe, PayPal)
4. Add user authentication for account management
5. Implement subscription management features
