# ☕ Kadak & Co. — Café POS

### Chai, conversation, counter.

**A fast, full-stack point-of-sale for cafés with multi-device local Wi-Fi sync.** Take dine-in, takeaway, and delivery orders, manage tables, bill with GST, accept cash, card, and UPI with scannable QR codes, sync live to Customer and Kitchen displays over local Wi-Fi, and track shifts, customers, and inventory from one cohesive system.

🔗 **Frontend demo:** [in-cafe-pos.netlify.app](https://in-cafe-pos.netlify.app/)

[Frontend demo](https://in-cafe-pos.netlify.app/) · [Report a bug](../../issues) · [Request a feature](../../issues)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-build-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Wi-Fi Sync](https://img.shields.io/badge/Multi--Device-Local%20Wi--Fi%20Sync-2EA44F)

---

## Table of contents

- [Highlights](#-highlights)
- [Features](#-features)
- [Design & theme](#-design--theme)
- [Staff roles & security](#-staff-roles--security)
- [Screens & routes](#-screens--routes)
- [Tech stack](#-tech-stack)
- [Architecture](#-architecture)
- [Data model](#-data-model)
- [Getting started](#-getting-started)
- [Multi-device local Wi-Fi setup](#-multi-device-local-wi-fi-setup)
- [Database reset & backups](#-database-reset--backups)
- [Limitations](#-limitations)
- [Roadmap ideas](#-roadmap-ideas)
- [Contributing](#-contributing)
- [Author](#-author)
- [License](#-license)

---

## ✨ Highlights

- ⚡ **Built for the counter:** quick picks, instant search, barcode/SKU lookup, and **desktop number-key menu shortcuts** keep billing fast during rush hour
- 📡 **Multi-device Wi-Fi sync:** run the **POS Counter**, **Customer Display (`/#/display`)**, and **Kitchen Display (`/#/kitchen`)** simultaneously on tablets, phones, or monitors over local Wi-Fi
- 🔔 **Live Kitchen Display (KDS) with audio alerts:** incoming tickets sync in real time with sound alerts and prominent top-header notifications
- ⏸️ **Hold & resume orders:** park an active order and start a separate customer's order without losing the ticket
- 🧾 **GST-ready billing & sharing:** CGST/SGST breakdown, GSTIN, sequential invoice numbers, plus **Download, POS Print, and Share Invoice** actions
- 💳 **Cash, card, UPI, or split:** live UPI QR codes rendered on both the counter and customer display for direct phone payments
- 🗄️ **Full-stack Node.js + MySQL backend:** centralized relational persistence (`kadak_pos`) with JWT-authenticated staff sessions
- 🎨 **Coffee-inspired design:** warm cream and espresso palette, expressive typography, light and dark modes, and responsive layouts with a sticky mobile cart

---

## 🚀 Features

### Ordering

- Menu organized by **categories**, with **Quick Picks**, searchable **All Items**, and **desktop-only number-key shortcuts** for rapid item entry
- Items carry **SKU, barcode, price, diet tag (Veg / Non-veg / Egg)**, and a **bestseller** flag
- **Modifiers & notes** per line item, plus inline editing of item notes or rate on the ticket
- **86 — mark items out of stock** instantly across terminals
- Three order types: **Dine In, Takeaway, Delivery**
- **Hold & resume** active orders while ringing up separate customers, **repeat** a previous order, or **void** an order (with confirmation)
- **Delivery details:** customer, address, and delivery notes
- **Guest count** stepper for dine-in orders
- **Top-header notification alerts** for clear, unobstructed counter feedback
- **Sticky cart on mobile** with quantities, modifiers, subtotal, taxes, discounts, and grand total

### Kitchen Display System (KDS)

- Dedicated `/#/kitchen` screen synced in real time over local Wi-Fi
- **Audio alerts** announce incoming orders so kitchen staff never miss a ticket
- Displays order type, table number, item modifiers, and live preparation status

### Customer-facing display

- Dedicated second-screen view at `/#/display` synced live with the counter over local Wi-Fi
- Mirrors itemized order totals as items are punched in
- Displays scannable **UPI payment QR codes** for direct phone payments and transitions to a thank-you confirmation screen after settlement

### Tables & floor

- **Visual floor grid** showing live statuses: **Available, Occupied, Reserved, Cleaning, and Bill Requested**
- Table **capacity**, table blocking, **change table**, and **release table** controls
- Captain assignment display ("No Captain Assigned" when empty)

### Billing & invoices

- Subtotal, order-level **discount** (with manager approval), **CGST 2.5% + SGST 2.5%**, and grand total
- Configurable **GSTIN, invoice prefix, receipt footer, hours, and contact details**
- Branded invoice view (`/invoice/:id`) with dedicated **Download**, **POS Print**, and **Share Invoice** buttons

### Payments

- **Cash** with change calculation, **Card**, **UPI**, or **Split** across tenders (e.g., cash + UPI)
- **UPI QR codes** generated from a standard `upi://` payment link using your configured UPI ID and merchant name, with one-tap QR refresh
- Dedicated **UPI payment tracker** (`waiting`, `paid`, `failed`, `expired`) and **demo simulation mode** for testing
- **Refunds** with reason tracking linked to the original order and invoice

### Shifts & cash control

- **Start shift** with opening cash
- **Close shift** with drawer count showing **expected cash, actual cash, and variance**

### Customers & loyalty

- Customer profiles with phone, name, **visits, total spend, and loyalty points**
- Automatic loyalty point accrual on paid orders
- Track **dues, credit limits, and favorite items**

### Inventory & reports

- Track **ingredients** with unit, stock level, unit cost, and **reorder alerts** with quick disabling of affected menu items
- At-a-glance **revenue, AOV (average order value), top items, visits, shift summaries, and refund history**

### Settings

Business · Menu · Staff · Payments · Billing · Branding · Appearance · Inventory · Reports · Customers · Data · Security

---

## 🎨 Design & theme

Kadak & Co. is designed to feel like a specialty café brand rather than a generic utility terminal.

### Coffee-inspired palette

| Token | Used for |
|---|---|
| `cream` | Backgrounds and surfaces |
| `espresso` | Primary text and brand accents |
| `cardamom` | Success states (green) |
| `chili` | Errors and danger actions (red) |
| `marigold` | Warnings and highlights (yellow) |

### Typography

| Font | Used for |
|---|---|
| **Fraunces** | Display headings |
| **Manrope** | Clean UI copy |
| **IBM Plex Mono** | Prices, numbers, and receipts |

### Themes & responsiveness

- **Light and dark modes** following system preference or toggled in **Settings → Appearance**
- Responsive across desktop counters, tablets, dedicated kitchen/customer screens, and phones

---

## 🔐 Staff roles & security

Staff sign in on a **PIN lock screen** ("Who's on counter?") backed by **JWT authentication** from the Node.js/Express server.

| Role | Typical use |
|---|---|
| `admin` | Full access, including settings, staff, database controls, and reset tools |
| `manager` | Approvals (discounts, voids, refunds), reports, shift oversight |
| `cashier` | Taking orders, holding tickets, and processing payments |
| `captain` | Floor and table service |
| `viewer` | Read-only access |

- **Lock POS** while stepping away or **Switch user** without losing counter state
- Sensitive actions (discounts, voids, refunds, database resets) enforce role and manager approval checks

---

## 🧭 Screens & routes

| Route | Screen |
|---|---|
| `/` | POS counter: menu, keyboard shortcuts, active/held tickets, and tables |
| `/#/display` | Customer-facing display with live cart mirror and UPI QR payment screen |
| `/#/kitchen` | Kitchen Display System (KDS) with real-time tickets and audio alerts |
| `/orders` | Order list (open, held, paid, all) |
| `/pay` | Payment & split-tender checkout screen |
| `/invoice/:id` | Branded invoice with Download, POS Print, and Share controls |
| `/profile` | Current staff profile, shift status, and lock/switch user |
| `/settings` | Settings home & section views (`/settings/:section`) |

---

## 🏗️ Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite, React Router |
| **Backend API** | Node.js, Express.js |
| **Database** | MySQL (`kadak_pos`) |
| **Authentication** | JSON Web Tokens (JWT) + PIN-based staff roles |
| **Styling & Typography** | Custom CSS theme tokens, Fraunces, Manrope, IBM Plex Mono, Lucide icons |
| **Multi-Device Sync** | Local Wi-Fi HTTP/API sync across Counter, Customer Display, and Kitchen Display |

---

## 🏛️ Architecture

The counter machine runs the Node.js/Express server connected to MySQL (`kadak_pos`), serving and synchronizing the POS, Customer Display, and Kitchen Display over your café's local Wi-Fi network.

```mermaid
flowchart LR
    POS["Counter POS<br/>localhost:4000"] <-->|"REST API + JWT"| API["Node.js + Express<br/>Backend Server"]
    CD["Customer Display<br/>/#/display (Tablet/Phone)"] <-->|"Local Wi-Fi Sync"| API
    KD["Kitchen Display<br/>/#/kitchen (Audio Alerts)"] <-->|"Local Wi-Fi Sync"| API
    API <--> DB[("MySQL<br/>kadak_pos")]
    POS -->|"upi:// link"| QR["Direct Phone UPI QR"]
    POS -->|"Print / Download / Share"| INV["GST Invoice"]
```

---

## 🗄️ Data model

The relational MySQL database (`kadak_pos`) organizes operational data with foreign-key integrity (including payment-to-invoice constraints):

| Table | Holds |
|---|---|
| `business` | Name, tagline, contact, GSTIN, invoice prefix and sequence, UPI settings, branding |
| `staff` | Staff accounts, PINs, roles, and active status |
| `categories` | Menu categories and sort order |
| `items` | Menu items with SKU, barcode, price, diet tag, quick-pick, and stock availability |
| `ingredients` | Inventory stock levels, unit costs, and reorder points |
| `floor` | Tables with number, status, capacity, and captain assignment |
| `orders` | Dine-in, takeaway, delivery, held, and completed orders with totals |
| `invoices` | Sequential GST invoice records linked to orders |
| `payments` | Cash, card, UPI, and split payments linked to invoices |
| `customers` | Customer records, visits, loyalty points, dues, and favorites |
| `shifts` | Shift opening cash, closing count, and cash variance |
| `refunds` | Refunds linked to original orders and invoices |
| `meta` | System configuration key/value records |

---

## 🚀 Getting started

Follow these steps in order to install the required tools and run **Kadak & Co.** on your own computer.

### Step 1: Install Node.js (includes npm)

Node.js runs the backend server and builds the React frontend.

1. Go to [nodejs.org](https://nodejs.org/) and download the **LTS (Long-Term Support)** installer for your operating system (Node.js **18+** recommended).
2. Run the installer with the default options. On Windows, make sure **Add to PATH** stays checked.
3. **Close and reopen** your terminal (PowerShell, Command Prompt, or macOS/Linux Terminal) so the new commands load.
4. Verify the installation by running:

```bash
node -v
npm -v
```

Both commands should print version numbers (for example, `v20.x.x` and `10.x.x`).

### Step 2: Install and start MySQL

Kadak & Co. stores orders, invoices, staff, and menu items in a local MySQL database named `kadak_pos`.

1. Download and install [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) (or use a bundle such as XAMPP / MySQL Installer for Windows).
2. During setup, create and remember your **`root` password** (you will need it in Step 4).
3. Ensure the **MySQL service** is running in the background.
4. Verify MySQL in your terminal:

```bash
mysql --version
```

### Step 3: Clone the repository and install dependencies

Download the project and install packages for **both** the frontend and the backend server:

```bash
git clone <your-repository-url>
cd <your-project-folder>

# 1. Install frontend dependencies (in the project root)
npm install

# 2. Install backend dependencies (inside the server folder)
cd server
npm install
cd ..
```

> **Check your folder path:** Always make sure you are inside the folder containing `package.json` before running `npm install`.

### Step 4: Create the database and configure `.env`

1. Log in to MySQL and create the `kadak_pos` database:

```bash
mysql -u root -p
```

Enter your MySQL password, then run:

```sql
CREATE DATABASE kadak_pos;
EXIT;
```

2. *(If your repository includes a `.sql` schema/seed file such as `schema.sql`)* Import it into `kadak_pos`:

```bash
# macOS / Linux / Windows Command Prompt (CMD)
mysql -u root -p kadak_pos < server/schema.sql
```

```powershell
# Windows PowerShell (PowerShell does not support the '<' operator)
Get-Content server/schema.sql | mysql -u root -p kadak_pos
```

3. Inside the `server/` folder, create a file named `.env` and fill in your local MySQL credentials:

```env
PORT=4000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=kadak_pos
JWT_SECRET=replace_with_a_long_random_secret_key
```

> Never commit `server/.env` to GitHub—keep it listed in `.gitignore`.

### Step 5: Run the app locally

You can run the app in **Production mode** (single URL on port `4000`, recommended for multi-device Wi-Fi displays) or **Development mode** (live reload while coding).

#### Option A: Single-server run (recommended for counter & Wi-Fi displays)

```bash
# 1. Build the frontend bundle from the project root
npm run build

# 2. Start the Node.js + Express backend server
cd server
node server.js
```

Open **`http://localhost:4000`** in your browser.

#### Option B: Development mode (live reload)

Open **two separate terminals**:

```bash
# Terminal 1 — Start the Node.js backend API (port 4000)
cd server
node server.js
```

```bash
# Terminal 2 — Start the Vite frontend dev server (project root)
npm run dev
```

Open the local Vite URL printed in Terminal 2 (usually **`http://localhost:5173`**).

### Step 6: First-time setup inside the app

1. Sign in on the PIN lock screen using a default staff PIN.
2. Go to **Settings → Business** to enter your café's name, address, GSTIN, and invoice prefix.
3. Go to **Settings → Payments** to add your **UPI ID** and merchant name for live UPI QR codes.
4. Go to **Settings → Menu** and **Staff** to customize items and update default PINs.
5. Start a shift with your opening cash and ring up your first order.

### 🛠️ Troubleshooting common setup issues

| Issue | Fix |
|---|---|
| `'node' is not recognized` | Close and reopen your terminal after installing Node.js, or reinstall with **Add to PATH** checked. |
| `Unknown database 'kadak_pos'` | Run `CREATE DATABASE kadak_pos;` inside MySQL before starting `server.js`. |
| `The '<' operator is reserved` (PowerShell) | Use `Get-Content file.sql \| mysql -u root -p kadak_pos` instead of `<`. |
| `Cannot find module` / missing `package.json` | Confirm you ran `npm install` in **both** the project root and inside `server/`. |
| `EADDRINUSE: address already in use :::4000` | Another app is using port `4000`—stop it or change `PORT` in `server/.env`. |
| `Access denied for user 'root'@'localhost'` | Double-check `DB_USER` and `DB_PASSWORD` in `server/.env` against your MySQL setup. |

---

## 📡 Multi-device local Wi-Fi setup

To run Customer and Kitchen displays on separate phones or tablets without deploying to the cloud:

1. **Connect to the same network:** Put the counter PC and all display phones or tablets on the **same Wi-Fi network** (or mobile hotspot).
2. **Find your counter PC's current local IPv4 address** *(every device and network assigns its own unique IP, so you must look up your own)*:
   - **Windows:** Open PowerShell or Command Prompt, run `ipconfig`, and note the **IPv4 Address** listed under **Wireless LAN adapter Wi-Fi** (for example, `192.168.x.x`).
   - **macOS / Linux:** Open Terminal, run `ifconfig` or `ip a`, and note the `inet` address under your active Wi-Fi interface.
3. **Allow port `4000` through your firewall:** Permit inbound TCP traffic on port **`4000`** in your OS firewall so other devices on the Wi-Fi can reach the Node.js server.
4. **Replace `<YOUR-PC-IP>` with the IPv4 address from Step 2** and open the matching URL on each screen:
   - **Counter POS (on the host PC):** `http://localhost:4000/`
   - **Counter POS (from another device):** `http://<YOUR-PC-IP>:4000/`
   - **Customer Display (UPI QR & Live Cart):** `http://<YOUR-PC-IP>:4000/#/display`
   - **Kitchen Display (Live Tickets & Audio Alerts):** `http://<YOUR-PC-IP>:4000/#/kitchen`

> **Note:** Your counter PC's local IP address is assigned dynamically by the router or hotspot and **will change** if you switch Wi-Fi networks, use a different PC, or restart the router. Whenever displays fail to load, re-run `ipconfig` (or `ifconfig`) on the host PC and update `<YOUR-PC-IP>` in the URL—or set a **Static IP / DHCP Reservation** for the counter PC in your router settings to keep the address permanent.

---

## 💾 Database reset & backups

- **Hard Reset:** Admin tools support clearing transactional data cleanly when resetting between demos or testing cycles.
- **SQL Backups:** Back up your MySQL database regularly at end-of-day:

```bash
mysqldump -u root -p kadak_pos > kadak_pos_backup.sql
```

---

## ⚠️ Limitations

Be aware of these before deploying in a live café:

- **UPI payments are not bank-verified:** the app generates scannable `upi://` QR codes, but has **no payment-gateway webhook integration**. Always confirm payment receipt in your merchant UPI app before marking an order paid.
- **Card payments are manual:** the POS records the tender; card swiping/tapping happens on your separate EDC terminal.
- **Local network scope:** multi-device sync runs over your café's local Wi-Fi unless hosted on a cloud server.
- **Tax rates:** defaults to CGST 2.5% + SGST 2.5% (5% GST). Verify applicable slabs with your accountant.

---

## 🔮 Roadmap ideas

- [ ] Cloud-hosted multi-branch sync and central reporting
- [ ] Direct ESC/POS thermal receipt & KOT printer integration
- [ ] Live UPI payment verification via Razorpay / PhonePe webhooks
- [ ] Configurable item-level GST tax slabs
- [ ] CSV / Excel export for accounting and shift reports
- [ ] Installable PWA support with offline queue fallback

---

## 🤝 Contributing

1. Fork the repo and create a branch: `git checkout -b feature/your-feature`
2. Ensure changes maintain MySQL foreign-key integrity and multi-device display sync
3. Open a pull request describing what changed and why

---

## 👤 Author

**Karthik Prabhu**  
B.E. Computer Science & Engineering student at the Mangalore Institute of Technology & Engineering (MITE), Moodabidri. Passionate about UI/UX design, web development, and emerging AI & web technologies.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Karthik%20Prabhu-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthik-prabhu-aba603330) [![GitHub](https://img.shields.io/badge/GitHub-Karthikprabhu07-181717?logo=github&logoColor=white)](https://github.com/Karthikprabhu07) [![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/__karthik_prabhu_/) [![Email](https://img.shields.io/badge/Email-Contact-D14836?logo=gmail&logoColor=white)](mailto:karthikprabhu2534@gmail.com)

---

## 📄 License

Add your license here (for example, MIT) and include a `LICENSE` file in the repository.

---

<p align="center"><b>Kadak & Co.</b> · Café POS<br/>Chai, conversation, counter.</p>
