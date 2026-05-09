# 👗 Open Fashion

A clean and minimal Flutter e-commerce app for a fashion brand — built with a modern monochrome aesthetic and a smooth shopping experience from browsing to checkout.

> **Topics:** `flutter` `dart` `ecommerce` `fashion` `mobile-app` `ui` `material-design`

---

## 📱 Screens

| Screen | Description |
|--------|-------------|
| **Splash** | Branded black splash screen with logo, auto-navigates after 2 seconds |
| **Home** | Product grid, cover images, "You may also like" section, and footer |
| **Checkout** | Cart item view with quantity control and estimated total |
| **Place Order** | Full order summary with address, payment method, and shipping |
| **Add Address** | Form to add or edit a shipping address |
| **Add Card** | Credit card form with live card preview |

---

## 🗂️ Project Structure

```
lib/
├── components/
│   ├── address_info.dart       # Displays saved shipping address
│   ├── cart_widget.dart        # Cart item with quantity controls
│   ├── custom_appbar.dart      # App bar (light/dark variants)
│   ├── custom_button.dart      # Full-width action button
│   ├── custom_text.dart        # Styled text with TenorSans font
│   ├── custom_text_field.dart  # Underline text input field
│   ├── dailog.dart             # Payment success dialog
│   ├── header.dart             # Section header with decorative line
│   └── shipping_method.dart    # Shipping method selector
│
├── core/
│   └── colors.dart             # App color constants (primary: #111111)
│
├── models/
│   ├── cover_model.dart        # Cover image data model
│   └── product_model.dart      # Product data model with static list
│
├── screens/
│   ├── splash.dart             # Splash screen
│   ├── home.dart               # Home / product listing screen
│   ├── checkout.dart           # Checkout screen
│   ├── place_order.dart        # Place order screen
│   ├── add_address.dart        # Add/edit shipping address screen
│   └── add_card.dart           # Add payment card screen
│
└── main.dart                   # App entry point
```

---

## ✨ Features

- **Product browsing** — Grid layout with product images, names, and prices
- **Cart management** — Increment/decrement quantity with live total update
- **Shipping address** — Add and edit delivery address with form validation
- **Payment method** — Add a credit/debit card with live card preview (via `flutter_credit_card`)
- **Order placement** — Full checkout flow ending with a success dialog
- **Promo code UI** — Placeholder for applying promo codes
- **Responsive layout** — Uses `MediaQuery` for adaptive sizing

---

## 📦 Dependencies

```yaml
dependencies:
  flutter_svg: # SVG asset rendering
  gap: # Spacing utility
  flutter_credit_card: # Credit card form and preview widget
  ionicons: # Icon pack (used in home footer)
```

---

## 🎨 Design

- **Font:** TenorSans (custom)
- **Primary color:** `#111111` (near-black)
- **Accent:** Light red (`Colors.red.shade200`) for prices
- **Style:** Minimal, uppercase typography, monochrome palette

---

## 🚀 Getting Started

```bash
# Install dependencies
flutter pub get

# Run the app
flutter run
```

> Make sure all assets (images, SVGs, fonts) are declared in `pubspec.yaml` under the `assets` and `fonts` sections.

---

## 📁 Assets Structure

```
assets/
├── cover/        # Cover/banner images (cover1.png, cover2.png, cover3.png)
├── logo/         # App logo (logo-bg.svg)
├── pop/          # Dialog assets (done.svg, emogi1-3.svg)
├── product/      # Product images (product1-6.png)
├── svgs/         # Icons and decorative SVGs
└── texts/        # Decorative text SVGs (10.svg, October.svg, Collection.svg)
```
