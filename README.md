# 🚀 Triveo Tech — Full-Stack MERN Website

A complete, production-ready MERN stack website for **Triveo Tech**, an IT services company. Features a modern public-facing website with 5 service pages, portfolio, blog, contact form, and a full-featured admin dashboard.

---

## 📦 Tech Stack

| Layer      | Technology                                    |
|------------|-----------------------------------------------|
| Frontend   | React 18, React Router v6, Framer Motion      |
| State      | Context API + Axios                           |
| Charts     | Recharts                                      |
| Backend    | Node.js, Express.js                           |
| Database   | MongoDB + Mongoose                            |
| Auth       | JWT (JSON Web Tokens)                         |
| Security   | Helmet, Rate Limiting, Mongo Sanitize         |
| Styling    | Custom CSS with design tokens (no UI library) |

---

## 🗂️ Project Structure

```
triveo-tech/
├── server/                     # Node.js + Express backend
│   ├── controllers/            # Route handlers
│   │   ├── auth.js             # Authentication
│   │   ├── services.js         # Services CRUD
│   │   └── main.js             # Portfolio, Blog, Enquiry, Lead, Analytics
│   ├── models/                 # Mongoose schemas
│   │   ├── User.js
│   │   ├── Service.js
│   │   ├── PricingPlan.js
│   │   ├── Portfolio.js
│   │   ├── BlogPost.js
│   │   └── Enquiry.js          # Enquiry + Lead models
│   ├── middleware/
│   │   ├── auth.js             # JWT protect + authorize
│   │   └── error.js            # Global error handler
│   ├── routes/                 # Express routers
│   │   ├── auth.js
│   │   ├── users.js
│   │   ├── services.js
│   │   ├── pricing.js
│   │   ├── portfolio.js
│   │   ├── blog.js
│   │   ├── enquiries.js
│   │   ├── leads.js
│   │   └── analytics.js
│   ├── utils/
│   │   └── seeder.js           # Database seeder with sample data
│   └── index.js                # Server entry point
│
├── client/                     # React frontend
│   ├── public/
│   │   └── index.html          # SEO-optimized HTML with structured data
│   └── src/
│       ├── assets/styles/
│       │   └── global.css      # Design system (tokens, components, utilities)
│       ├── components/
│       │   ├── common/         # Navbar, Footer, PrivateRoute
│       │   └── admin/          # AdminLayout with sidebar
│       ├── context/
│       │   └── AuthContext.js  # Auth state + Axios config
│       └── pages/
│           ├── HomePage.js     # Hero, Services, Portfolio, Testimonials, Blog, CTA
│           ├── AboutPage.js    # Story, MVV, Team, Timeline
│           ├── ServicesPage.js # Services listing
│           ├── ServiceDetailPage.js # Features, Process, Benefits, Pricing, FAQ
│           ├── PortfolioPage.js     # Filterable grid + project modal
│           ├── BlogPage.js         # Blog listing
│           ├── BlogDetailPage.js   # Individual post
│           ├── ContactPage.js      # Form, map, info
│           ├── NotFoundPage.js
│           └── admin/
│               ├── AdminLogin.js
│               ├── AdminDashboard.js  # Analytics + Recharts
│               ├── AdminEnquiries.js  # View/manage enquiries
│               ├── AdminLeads.js      # Lead pipeline management
│               ├── AdminBlogs.js      # Blog CRUD editor
│               ├── AdminServices.js   # Service management
│               ├── AdminPortfolio.js  # Portfolio CRUD
│               └── AdminUsers.js      # User management
│
├── .env.example               # Environment variables template
├── package.json               # Root scripts (concurrently dev)
└── README.md
```

---

## ⚡ Quick Start

### Prerequisites
- Node.js ≥ 18
- MongoDB (local) or MongoDB Atlas account
- npm or yarn

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd triveo-tech

# Install all dependencies (root + client)
npm run install-all
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env with your MongoDB URI and other settings
```

Required `.env` variables:
```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/triveo_tech
JWT_SECRET=your_super_secret_key_here
JWT_EXPIRE=30d
CLIENT_URL=http://localhost:3000
```

### 3. Seed Database

```bash
npm run seed
```

This creates:
- ✅ Admin user (`admin@triveotech.com` / `Admin@123456`)
- ✅ 5 services with features, process, FAQs
- ✅ 15 pricing plans (Basic/Standard/Premium for each service)
- ✅ 4 portfolio projects
- ✅ 1 sample blog post

### 4. Run Development Server

```bash
npm run dev
```

This starts:
- **Backend**: http://localhost:5000
- **Frontend**: http://localhost:3000

---

## 🔑 Admin Dashboard

Navigate to: **http://localhost:3000/admin/login**

```
Email:    admin@triveotech.com
Password: Admin@123456
```

### Admin Features:
| Module | Features |
|--------|----------|
| Dashboard | Analytics overview, line/bar/pie charts (Recharts) |
| Enquiries | View, update status, delete contact submissions |
| Leads | Full pipeline (new → won), add/delete leads |
| Blog Posts | Create, edit, publish/draft, delete posts |
| Services | View all services, toggle active/inactive |
| Portfolio | Add/delete showcase projects |
| Users | Create/manage admin users (superadmin only) |

---

## 🌐 API Endpoints

### Public
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/services` | Get all active services |
| `GET` | `/api/v1/services/:slug` | Get service + pricing plans |
| `GET` | `/api/v1/portfolio` | Get portfolio projects |
| `GET` | `/api/v1/blog` | Get published blog posts |
| `GET` | `/api/v1/blog/:slug` | Get single blog post |
| `GET` | `/api/v1/pricing` | Get pricing plans |
| `POST` | `/api/v1/enquiries` | Submit contact form |
| `POST` | `/api/v1/auth/login` | Admin login |

### Protected (Bearer token required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/auth/me` | Get current user |
| `GET` | `/api/v1/enquiries` | Get all enquiries |
| `PUT` | `/api/v1/enquiries/:id` | Update enquiry status |
| `GET` | `/api/v1/leads` | Get all leads |
| `POST` | `/api/v1/leads` | Create lead |
| `PUT` | `/api/v1/leads/:id` | Update lead |
| `POST` | `/api/v1/blog` | Create blog post |
| `PUT` | `/api/v1/blog/:id` | Update blog post |
| `DELETE` | `/api/v1/blog/:id` | Delete blog post |
| `GET` | `/api/v1/analytics` | Dashboard analytics |
| `GET` | `/api/v1/users` | Get all users (superadmin) |

---

## 🎨 Design System

The site uses a custom CSS design system with tokens defined in `global.css`:

```css
--primary:    #4F46E5  /* Indigo */
--secondary:  #06B6D4  /* Cyan */
--accent:     #F97316  /* Orange */
```

Key design features:
- Glassmorphism effects (backdrop-filter)
- Gradient backgrounds and text gradients
- Framer Motion animations (fade-up, stagger, float)
- Mobile-first responsive design
- Smooth hover transitions
- Custom scrollbar styling

---

## 🚀 Production Build

```bash
# Build React app
cd client && npm run build

# Set NODE_ENV=production in .env

# Start server (serves React build)
npm start
```

---

## 📝 Customization Guide

### Adding a New Service
1. Use the seeder or POST to `/api/v1/services` with the service data structure
2. Add pricing plans via `/api/v1/pricing`
3. The service page is automatically generated from the slug

### Updating Content
All content (services, portfolio, blog) is managed through:
- The Admin Dashboard at `/admin`
- Or directly via the REST API

### Email Notifications
Configure SMTP in `.env` to enable email notifications on new enquiries:
```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=your@email.com
SMTP_PASSWORD=your_app_password
```

---

## 🔒 Security Features

- JWT authentication with expiry
- Bcrypt password hashing (12 rounds)
- Rate limiting (100 req/15 min)
- MongoDB injection sanitization
- Helmet security headers
- CORS configuration
- Input validation (express-validator)
- Role-based access control (admin/superadmin)

---

## 📄 License

MIT License — Free to use for commercial and personal projects.

---

Built with ❤️ by Triveo Tech
