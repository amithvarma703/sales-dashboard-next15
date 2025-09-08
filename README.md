# 📊 Sales Dashboard (Next.js 15 + TypeScript + Tailwind + Recharts)

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38BDF8?logo=tailwind-css)](https://tailwindcss.com/)
[![Recharts](https://img.shields.io/badge/Recharts-2.12-ff6384)](https://recharts.org/)

A simple dashboard built with **Next.js 15, TypeScript, Tailwind CSS, and Recharts**.  
It follows an **atomic design structure** and displays mock **sales data for 2022–2024** with multiple chart types.

---

## ✨ Features
- ⚡ Built with **Next.js 15 (App Router)** + **TypeScript**  
- 🎨 Styled using **Tailwind CSS**  
- 📈 Interactive charts with **Recharts**  
- 🧱 **Atomic design structure** (atoms → molecules → organisms → pages)  
- 🔄 Switch between **Bar, Line, and Pie charts**  
- 🎛️ **Custom sales threshold filter**  
- 🌐 Optional demo **API integration** (`/api/sales`)  

<img width="1919" height="882" alt="image" src="https://github.com/user-attachments/assets/50f2d562-7d13-4f0c-bd0d-5e6dc9607146" />


---

## 📂 Project Structure
app/
api/sales/route.ts # demo API returning mock sales
dashboard/page.tsx # dashboard page
layout.tsx # root layout
page.tsx # home page

components/
atoms/ # Input, Button
molecules/ # ChartToolbar
organisms/ # SalesChartPanel
data/salesData.ts # mock sales data

styles/
globals.css # Tailwind base styles


---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/sales-dashboard-next15.git
cd sales-dashboard-next15
```
**Install dependencies
npm install
***Run development server
npm run dev
Visit http://localhost:3000 and open /dashboard to see the charts.
***Build for production
npm run build
npm start
***📊 Dashboard Preview

Sales data for 2022, 2023, 2024

Switch between Bar, Line, and Pie charts

Filter with a sales threshold input.

Optionally fetch data from /api/sales.
***🔮 Future Improvements

Fetch live data from a real API or a Kaggle dataset.t

Add authentication and role-based dashboard.ds

More chart types (stacked bars, area charts, etc.)
📝 License

This project is licensed under the MIT License
***💡 Built with ❤️ using Next.js, TypeScript, Tailwind, and Recharts.

---

Would you like me to also **add a section with GitHub Pages / Vercel deployment instructions** so people can try your dashboard live from the README?

Dark mode support
