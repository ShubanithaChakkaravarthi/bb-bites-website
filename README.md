# BB Bites: Baked with Love

A website for a home bakery. Customers browse the menu and place orders, and the owner manages orders through a private admin panel.

## Features

**Storefront (`index.html`)**
- Browse the bakery's menu and the story behind the brand
- Place orders directly over WhatsApp
- Find the bakery on Instagram and Google Maps

**Admin panel (`admin.html`)**
- Secure login with Firebase Authentication
- Password reset by email code
- View incoming orders in real time from Firebase Realtime Database
- Update order status (each status has its own label)
- Contact a customer on WhatsApp with a ready-made status message

## Technologies

- HTML, CSS, and vanilla JavaScript (no framework)
- Firebase Authentication and Realtime Database
- Google Fonts (Cormorant Garamond, Outfit)
- WhatsApp click-to-chat links

## Getting Started

1. Create a Firebase project and enable Authentication (Email/Password) and Realtime Database.
2. Replace the `firebaseConfig` values in both files with your own project's settings.
3. Open `index.html` in a browser to preview the storefront.
4. Open `admin.html` and sign in with your admin account.

## Security

Firebase config values are safe to be public, but your data is protected only by your database rules. Set rules so that only signed-in admins can read and write orders.

## Author

**Shubanitha Chakkaravarthi**: Electronics and Communication Engineering student
[GitHub](https://github.com/ShubanithaChakkaravarthi) · [LinkedIn](https://linkedin.com/in/shubanitha-chakkaravarthi-46540b338)
