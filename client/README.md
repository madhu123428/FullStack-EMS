# QuickEMS — Client Frontend (React 19 + Vite)

This is the frontend client for **QuickEMS**, built with **React 19**, **Vite**, and **TailwindCSS**. It communicates directly with the **API Gateway** (`/api/*`).

---

## 🌐 Live Deployments

* **Live Frontend**: `<your-vercel-app-url>`
* **Live Backend API**: `<your-render-service-url>`

---

## 📖 Architecture & Full Documentation

For the complete architectural breakdown showing **how the system worked before vs. after dividing into microservices**, including **Redis caching**, **RabbitMQ queues**, **Dead Letter Queues**, **Load balancing**, and complete diagrams, please refer to:

👉 **[Root README.md](../README.md)**

---

## 🔑 Login Credentials for Testing

* **Admin Portal**: `/login/admin` (e.g., `http://localhost:5173/login/admin`)
  * **Email**: `ADMIN_EMAIL` from `.env` (default: `admin@example.com`)
  * **Password**: `admin123`
* **Employee Portal**: `/login/employee` (e.g., `http://localhost:5173/login/employee`)
  * **Email & Password**: Configured when creating an employee in the Admin portal

---

## 🚀 How to Run the Client Locally

```bash
# From the client directory:
npm install
npm run dev
```

* Local URL: `http://localhost:5173`
* Target API Gateway: `http://localhost:4000/api` (configured via `VITE_BASE_URL` in `.env`)
