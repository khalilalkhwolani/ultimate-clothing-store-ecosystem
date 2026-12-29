# Clothing store · Laravel API, React dashboard and Flutter app

A shopping app and an administration dashboard share one Laravel API. Customers browse products and build a cart in Flutter. Store staff work with products and orders in the React dashboard.

![React sales dashboard alongside the Flutter catalog and cart](docs/previews/storefront.webp)

[Open the dashboard](docs/img/web_dashboard.png) · [Browse the catalog](docs/img/mobile_home.png) · [Review the cart](docs/img/mobile_cart.png)

## Follow a product across the stack

| Layer | Entry point | What to inspect |
| --- | --- | --- |
| Laravel 11 API | [API routes](backend/routes/api.php) | Public product and category reads, protected management operations and order routes |
| React and Vite | [Dashboard services](frontend-web/src/services) | How the dashboard requests data and submits changes |
| Flutter | [Mobile entry point](frontend-mobile/lib/main.dart) and [screens](frontend-mobile/lib/screens) | The catalog, product details and cart experience |

## Run locally

Use PHP 8.2+, Composer, Node.js, npm and Flutter. Start each component in its own terminal from the repository root. Use a new local database with test data.

### API

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Configure the database in the local `.env`, then run `php artisan migrate` and `php artisan serve`. Use a disposable environment if you choose to load seed data.

### Dashboard

```bash
cd frontend-web
npm install
npm run dev
```

### Mobile app

```bash
cd frontend-mobile
flutter pub get
flutter run
```

Point both clients at the same development API. On a physical phone, the loopback address refers to the phone itself. Use a reachable development host. Test with a sample item and compare its title and price across the dashboard and mobile catalog.

## 📸 Gallery

### 📱 Mobile Application

| Home Screen | Product listing | Shopping Cart | Products Grid |
|-------------|-----------------|---------------|---------------|
| ![Home Screen](docs/img/mobile_home.png) | ![Product listing](docs/img/mobile_product.png) | ![Shopping Cart](docs/img/mobile_cart.png) | ![Products Grid](docs/img/products.jpg) |

| Login Screen | Signup Screen | Chat Feature | Multi-language |
|--------------|---------------|--------------|----------------|
| ![Login Screen](docs/img/login.jpg) | ![Signup Screen](docs/img/singup.jpg) | ![Chat Feature](docs/img/chat.jpg) | ![Multi-language](docs/img/lang-ar-en.jpg) |

### 💻 Web Dashboard

![Main Dashboard](docs/img/web_dashboard.png)
*Dashboard overview*

![Order Management](docs/img/order-web.png)
*Order Management System*

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
