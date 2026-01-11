# 🌐 Link-in-Bio Mini SaaS Starter

A modern, full-stack **Link-in-Bio** builder built with **Next.js, Prisma, Supabase, and Shadcn UI**. Users can create customizable profile pages, manage links, choose themes, and track basic analytics — all inside a simple SaaS-ready architecture.

---

## 🚀 Features
- 🔐 Supabase Auth for secure login  
- 📌 Dashboard to add, edit, delete, and reorder links  
- 🌎 Public profile pages at `/u/username`  
- 🎨 Multiple preset themes  
- 📊 Click analytics for each link  
- ⚡ Built with Next.js App Router  
- ☁️ Deployable instantly on Vercel  

---

## 🧱 Tech Stack
- **Frontend:** Next.js, TailwindCSS, Shadcn UI  
- **Backend:** Next.js Server Actions / API Routes  
- **Database:** Supabase Postgres  
- **ORM:** Prisma  
- **Auth:** Supabase Auth  
- **Deployment:** Vercel  

---

## 📦 Installation & Setup

### 1. Clone the repo
```bash
git clone https://github.com/your-username/link-in-bio-saas.git
cd link-in-bio-saas
```

### 2. Install dependencies
```bash
npm install
```

### 3. Create a Supabase project & add env vars
Add this to your `.env`:
```
NEXT_PUBLIC_SUPABASE_URL=your_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key
DATABASE_URL=your_postgres_connection_string
```

### 4. Run Prisma migrations
```bash
npx prisma migrate dev
```

### 5. Start the development server
```bash
npm run dev
```

---

## 📁 Project Structure
```
/app
  /dashboard
  /u/[username]
/components
/prisma
```

---

## 🛠️ Future Enhancements
- Custom domains  
- Premium themes  
- Stripe subscriptions  
- QR code generator  
- Advanced analytics  

---

## 📄 License
MIT License — free to use and modify.
