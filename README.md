**🫓 Bhuree — Project Memory & Notes**

Last updated: August 15, 2026

What is Bhuree?

A niche food discovery app — not a generic food delivery or review platform. Focused on specific dishes, hyper-local, community-driven. Think Wikipedia meets Zomato — but only for the dishes that matter.

Domain: bhuree.com (already purchased) Hosting: Vercel (Phase 3) Codebase location: /Users/divyanshverma/.gemini/antigravity/scratch/bhuree Built with: Antigravity (Gemini-based AI coding tool)

Core Philosophy
- Dish-centric, not city-centric — same dish appears across cities, city is just a filter
- Community-driven — users add spots, users review spots, no owner input
- No photos — chips + ratings are the USP, photos are Zomato's job
- Gen Z UX — tap, swipe, react. No long forms, no sliders, no star ratings
- Apple-level minimalism — warm palette, clean whitespace, emoji chips do the heavy lifting

Tech Stack

Frontend
- Framework: Vite + React (TypeScript)
- Styling: CSS Modules — no UI library (no MUI, no Chakra)
- Color Palette:
--Saffron: #F5A623
--Dark Amber: #2C1A0E
--Off-white: #FAF7F2
- Font: Inter (SF Pro feel)
- Mobile-first throughout

Phase 2 (not built yet)

Database & Auth: Supabase (PostgreSQL)
Map: Mapbox GL JS (custom 🫓 pin icons)
Photo Storage: Supabase Storage buckets

Phases
✅ Phase 1 — Static MVP (COMPLETE)
- Mock data only, no backend
- All reviews save to local state (reset on refresh)
- No user auth
- All core UI components built and working
⬜ Phase 2 — Live Data
- Supabase integration
- Real user accounts
- Live spot submissions
- Live reviews
- Photo upload (added back in this phase)
- Mapbox map view
⬜ Phase 3 — Deploy
- bhuree.com on Vercel
- Domain connect (5 min job)
- Data Model (TypeScript Types)

- typescript

type PriceRange = "budget" | "mid" | "premium"
type DishId = "chole-bhature" | "masala-dosa" | 
              "bisi-bele-bath" | "filter-coffee" | 
              "biryani" | "neer-dosa" | string

interface Spot {
  id: string
  name: string
  city: string
  area: string
  address: string
  lat: number
  lng: number
  price_range: PriceRange
  timing_open: string
  timing_close: string
  is_verified: boolean
  dish_ids: DishId[]
  discovered_by: string // username
}

interface Review {
  id: string
  spot_id: string
  user_id: string
  dish_id: DishId
  photo_urls: string[]  // Phase 2
  // chips selected from dishCityConfig
  selected_chips: Record<string, string[]>
  vibe_rating: VibeRating
  extra_note?: string
  created_at: string
}

type VibeRating = 
  "🤌 Must Visit" | "😋 Solid" | 
  "😐 Theek Hai" | "👎 Skip"

interface User {
  id: string
  username: string
  avatar_url: string
  city: string
  badges: string[]
  spots_added: number
  total_reviews: number
}

interface Bookmark {
  id: string
  user_id: string
  spot_id: string
}
Folder Structure
bhuree/
├── src/
│   ├── types/
│   │   └── index.ts              # All TypeScript types
│   ├── data/
│   │   └── mockData.ts           # 4 spots, mock users & reviews
│   ├── config/
│   │   ├── dishes.ts             # Dish registry
│   │   └── dishCityConfig.ts     # City-aware chip config
│   ├── components/
│   │   ├── common/               # Navbar, FilterBar etc.
│   │   ├── dishes/
│   │   │   └── chole-bhature/    # Dish-specific components
│   │   └── review-flow/          # 3-step review modal
│   └── utils/                    # Helpers
City-Aware Chip System

Key insight: Same dish, different city = different chips shown.

typescript
// src/config/dishCityConfig.ts
type ChipCategories = Record<string, string[]>
type CityConfig = Record<string, ChipCategories>
type DishCityConfig = Record<string, CityConfig>

// Adding a new city is just adding a new key:
"masala-dosa": {
  "bangalore": { ... },
  "delhi": { ... },    // just add this later
}

Currently defined: Bangalore only Future: Delhi, Mumbai, Amritsar, Hyderabad etc.

Dishes & Chips (Bangalore)
🫓 Chole Bhature
Bhatura Texture: 🔥 Crispy | ☁️ Fluffy | 🧈 Soft | 💧 Oily
Chole Style: 🌑 Dark Pindi | 🌶️ Spicy AF | 🍛 Mild & Gravy | 🫕 Amritsari
Accompaniments: 🧅 Sirka Pyaaz | 🥒 Achaar | 🥭 Imli | 🌿 Lassi | 🌶️ Green Chilli
🥣 Masala Dosa
Dosa Style: 🟡 Benne | 🔴 Mysore Masala | 🥇 Classic Crispy | 🧅 Onion Masala
Texture: 🔥 Crispy & Thin | 🧈 Soft Center | 🌙 Paper Thin | 🫓 Thick & Crunchy
Chutney: 🥥 Coconut | 🍅 Tomato | 🌿 Pudina | 🧄 Garlic
Sambar: 💧 Thin | 🍲 Thick & Chunky
Ghee: 💛 Heavy | ⚖️ Medium | 🌿 Light
🍚 Bisi Bele Bath
Consistency: 🌊 Runny | ⚖️ Semi-Thick | 🫕 Thick & Hearty
Masala: 🏠 Homemade | 🏪 MTR Style | 🌶️ Extra Spicy
Toppings: 🥜 Peanuts | 💰 Cashews | 🫧 Kara Boondi | 🥄 Ghee | 🍟 Papad
Sides: 🥗 Cucumber Raita | 🥒 Pickle | 🍌 Banana Chips | ❌ Just the Bath
☕ Filter Coffee
Strength: 💪 Strong | ⚖️ Balanced | ☁️ Mild
Chicory: ✅ With Chicory | ❌ Pure Coffee
Froth: 🌊 High Froth | 💧 Low Froth
Served In: 🥃 Brass Tumbler-Davara | 🔩 Steel Tumbler-Davara | ☕ Cup
Sweetness: 🍬 Sweet | ⚖️ Medium | 🧂 Unsweetened
🍱 Biryani
Style: 🍃 Donne | 🌶️ Andhra | 🏺 Hyderabadi | 🌸 Awadhi | 🐟 Thalassery
Rice: 🌾 Basmati | 🟤 Seeraga Samba | 🫘 Jonne (Sorghum)
Served In: 🍃 Donne Leaf Cup | 🍌 Banana Leaf | 🍽️ Plate
Meat: 🦴 Bone-in | 🥩 Boneless | 🍗 Nati Chicken
Spice: 🌿 Mild | 🌶️ Medium | 🔥 Fiery
Note: "Donne Biryani" is Bangalore's native style — served in areca nut leaf cups at Military Hotels (Shivaji Military Hotel etc.). Not army-style, just the culture name.
🫔 Neer Dosa
Texture: 🌙 Lacy & Paper Thin | ☁️ Soft & Delicate
Pairing: 🥥 Coconut Chutney | 🥥🍯 Kai-Hoovu | 🍗 Chicken Saaru | 🐟 Fish Curry | 🌿 Veg Sagu | 🥭 Mango Rasayana
Origin Style: 🌊 Coastal Mangalorean | 🏛️ Udupi Style
Note: Coastal Karnataka dish, "Neer" = water in Tulu/Kannada
UI Components Built (Phase 1)
Component	Status	Notes
SpotCard	✅ Done	Warm minimal, emoji chips, saffron Must Visit badge, "Discovered by" credit line
SpotList	✅ Done	Scrollable, city filter tabs
ReviewFlow	✅ Done	2-step bottom sheet, chip select + vibe rating
SpotDetail	✅ Done	Community insights, reviews list, floating Add Review
Leaderboard	✅ Done	Top contributors, badges, city filter, weekly reset label
BottomNav	✅ Done	Fixed bottom tab — Home + Leaderboard
Map View	⬜ Phase 2	Mapbox, custom 🫓 pins
Review UX Flow

No photos in Phase 1. Photos come back in Phase 2.

Step 1: Chip Selection
→ Chips pulled dynamically from dishCityConfig
   based on dish + city of spot
→ Single select: texture, style
→ Multi select: accompaniments
→ Selected chips highlight in #F5A623

Step 2: Vibe Rating
→ 🤌 Must Visit — "Iconic, worth traveling for"
→ 😋 Solid — "Really good, will come back"
→ 😐 Theek Hai — "Decent, nothing special"
→ 👎 Skip — "Don't bother"

Optional: "+ Add a note" collapsed text field
Contributor / Incentive System

Problem solved: Why would users add spots? Answer: Recognition + Gamification

"🔍 Discovered by @username" 
→ Permanent credit on every SpotCard

Badges:
→ 🔍 Discoverer — added a spot
→ 🔥 Trendsetter — spot got 10 reviews  
→ 🏆 Legend — spot got 50 reviews

Weekly Leaderboard:
→ Top contributors by city
→ Spots added + reviews given
Mock Data Spots
Sita Ram Diwan Chand — Paharganj, New Delhi
☁️ Fluffy | 🌑 Dark Pindi | 🤌 Must Visit
Nagpal Chole Bhature — Lajpat Nagar IV, New Delhi
🔥 Crispy | 🌶️ Spicy AF | 🤌 Must Visit
Guru Kripa — Sion West, Mumbai
🧈 Soft | 🍛 Mild & Gravy | 😋 Solid
Kanha Sweets — Lawrence Road, Amritsar
☁️ Fluffy | 🫕 Amritsari | 🤌 Must Visit
Key Decisions Log
Decision	What	Why
Dish-centric not city-centric	Dishes are global, city is filter	Scales better pan-India
No owner input	Community only	Authenticity, Wikipedia model
No photos Phase 1	Chips only	Simplicity, Zomato already has photos
City-aware chips	dishCityConfig.ts	Benne Dosa only relevant in Bangalore
No sliders/stars	Emoji chips + vibe	Gen Z UX, faster, more expressive
Static first	Mock data Phase 1	Ship fast, validate before backend
Dish-agnostic folder structure	dishes/chole-bhature/	Easy to add new dishes later
Mapbox over Google Maps	Phase 2	Cheaper, custom styling, free tier sufficient
What's Next
Phase 1 — COMPLETE ✅

All MVP UI components built and working with mock data.

Phase 2 (Next up)
 Supabase setup — auth, spots, reviews tables
 Real user login/signup
 Live spot submissions by users
 Live reviews (persist across sessions)
 Photo upload (Supabase Storage)
 Mapbox map view — custom 🫓 pins
 Leaderboard goes live (real data)
 Badges auto-awarded on milestones
Phase 3
 Deploy to bhuree.com
 Vercel setup
 Domain connect (5 min job)
Future (Pan-India)
 Add Delhi chips for all dishes
 Add Mumbai chips
 Add Hyderabad, Chennai, Kolkata
 Add more dishes city by city
 Regional language support (Hindi UI etc.)
