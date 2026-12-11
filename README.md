# 🚀 Startup2Gov

A startup copilot for government challenges. Startup2Gov helps startups discover relevant opportunities, evaluate eligibility, and manage their applications through a centralized platform.

---

## 🛠️ Tech Stack

- **Frontend:** React, Vite, JavaScript
- **Backend & Database:** Supabase (PostgreSQL)
- **Routing:** React Router
- **Styling:** CSS
- **Icons:** Lucide React

---

## 📂 Project Structure

```text
Startup2Gov/
├── public/
├── src/
│   └── services/
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/aanyash02/Startup2Gov.git
```

### 2. Navigate to the project directory

```bash
cd Startup2Gov
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure Supabase

Create a Supabase project and configure your environment variables.

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Replace the placeholder values with your Supabase project credentials. Do not commit your `.env` file to GitHub.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal.
