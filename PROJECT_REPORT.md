# CampusBite 2.0 – Comprehensive College Mini-Project Report & Feature Guide

---

### 1. Executive Summary & Problem Statement
In universities and college campuses, central canteens face severe rush hours between consecutive lectures and lunch breaks. Students often spend 15 to 25 minutes queuing up to view menus, check dish availability, make payment, and wait for preparation.

**CampusBite 2.0** is an upgraded, full-featured Flutter campus food ordering application. It introduces end-to-end canteen ordering workflows with:
- Food search, category filtering, dietary veg/non-veg tags, and real-time stock availability indicators.
- Smart cart with stepper controls, campus discount coupons (`CAMPUS20`, `BITE50`, `WELCOME10`), subtotal, discount, delivery fee, and final bill calculation.
- Personal food wishlist/favorites system.
- Enhanced checkout with Counter Pickup vs Campus Hostel/Classroom Delivery preferences, student ID, and cooking notes.
- Unique Order ID (`#CB-XXXXX`) and live Canteen Pickup Token (`TK-XX`).
- Real-time order tracking stepper with 4 stages (**Placed** ➔ **Preparing** ➔ **Ready** ➔ **Completed**) and live simulation controls.
- Order history tracking past meals and tokens.
- Light and Dark Theme toggle.
- Student rating and review feedback system.
- Canteen Admin Portal for real-time stock availability toggling and kitchen order management.

---

### 2. Architecture & File Breakdown

The application is built using Flutter, Dart, and Google's recommended **Provider (`ChangeNotifier`)** state management:

```text
lib/
├── main.dart                             # MultiProvider root with Light/Dark Material 3 theme
├── models/
│   ├── food.dart                         # Food model (with isAvailable), CartItem, and Coupon models
│   ├── order.dart                        # OrderModel, OrderItemRecord, status steps ('Placed' -> 'Completed')
│   └── feedback.dart                     # FeedbackItem model for student dish ratings & reviews
├── providers/
│   ├── food_provider.dart                # Manages catalog, category, search, veg/non-veg, and availability
│   ├── cart_provider.dart                # Cart state, steppers, coupons, discounts, delivery fees, final total
│   ├── favorites_provider.dart           # Manages student wishlist/favorites
│   ├── order_provider.dart               # Orders history, active tokens, status advancing, admin stats
│   ├── theme_provider.dart               # ThemeMode switching (Light & Dark)
│   └── feedback_provider.dart            # Ratings and reviews state
├── widgets/
│   └── food_card.dart                    # Reusable food card with heart wishlist, out-of-stock badge & Add button
└── screens/
    ├── home_screen.dart                  # Search, category chips, veg/non-veg filter, in-stock filter, drawer
    ├── food_details_screen.dart          # High-res image, stock banner, reviews preview, wishlist heart
    ├── cart_screen.dart                  # Stepper controls, coupon apply field, pickup/delivery toggle, bill
    ├── checkout_screen.dart              # Form validation (Name, ID, 10-digit Phone, Location, Notes)
    ├── order_success_screen.dart         # Order ID, Token (TK-XX), tracking button, history shortcut
    ├── order_tracking_screen.dart        # 4-stage visual timeline stepper + "Simulate Next Status" viva button
    ├── order_history_screen.dart         # Past orders list with status chips and tracking shortcuts
    ├── favorites_screen.dart             # Wishlist screen with 1-tap add to cart or remove
    ├── feedback_screen.dart              # Canteen reviews screen with star rating submission dialog
    └── admin_dashboard_screen.dart       # Admin portal: stock toggle switches + kitchen order manager
```

---

### 3. How to Test Each of the 10 Features

| # | Feature | Where to Test | How to Verify |
|---|---|---|---|
| **1** | **Search & Filters** | Home Screen | Type dish name (e.g. *dosa*, *biryani*). Tap **Veg 🌱** or **Non-Veg 🍗** chips. Check **In Stock** filter. Notice out-of-stock dishes (e.g. *Peri Peri Fries*) show an "OUT OF STOCK" banner and disabled Add button. |
| **2** | **Smart Cart & Coupons** | Cart Screen | Adjust quantities (+ / -). Toggle between **Pickup (Free)** and **Campus Delivery (+₹15)**. Enter coupon `CAMPUS20` (20% off) or `BITE50` (flat ₹50 off). Watch discount and grand total calculate dynamically. |
| **3** | **Wishlist / Favorites** | Home / Details / Wishlist Screen | Tap the heart icon on any card or details screen. Open **My Wishlist** from the top bar or drawer to view saved items and add them to cart in one tap. |
| **4** | **Enhanced Checkout** | Checkout Screen | Choose Counter Pickup or Campus Delivery. Enter Name, Student ID, 10-digit Phone, Location, and special cooking instructions. Form enforces validation. |
| **5** | **Order ID & Token** | Order Success Screen | Upon placing order, unique `#CB-XXXXX` and token (e.g. `TK-42`) are generated and presented in high-contrast orange token box. |
| **6** | **Live Order Tracking** | Order Tracking Screen | Tap **Track Order Live Status**. View the 4-stage timeline: *Placed* ➔ *Kitchen Preparing* ➔ *Ready for Collection* ➔ *Completed*. Tap **Simulate Next Status** to watch live stage transitions. |
| **7** | **Order History** | Order History Screen | Open **Order History** from drawer or top bar. View past orders, tokens, dates, and amounts. Tap any order to open its live tracking stepper. |
| **8** | **Light/Dark Theme** | App Bar / Drawer | Tap the Moon/Sun icon in the top AppBar or toggle Dark Mode in the Drawer. Watch the interface switch between Orange/Cream and Dark Charcoal themes. |
| **9** | **Reviews & Ratings** | Canteen Reviews Screen | Open **Canteen Reviews**. View star ratings and comments. Tap **Add Review**, pick a dish, select 1–5 stars, write a comment, and submit. |
| **10** | **Admin Portal** | Admin Portal Screen | Open **Admin Canteen Portal** from drawer or top bar. View live metrics (Total Orders, In Kitchen, Revenue). Toggle the **In Stock / Sold Out** switch for any dish—it immediately updates the home menu! |

---

### 4. College Mini-Project Viva Voce Questions & Answers

**Q1: How does the app maintain state across all 10 modules without conflicts?**
> *Answer:* By using Flutter's `MultiProvider` pattern, each domain has its own specialized `ChangeNotifier` (e.g., `CartProvider`, `FoodProvider`, `OrderProvider`, `FavoritesProvider`, `ThemeProvider`, `FeedbackProvider`). This ensures single-responsibility design where widgets only rebuild when their specific watched state changes.

**Q2: How does the Admin Portal stock toggle affect the customer's menu instantly?**
> *Answer:* `FoodProvider` holds the master list of `Food` items. When the admin flips a switch, `foodProvider.toggleFoodAvailability(foodId)` creates a new `Food` instance via `copyWith(isAvailable: ...)`. Calling `notifyListeners()` triggers reactive rebuilds on the `HomeScreen` and `FoodCard` widgets, which immediately gray out the item and disable the Add to Cart button.

**Q3: How does the status timeline simulation work?**
> *Answer:* `OrderModel` tracks its current lifecycle index (`0: Placed`, `1: Preparing`, `2: Ready`, `3: Completed`). In `OrderProvider`, `advanceOrderStatus(orderId)` advances the status sequentially and notifies listeners, immediately moving the timeline step and updating the badge.
