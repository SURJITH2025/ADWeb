# 🐝 AdHive — Modern Classified Ads Platform

> A production-ready classified ads web app. Post, browse, and find anything — locally.

![AdHive Preview](https://via.placeholder.com/1200x630/0f0e0d/f5a623?text=AdHive+%E2%80%94+Modern+Classified+Ads)

## ✨ Features

- **Browse Listings** — Grid layout with categories, badges, and filters
- **Post Ads** — Full form with title, price, category, location, description
- **Search & Filter** — Live search, category filter, sort by price/date
- **Favourites** — Save ads with one click
- **Contact Sellers** — Reveal phone number directly
- **Auth UI** — Sign In / Register modal (connect to Supabase to activate)
- **Location-Aware** — "Find ads near you" section
- **Fully Responsive** — Mobile, tablet, desktop

## 🚀 Deploy to Netlify in 60 Seconds

1. Push this repo to GitHub
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import from Git**
3. Select your repo
4. Build settings: Leave empty (it's a static HTML file)
5. Click **Deploy site** ✅

That's it! Your site is live at `https://your-site.netlify.app`

## 🔧 Connect Real Backend (Supabase)

To make auth, ads, and image uploads actually work:

### 1. Create a Supabase Project
Go to [supabase.com](https://supabase.com) → New Project

### 2. Create Tables

```sql
-- Users are handled by Supabase Auth automatically

-- Ads table
CREATE TABLE ads (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  price INTEGER DEFAULT 0,
  category TEXT,
  location TEXT,
  phone TEXT,
  seller_id UUID REFERENCES auth.users(id),
  image_url TEXT,
  badge TEXT,
  is_active BOOLEAN DEFAULT true,
  views INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE ads ENABLE ROW LEVEL SECURITY;

-- Anyone can read active ads
CREATE POLICY "Public ads are viewable by everyone" ON ads
  FOR SELECT USING (is_active = true);

-- Only owner can insert/update/delete their ads
CREATE POLICY "Users can manage their own ads" ON ads
  FOR ALL USING (auth.uid() = seller_id);
```

### 3. Enable Storage (Image Uploads)
- Go to Storage → Create bucket `ad-images`
- Set to **Public**

### 4. Add Supabase to Your HTML

Add before `</body>`:
```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
  const { createClient } = supabase;
  const SUPABASE_URL = 'https://YOUR_PROJECT.supabase.co';
  const SUPABASE_ANON_KEY = 'YOUR_ANON_KEY';
  const sb = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
</script>
```

### 5. Replace Simulated Functions

**Post Ad:**
```javascript
async function submitAd() {
  const { data, error } = await sb.from('ads').insert({
    title: document.getElementById('ad-title').value,
    price: parseInt(document.getElementById('ad-price').value) || 0,
    category: document.getElementById('ad-category').value,
    description: document.getElementById('ad-desc').value,
    location: document.getElementById('ad-location').value,
    phone: document.getElementById('ad-phone').value,
    seller_id: (await sb.auth.getUser()).data.user?.id
  });
  if (!error) showToast('🚀 Ad published!');
}
```

**Load Ads:**
```javascript
async function loadAds() {
  const { data } = await sb.from('ads').select('*').order('created_at', { ascending: false });
  renderAds(data || []);
}
```

**Auth:**
```javascript
async function signIn(email, password) {
  const { error } = await sb.auth.signInWithPassword({ email, password });
  if (!error) showToast('✅ Logged in!');
}
```

## 📁 Project Structure

```
adhive/
├── index.html          ← Main app (everything in one file)
├── README.md           ← This file
└── assets/             ← (Optional) Images, icons
```

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML/CSS/JS |
| Fonts | Syne + DM Sans (Google Fonts) |
| Backend (optional) | Supabase (PostgreSQL + Auth + Storage) |
| Hosting | Netlify |

## 🎨 Design System

| Token | Value |
|-------|-------|
| Primary | `#f5a623` (Honey) |
| Dark | `#0f0e0d` (Ink) |
| Paper | `#f5f0e8` |
| Danger | `#c0392b` (Rust) |
| Success | `#4a7c59` (Sage) |
| Font | Syne (headings) + DM Sans (body) |

## 🗺️ Roadmap

- [ ] Supabase auth integration
- [ ] Real image uploads
- [ ] Google Maps embed
- [ ] Chat / messaging between users
- [ ] Ad expiry & renewal
- [ ] Featured ad payments (Razorpay / Stripe)
- [ ] PWA support (offline, installable)
- [ ] Admin dashboard
- [ ] Email notifications

## 📄 License

MIT — Free to use, modify, and deploy.

---

Built with ☕ and 🐝 by AdHive
