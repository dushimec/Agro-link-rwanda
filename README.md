# Agro Link Rwanda - Mobile UI Preview

A mobile-first agriculture marketplace app UI built with pure HTML, CSS, and minimal JavaScript.

## 🌾 About

Agro Link Rwanda connects farmers directly with buyers across Rwanda, enabling easy product listing, ordering, and communication.

## 📱 Pages

1. **[`index.html`](index.html)** - Home page with product feed
2. **[`product.html`](product.html)** - Product details page
3. **[`chat.html`](chat.html)** - Messaging interface
4. **[`post-product.html`](post-product.html)** - Farmer product posting form
5. **[`dashboard.html`](dashboard.html)** - Farmer dashboard with stats and orders
6. **[`login.html`](login.html)** - Login/signup page
7. **[`style.css`](style.css)** - Shared styles

## 🎨 Design System

### Colors
- **Primary Green**: `#22c55e` - Main accent color
- **Dark Background**: `#07140c` - Main background
- **Dark Secondary**: `#0b2817` - Secondary background
- **Light Text**: `#f0fdf4` - Primary text color

### Features
- ✅ Mobile-first responsive design (max-width: 420px)
- ✅ Centered mobile frame with rounded corners and shadow
- ✅ Bottom navigation bar (Home, Post, Orders, Profile)
- ✅ Card-based layout with soft shadows
- ✅ Rounded corners (12-18px)
- ✅ Green primary buttons and outline secondary buttons
- ✅ Emoji icons for visual appeal
- ✅ Interactive elements with JavaScript

## 🚀 Getting Started

Simply open [`index.html`](index.html) in your browser to view the app.

```bash
# Open in default browser
start index.html  # Windows
open index.html   # macOS
xdg-open index.html  # Linux
```

Or use a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js (with http-server)
npx http-server
```

Then navigate to `http://localhost:8000`

## 📐 Mobile Frame

The app uses a centered mobile frame that:
- Displays at 420px max width on desktop
- Scales to full width on mobile devices
- Has rounded corners (24px) on desktop
- Removes border radius on mobile for native feel

## 🔗 Navigation Flow

```
index.html (Home)
    ↓
product.html (Product Details)
    ↓
chat.html (Chat with Seller)

post-product.html (Post Product)
    ↓
dashboard.html (Farmer Dashboard)

login.html (Login/Profile)
```

## 💡 Interactive Features

- **Chat**: Send messages in real-time
- **Product Posting**: Form validation and submission
- **Dashboard**: View stats, orders, and products
- **Login**: User authentication flow

## 🌐 Browser Support

Works on all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Mobile browsers

## 📝 Notes

This is a UI preview/prototype. Backend functionality would need to be implemented for a production app.

---

Built with ❤️ for Rwanda's agricultural community
