# ShopForHome

> Full-stack e-commerce web application for home décor, furniture, and lighting.

**Live Demo:** [https://shopforhome.runasp.net/home](https://shopforhome.runasp.net/home)

---

## Features

### Customer Storefront
* **Authentication:** User registration and login secured with JWT and role-based access control (`User` / `Admin`).
* **Product Discovery:** Browse featured products, filter by category, and search the catalog.
* **Shopping Cart & Wishlist:** Add/remove items, adjust quantities, and save favorites for later.
* **Checkout & Coupons:** Apply promotional discount codes (general or user-assigned) and place orders.
* **Order History:** View past orders and order details.

### Admin Dashboard
* **Product Management:** Create, edit, and delete products with image URL or file upload support.
* **Bulk CSV Upload:** Import multiple products at once via `products.csv`.
* **Coupon Management:** Create percentage-based discount coupons with validity dates and assign them to specific users.
* **Inventory & Sales Reports:** Monitor stock levels and track sales performance.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Angular 21, TypeScript, HTML5, CSS3, Bootstrap |
| **Backend** | ASP.NET Core 8 Web API, C#, Entity Framework Core, Swagger |
| **Database** | Microsoft SQL Server |
| **Authentication** | JWT Bearer Authentication, Role-Based Authorization |
| **Deployment** | Single-site deployment (Angular bundled into ASP.NET Core `wwwroot`) on MonsterASP.net |

---

## Repository Structure

```text
ShopForHome/
├── Backend_ShopForHome/        # ASP.NET Core 8 Web API, EF Core migrations, controllers, and wwwroot
├── Frontend_ShopForHome/       # Angular 21 standalone components, services, and guards
├── Database_ShopForHome/       # Database scripts and schema assets
├── Documentation_ShopForHome/  # Project documentation
└── products.csv                # Sample CSV for bulk product upload
```

---

## Run Locally

### 1. Clone the repository
```bash
git clone [https://github.com/jharishav99/ShopForHome.git](https://github.com/jharishav99/ShopForHome.git)
cd ShopForHome
```

### 2. Configure and run the Backend
1. Open `Backend_ShopForHome/shopforhome/appsettings.json` and set your SQL Server connection string under `ConnectionStrings:DefaultConnection`.
2. Apply EF Core migrations and start the API:
   ```bash
   cd Backend_ShopForHome/shopforhome
   dotnet ef database update
   dotnet run
   ```

### 3. Run the Angular Frontend (for development)
```bash
cd Frontend_ShopForHome
npm install
ng serve
```

---

## Author

* **Rishav Jha** — [rishavjha.com.np](https://rishavjha.com.np) | [@jharishav99](https://github.com/jharishav99)
