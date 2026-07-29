# Tour Enquiry Dashboard — Low-Fidelity Wireframe Suite

This project contains a comprehensive, responsive, low-fidelity desktop wireframe dashboard designed for travel agency teams to manage customer enquiries, bookings, and payments.

---

## 📂 File Directory

* **[index.html](file:///C:/Users/bindu/.gemini/antigravity/scratch/tour-enquiry-wireframe/index.html)**: Holds the structural layout for all 12 views, form dialog modals, and the core JavaScript controller matching state databases.
* **[styles.css](file:///C:/Users/bindu/.gemini/antigravity/scratch/tour-enquiry-wireframe/styles.css)**: Implements the global 8px grid layout. Styles the fluid full-screen workspace, sticky top header, sticky left sidebar, and media query stacking breakpoints.

---

## 🚀 How to Run & Preview

### Method 1: Local HTTP Web Server (Recommended)
To bypass browser local file restrictions and ensure all notifications/logs sync properly, run a Python HTTP server inside this directory:
1. Open terminal or command prompt in this directory.
2. Launch the server:
   ```bash
   python -m http.server 8000
   ```
3. Open your browser and navigate to:
   **[http://localhost:8000/](http://localhost:8000/)**

### Method 2: Direct Browser Launch
Alternatively, you can open the file directly in any modern browser:
* Double-click on `index.html` or drag-and-drop it into Chrome/Edge/Firefox.

---

## 🖥️ Screen Layout Breakdowns

The application operates as a Single Page Application (SPA). Clicking the sidebar items swaps active workspace views instantly:

1. **Dashboard**: High-density panel featuring 4 statistic counters, paginated enquiries log table, Quick Action buttons launcher, and follow-up alerts widgets.
2. **Enquiries**: Detailed logs ledger showcasing enquiry source channels (e.g. Website, Direct call) and data export utilities (CSV, PDF).
3. **Customers**: Searchable contact listing linked to a detailed Customer Profile card inspector.
4. **Tour Packages**: A grid catalog of active holiday packages, complete with a package creation widget.
5. **Bookings**: Tracks booking codes, agreed values, and trip statuses. Includes a voucher generator widget.
6. **Payments**: Invoice registry monitoring payment methods (UPI, Card) and transaction statuses (Paid, Partial, Failed).
7. **Reports**: Business performance visual charts (Grayscale enquiry trends bar charts, popular destinations pie slices).
8. **Calendar**: Standard monthly schedule representing July 2026 tour departures and call-back reminders.
9. **Agents**: Team catalog displaying active workload metrics, roles, and an advisor profile invitation form.
10. **Settings**: Tabbed layout forms configuring profile data, company registers, API integrations, and access.
11. **Help**: Searchable FAQ cards directory and a technical support ticket submitter.
12. **Notifications**: Alert feed showing system updates and enquiry alerts linked to the header notification badge.

---

## 🔗 Shared State database Mechanics

To simulate a real application, all 12 views share a unified front-end state database:
* Adding an enquiry in the **Dashboard** makes it immediately available in the booking dropdown.
* Creating a booking in the **Bookings** tab updates the booking counter, updates the enquiries log status, and auto-registers a payment transaction record.
* Marking a transaction as *Paid* in the **Payments** tab dynamically increases the *Total Collected* stat card, decreases the *Outstanding due*, and marks the billing record as cleared.
