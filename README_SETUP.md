Setup & Run (Detale's Barbershop Booking App)

Create a project folder named detale-booking and copy all files from this document into their respective paths.

Install dependencies:
npm install


Set up Tailwind CSS (already configured, but ensure tailwind.config.js and postcss.config.js are present).

Create a Firebase project at https://console.firebase.google.com:

Enable Firestore (use test mode for development).
Enable Email/Password Authentication and create two accounts for testing:
Barber: e.g., barber@example.com, password: password123.
Developer: e.g., dev@example.com, password: dev123.
Both accounts access the same admin panel for testing purposes.


Optionally, enable Firebase Hosting for deployment.


Copy .env.local.example to .env.local and fill in your Firebase credentials (at minimum, the NEXT_PUBLIC_FIREBASE_* keys). For emails, configure SMTP details or replace lib/mail.js with a real implementation (e.g., using Nodemailer or SendGrid).

(Optional) Configure Firebase Security Rules for production:
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /availability/{doc} {
      allow read: if true;
      allow write: if request.auth != null;
    }
    match /appointments/{doc} {
      allow create: if true;
      allow read, update: if request.auth != null;
    }
  }
}

This allows public reads on availability, public creates on appointments, but only authenticated (barber or developer) updates/writes.

Run the app locally:
npm run dev


Open http://localhost:3000 in your browser.
Click "Admin Login" on the home page or go to /admin, then log in with either barber@example.com or dev@example.com.


Test the app:

Add availability dates/times via admin panel.
Book an appointment on the home page (select date, time, etc., then proceed to payment).
In admin, approve/deny appointments (emails log to console; implement real sending).


Deploy (optional):

To Vercel: Push to Git, connect repo to Vercel, add env vars.
To Firebase Hosting: Install Firebase CLI (npm install -g firebase-tools), run firebase init (select Hosting, use build as public dir), npm run build, then firebase deploy.



Notes:

Firestore collections: availability (doc ID = dateISO, fields: dateISO, times[]), appointments (auto ID, fields: name, email, service, price, dateISO, time, status, createdAt).
Emails: Currently placeholders; integrate a mailer in lib/mail.js.
Payments: Stubs; replace with real integrations (e.g., Stripe for cards, @solana/web3.js for Phantom).
For production: Add validation, error handling, and perhaps CAPTCHA for bookings.
