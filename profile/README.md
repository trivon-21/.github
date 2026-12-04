# trivon-21 - AirLux

**AirLux** is a centralized, web-based **AC Sales & Service Management System** developed by **Team Trivon** (Faculty of Information Technology, University of Moratuwa). It unifies a customer-facing e-commerce storefront with an internal enterprise operations (ERP) and field-service platform for air conditioning sales, installation, warranty enforcement, Annual Maintenance Contracts (AMC), inventory control, and financial operations.

---

## Repositories

| Repository | Description | Primary Tech |
| --- | --- | --- |
| [	rivon-21/frontend](https://github.com/trivon-21/frontend) | Customer storefront & role-based internal operations SPA | Angular 22, TypeScript, Tailwind CSS v4, Spartan UI, Firebase |
| [	rivon-21/backend](https://github.com/trivon-21/backend) | Modular REST API, workflow engines, & scheduled workers | Node.js, Express 5, MongoDB (Mongoose 9), Firebase Admin |

---

## Key Capabilities

- **Customer Portal & E-Commerce:** Multi-attribute AC catalog (category, brand, BTU capacity, price), shopping cart supporting mixed **Buy Only** (ALX-BO-XXXX) and **Buy & Install** (ALX-BI-XXXX) orders, bank-slip upload checkout, site inspection booking, service/repair requests, and order/service history tracking.
- **Role-Based Operations ERP:** Dedicated portals and RBAC for CUSTOMER, SUPER_ADMIN, MANAGER, INVENTORY, FINANCE, MAIN_TECH, SERVICE_TEAM, INSPECTION_TEAM, CSA, and SALES.
- **Field & Service Lifecycle:** Pre-installation site inspections, technician job assignment, material requests, preventive maintenance (AMC) scheduling, warranty tracking, and field reports.
- **Inventory & Procurement:** Warehouse stock, serialized asset tracking, stock reservations, tool lending, dispatch/logistics, GRN procurement, leftover returns, RMA, and quarantine.
- **Finance & Automation:** Payment slip verification (with OCR via 	esseract.js), PDF invoice generation (pdfkit), automated payment expiry/reminder jobs (
ode-cron / 
ode-schedule), and financial audit reporting.

---

## Architecture & Tech Stack

- **Frontend:** Angular 22 (standalone components, Signals, RxJS), Tailwind CSS v4, Spartan UI, Playwright & Karma/Jasmine tests.
- **Backend:** Node.js (>=24.15), Express 5, Mongoose 9 (MongoDB Atlas), JWT + RBAC, Google OAuth, Firebase Phone/SMS OTP, Nodemailer, PDFKit, Tesseract.js.

---

## Team Trivon

- **Jayawardana B.A.D.K.P.** (235057B)
- **Pahasarani D.E.K.** (235081R)
- **Lamya M.N.** (235070H)
- **Karunarathna H.M.D.B.** (235062K)
- **Arachchi A.H.S.D.** (235011F)
