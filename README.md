# Food Delivery App

A food delivery mobile app prototype built with Flutter. It covers the main customer journey: browse restaurants, search and filter by category, save favorites, build a cart, check out and review past orders.

This is a front-end prototype. Restaurant and menu data are defined in the app and images are loaded from the web, so there is no backend or real payment.

## Features

- Home screen with restaurant cards, ratings, delivery time, delivery fee and discount badges
- Search by food or restaurant name, and category filtering
- Restaurant detail screen with a menu
- Favorites
- Cart with a running item count and total
- Checkout screen and order history
- Profile tab
- Custom gradient theme and reusable UI components (gradient button, image loader)

## Tech stack

- Flutter and Dart (Material design)
- State management with `setState`
- No external packages beyond Flutter's own

## Project structure

```
lib/
  main.dart   models (Restaurant, MenuItem, CartItem, OrderModel), screens and widgets
```

## Getting started

Requires the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3.9 or newer).

```bash
git clone https://github.com/qiratnasir/food_delivery_app.git
cd food_delivery_app
flutter pub get
flutter run
```

## Possible next steps

- Split `main.dart` into separate model, screen and widget files
- Move restaurant data to a backend or a local database
- Add state management such as Provider or Riverpod
- Add authentication and persistent orders
- Add widget tests

## Author

Built by **Qirat Nasir**. Connect on [LinkedIn](https://www.linkedin.com/in/qirat-nasir).
