# E-Commerce App

A Flutter shopping app on a REST API, in Clean Architecture with Cubit.

It uses the training API of Route Academy (`ecommerce.routemisr.com`), so there is no server to set up.

## What works

- Sign up and sign in. After signing in, the app keeps the token and opens on the home screen next time. A new account has to sign in once before the cart works.
- Home: a slideshow of announcements, and the categories and brands from the API.
- Products: a grid with pictures and prices. The + button puts a product in the cart.
- Product page: picture slideshow, price, rating, number sold and the description.
- Cart: change the quantity, remove a product, see the total price.
- Log out.

**Not built:** search, opening a category or brand, favourites, the profile page, checkout, and the choice of size and colour. On the product page, the quantity and "Add to cart" buttons are drawn but not connected.

## How it is built

| Part | Used |
|---|---|
| State | Cubit (`flutter_bloc`) |
| Network | Dio |
| Dependency injection | `get_it` and `injectable` |
| Errors | failure classes returned with `Either` (`dartz`) |
| Saved on the device | the sign-in token (`shared_preferences`) |
| Pictures | `cached_network_image`, with `shimmer` while they load |

```
lib/
├── core/        colours, styles, routes and shared widgets
├── data/        API calls, data models, repositories
├── di/          dependency injection
├── domain/      entities, repository contracts, nine use cases
├── features/    splash, sign-in and sign-up, home, products, cart
└── main.dart
```

## Run it

You need Flutter with Dart 3.4 or later.

```bash
git clone https://github.com/NaderEmad9/E_Commerce.git
cd E_Commerce
flutter pub get
flutter run
```

## The design

These pictures are the design the app follows, not photos of the running app.

<p align="center">
  <img src="screenshots/splash.png" alt="Splash" width="220"/>
  <img src="screenshots/login.png" alt="Sign in" width="220"/>
  <img src="screenshots/register.png" alt="Sign up" width="220"/>
</p>
<p align="center">
  <img src="screenshots/home.png" alt="Home" width="220"/>
  <img src="screenshots/products.png" alt="Products" width="220"/>
  <img src="screenshots/products%20details.png" alt="Product page" width="220"/>
</p>
<p align="center">
  <img src="screenshots/cart.png" alt="Cart" width="220"/>
</p>

## Licence

MIT
