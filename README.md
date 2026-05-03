# Thumblify - AI Thumbnail Generator 🚀

## 🎯 Overview
Thumblify is a full-stack AI-powered thumbnail generator for content creators (YouTube, TikTok, Instagram). Generate professional, clickbait-optimized thumbnails using advanced AI prompts, styles, and color palettes. Features community sharing, user credits, and protected generation studio.

**Live Demo**: [localhost:5173 after npm run dev](#quick-start)

## ✨ Key Features
- **AI Generation**: Text-to-thumbnail using optimized prompts (Pollinations.ai backend)
- **Styles & Palettes**: Bold, Gaming, Cinematic + 5 color schemes
- **Responsive Studio**: Preview, regenerate, download HD thumbnails
- **User System**: JWT auth, credit-based (Free:10, Pro:200/mo), upgrade flow
- **Community Feed**: Browse/like/share public thumbnails
- **Proxy Images**: Secure CORS handling for external AI images
- **Modern UI**: Tailwind CSS, React Router, glassmorphism dark theme

| Frontend | Backend |
|----------|---------|
| React 18 + Vite | Node.js + Express |
| Tailwind CSS | MongoDB + Mongoose |
| React Context (Auth) | OpenAI/Pollinations AI |
| React Router | JWT + bcrypt |
| Axios API | Credit system |

## 🏗️ Project Structure
```
thumblify-initial_codes/
├── client/                 # React frontend
│   ├── src/
│   │   ├── pages/         # Home (updated landing), Generate (studio), Community, Auth
│   │   ├── components/    # Navbar, ThumbnailCard, Footer, etc.
│   │   ├── context/       # AuthContext (user/credits)
│   │   └── utils/         # constants.js (styles/palettes), thumbnailUrls.js (proxy)
│   ├── tailwind.config.js # Custom colors (brand-pink/purple)
│   └── package.json       # React deps
├── server/                # Node API
│   ├── controllers/       # auth, ai, thumbnail
│   ├── models/            # User/Thumbnail
│   ├── routes/            # Protected routes
│   └── utils/             # Prompt cache, token
└── README.md             # This file
```

**Recent Update**: Home.jsx → Production landing page with hero, features, testimonials, pricing (Pro popular), CTA. Fully responsive/animated.

## 🚀 Quick Start

### 1. Prerequisites
- Node.js 18+
- MongoDB URI (edit server/config/db.js)
- OpenAI/Pollinations API key? (uses public pollinations.ai)

### 2. Backend
```bash
cd thumblify-initial_codes/server
npm install
npm run dev  # http://localhost:5000
```

### 3. Frontend
```bash
cd thumblify-initial_codes/client
npm install
npm run dev  # http://localhost:5173
```

### 4. Test Flow
1. Visit Home → Generate Now
2. Signup/Login (JWT, credits assigned)
3. Generate thumbnail (title + style → AI prompt)
4. Preview/Download/Share to Community
5. My Generations (protected)

## 🔧 Environment Variables

**server/.env** (create):
```
MONGO_URI=mongodb://localhost:27017/thumblify
JWT_SECRET=your-super-secret-jwt-key
PORT=5000
```

**client/.env** (optional):
```
VITE_API_URL=http://localhost:5000/api
```

## 📱 Pages & Flows
- **/** `Home.jsx` ← **UPDATED** Landing (hero, pricing Pro $19/200 credits)
- **/generate** Studio (protected, form → AI → preview)
- **/my-generations** Personal thumbs (delete/download)
- **/community** Public feed (like/share)
- **/login** / **/signup** AuthPage

## 🎨 UI Components
- `ThumbnailCard`: Download/like/delete
- `Navbar`: Auth state, credits display
- `Footer`: Branding
- `LoadingSpinner/Toast`: UX

## 🤖 AI Backend Details
- **Generate**: Title → structured prompt (style/aspect/palette)
- **Pollinations.ai**: Free public endpoint, proxied via /thumbnails/proxy
- **Prompt Cache**: server/utils/promptCache.js for speed
- **Credit System**: User model tracks credits, deduct per gen

## 🛠️ Customization
- Add styles/palettes: `client/src/utils/constants.js`
- New features: Extend Generate.jsx form
- DB: Thumbnail model (imageUrl, likes, userId)
- Deploy: Vercel (client) + Render (server + Mongo Atlas)

## 📈 Performance
- Vite HMR (1s reload)
- Lazy img loading
- Optimized prompts (tested CTR boost)
- Mongo indexes on user/thumbnails

## 🔒 Security
- JWT middleware (ProtectedRoute)
- Input validation
- CORS proxy for AI images
- bcrypt passwords

## ❗ Troubleshooting
- **CORS?** Check VITE_API_URL
- **No preview?** Pollinations.ai downtime → retry
- **Credits 0?** Signup assigns starter credits
- **Styles broken?** `npm run build` → tailwind purge

## 🤝 Contributing
1. Fork → PR to `main`
2. Update Home.jsx styles match app

**Built with ❤️ for creators** – Generate thumbnails that get clicks!

⭐ **Star if useful**
