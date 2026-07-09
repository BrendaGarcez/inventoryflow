# 📦 InventoryFlow

> **Flutter inventory management app** with PocketBase backend — featuring product control, supplier management, stock movements, sales tracking and native Excel report generation.

Developed by **Brenda Garcez** and **Rayane Custódio** as a practical project for the **Mobile Devices Programming** course at [UTFPR](https://www.utfpr.edu.br/).

---

## ✨ Features

- **Dynamic Dashboard** — Live counters for products, suppliers, customers and total stock value
- **Full CRUD** — Create, list, edit and delete Products, Customers and Suppliers
- **Stock Movements** — Entry/Exit transactions with optional customer or supplier linkage
- **Sales Management** — Register and track sales linked to customers and products
- **Excel Report Generation** — Native `.xlsx` export with multiple sheets tracking movements and sales
- **Native Device Integration**:
  - 📷 Camera and Gallery access to attach photos and receipts
  - 💾 File System access on Android/iOS to save spreadsheets locally
  - 📂 Automatic spreadsheet viewer launch on mobile
- **Light & Dark Mode** — Full theme support via Flutter's native theming system
- **Persistent Login** — Session stored with `shared_preferences`
- **Robust Error Handling** — Async UI error feedback via SnackBar throughout the app

---

## 🏗️ Architecture

```
lib/
 ├── app/            # App initialization and routing (go_router)
 ├── services/       # API config and PocketBase client
 ├── models/         # Data models (Product, Supplier, Customer, Sale)
 ├── repositories/   # CRUD operations against PocketBase REST API
 ├── viewsmodel/     # ViewModels with Provider state management
 ├── views/          # Screens (Dashboard, Products, Suppliers, Sales...)
 ├── widgets/        # Reusable UI components
 └── main.dart
backend/
 ├── pb_migrations/  # PocketBase collection schemas (auto-applied on first run)
 └── README.md
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Flutter & Dart |
| **State Management** | Provider + ViewModel pattern |
| **Navigation** | go_router |
| **Backend** | PocketBase (self-hosted, single binary) |
| **HTTP Client** | `package:http` with manual JSON parsing |
| **Auth** | PocketBase built-in auth |
| **Storage** | shared_preferences (session) |
| **Reports** | excel package (`.xlsx` generation) |
| **Media** | image_picker (camera/gallery) |

---

## ⚡ Quick Start

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) ≥ 3.11
- [PocketBase](https://pocketbase.io/docs/) binary (download separately — see below)

### 1. Backend (PocketBase)

```powershell
# Download pocketbase.exe from https://pocketbase.io/docs/
# Place it inside the backend/ folder, then:

cd backend
.\pocketbase.exe serve
```

On first run, migrations in `backend/pb_migrations/` automatically create all collections:
`products`, `suppliers`, `customers`, `sales`, `stock_movements`.

Admin panel: **http://127.0.0.1:8090/_/**

> For development: in the admin panel, set List/View/Create/Update/Delete rules as empty (blank = public access) for each collection.

### 2. Flutter App

In a **new terminal**, at the project root:

```bash
git clone https://github.com/BrendaGarcez/inventoryflow.git
cd inventoryflow
flutter pub get
flutter run -d windows   # or -d chrome, -d android
```

The app connects to `http://127.0.0.1:8090` by default.
To run on a physical Android device via USB:
```bash
adb reverse tcp:8090 tcp:8090
```

The API base URL is configurable in `lib/services/api_config.dart`.

---

## 📱 Screens

| Screen | Description |
|---|---|
| Login | PocketBase auth with persistent session |
| Dashboard | KPI cards with total products, suppliers, stock value |
| Products | List, add, edit, delete with photo attachment |
| Suppliers | Full supplier management |
| Customers | Customer registration and listing |
| Stock Entry | Movement dialog (entry/exit) with supplier/customer link |
| Sales | Register and view sales history |
| Settings | Theme toggle and session management |

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'feat: add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## 📄 License

See [LICENSE.md](LICENSE.md) for details.

---

*Developed during the Mobile Devices Programming discipline at [UTFPR](https://www.utfpr.edu.br/). Figma prototype: [AppFlutter](https://www.figma.com/design/eofQpAuNBrxFQRv6X09cq7/AppFluter).*
