# 🎂 Premium Birthday Surprise Website

> **Ek magical, emotional aur luxury birthday experience** — 12 interactive pages, premium animations, glassmorphism design, fireworks, love letter, wish tree aur bahut kuch!

---

## 📸 Preview

```
🔐 Lock Screen  →  🎂 Cake  →  🗺️ Timeline  →  📸 Gallery  →  💌 Letter
→  📷 Polaroid  →  🎬 Video  →  💖 Special  →  💝 Reasons  →  🎁 Gifts
→  🌳 Wish Tree  →  🎆 Finale
```

---

## 📁 Folder Structure

```
birthday-surprise/
│
├── 📄 birthday-surprise-SINGLE-FILE.html   ← MAIN FILE        ← Offline Support
└── 📁 assets/
    ├── 📁 images/         ← Apni photos yahan rakho
    ├── 📁 music/          ← MP3 files yahan
    ├── 📁 videos/         ← Birthday video yahan
    ├── 📁 icons/          ← App icons
    └── 📁 animations/     ← Lottie files (optional)
```

---

## 🚀 Setup — 3 Steps

### ✅ Recommended: Single File Version 

```
Step 1 → birthday-surprise-SINGLE-FILE.html download karo
Step 2 → assets/ folder same jagah rakho (photos ke liye)
Step 3 → Browser mein open karo — Done! 🎉
```

---

## ✏️ Customization — config.js Guide

**Find the config.js line in index.html file and Edit your Webpages , Make sure do not any section expect Comfig.js**

---

### 👤 1. Names & Basic Info

```js
person: {
  name:        "Priya",          // ← Birthday wale ka naam
  partnerName: "Arjun",          // ← Tumhara naam
  relationship:"Your Jaan",      // ← Relationship type
  birthday:    "2025-07-15",     // ← YYYY-MM-DD format mein
  age:         23,               // ← Kaun sa birthday
  nickname:    "Shona 🌸",       // ← Pet name
},
```

---

### 🔐 2. Password

```js
password:     "1201",                    // ← Apna secret code
passwordHint: "Our first meeting date 💕", // ← Hint jo screen pe dikhega
```

> 💡 Password sirf numbers ka hona chahiye (4-6 digits best)

---

### 🎨 3. Colors (Poora Theme Change)

```js
colors: {
  primary:   "#FF6B9D",   // ← Main color
  secondary: "#C44569",   // ← Dark shade
  accent:    "#F8A5C2",   // ← Light shade
  gold:      "#FFD700",   // ← Gold color
  purple:    "#A855F7",   // ← Purple
  dark:      "#0D0D1A",   // ← Background dark
  light:     "#FFF0F5",   // ← Background light mode
},
```

**🎨 Ready-made Theme Presets:**

| Theme | Primary | Secondary | Purple |
|-------|---------|-----------|--------|
| 💗 Rose (Default) | `#FF6B9D` | `#C44569` | `#A855F7` |
| 💜 Purple Dream | `#A855F7` | `#7C3AED` | `#EC4899` |
| 💙 Ocean Blue | `#3B82F6` | `#1D4ED8` | `#8B5CF6` |
| 💚 Mint Fresh | `#10B981` | `#059669` | `#8B5CF6` |
| 🧡 Sunset | `#F97316` | `#EA580C` | `#A855F7` |

---

### 🗺️ 4. Memory Timeline (Page 3)

```js
timeline: [
  {
    date:        "15 Jan 2022",           // ← Date
    title:       "The Day We Met 💫",     // ← Title
    description: "Tumhari story yahan...", // ← Description
    emoji:       "💫",                    // ← Emoji
    image:       "assets/images/memory1.jpg", // ← Photo path
    color:       "#FF6B9D",              // ← Dot color
  },
  // ← Aur memories add karo...
],
```

> 💡 Unlimited memories add kar sakte ho!

---

### 📸 5. Photo Gallery (Page 4)

```js
gallery: [
  { src: "assets/images/gallery1.jpg", caption: "Always smiling 💕" },
  { src: "assets/images/gallery2.jpg", caption: "My favorite view 🌸" },
  // ← Aur photos add karo (unlimited)
],
```

**Photo Size Tips:**
- Best size: **800×600px** ya **1200×800px**
- Max size: **500KB per photo** (loading fast rehti hai)
- Format: JPG, PNG, WebP sab chalega

---

### 📷 6. Polaroid Wall (Page 6)

```js
polaroids: [
  {
    src:      "assets/images/p1.jpg",  // ← Photo
    caption:  "Our first selfie! 📸",  // ← Caption neeche
    rotation: -5,                      // ← Tilt (-10 se +10)
  },
  // ← Aur polaroids add karo
],
```

> 💡 Double-click karo polaroid flip hoti hai!
> 💡 Drag karke move kar sakte ho!

---

### 💌 7. Love Letter (Page 5)

```js
letter: {
  greeting: "My Dearest Priya,",    // ← Opening line
  body: [
    "Pehla paragraph...",           // ← Har string ek paragraph
    "Doosra paragraph...",
    "Teesra paragraph...",
    // ← Unlimited paragraphs
  ],
  closing:   "Yours, always,",      // ← Closing line
  signature: "Arjun 💕",            // ← Signature
},
```

---

### 🎬 8. Birthday Video (Page 7)

**Local Video:**
```js
video: {
  src:   "assets/videos/birthday.mp4",  // ← Apni video
  youtube: "",                           // ← Blank raho
  title: "A Special Message 🎬",
},
```

**YouTube Video:**
```js
video: {
  src:     "",
  youtube: "https://www.youtube.com/embed/YOUR_VIDEO_ID", // ← YouTube embed URL
  title:   "A Special Message 🎬",
},
```

> 💡 YouTube URL kaise banayein:
> `https://youtu.be/ABC123` → `https://www.youtube.com/embed/ABC123`

---

### 🎵 9. Background Music (Page-wise)

```js
music: {
  unlock:   "assets/music/unlock.mp3",   // ← Lock open hone par
  birthday: "assets/music/birthday.mp3", // ← Cake page
  memory:   "assets/music/memory.mp3",   // ← Timeline page
  gallery:  "assets/music/gallery.mp3",  // ← Gallery page
  letter:   "assets/music/letter.mp3",   // ← Letter page
  ending:   "assets/music/ending.mp3",   // ← Finale page
  default:  "assets/music/main.mp3",     // ← Default BGM
  volume:   0.4,                         // ← 0.0 se 1.0
},
```

> 💡 Agar music nahi hai toh blank string `""` rakh do — koi error nahi aayega

---

### 💖 10. Why You're Special Cards (Page 8)

```js
specialReasons: [
  {
    emoji: "💫",
    title: "Your Smile",
    text:  "It literally lights up every room...",
  },
  // ← Aur cards add karo
],
```

---

### 💝 11. 365 Reasons (Page 9)

```js
reasons: [
  "The way you say my name ☀️",
  "How you laugh at your own jokes 😂",
  "Your passion for things you love 🔥",
  // ← Unlimited reasons add karo!
],
```

---

### 🎁 12. Surprise Gifts (Page 10)

```js
gifts: [
  {
    icon:        "🎫",
    title:       "Movie Date Coupon",
    description: "One free movie date!",
    type:        "coupon",    // "coupon" | "link" | "message"
    value:       "MOVIEDATE2025",
    color:       "#FF6B9D",
  },
  {
    icon:  "💸",
    title: "Amazon Gift Card",
    type:  "link",
    value: "https://amazon.in/your-gift-link",  // ← Real link
    color: "#FFD700",
  },
  {
    icon:  "💌",
    title: "Secret Message",
    type:  "message",
    value: "",   // ← Description mein message likho
    color: "#A855F7",
  },
],
```

**Gift Types:**
| Type | Kya dikhaega |
|------|-------------|
| `"coupon"` | Coupon code box |
| `"link"` | Clickable link button |
| `"message"` | Sirf description |

---

### 🌳 13. Wish Tree (Page 11)

```js
wishes: [
  "May every dream you have come true 🌟",
  "May you always find reasons to smile 😊",
  // ← Unlimited wishes
],
```

---

### 💬 14. Shayari & Quotes (Page 9)

```js
shayari: {
  emotional:        [...],  // ← Hindi shayari (30 default)
  romantic:         [...],  // ← Romantic lines (20 default)
  cute:             [...],  // ← Cute wishes (20 default)
  emotional_quotes: [...],  // ← Emotional quotes (20 default)
  funny:            [...],  // ← Funny wishes (20 default)
},
```

> 💡 Koi bhi array mein apni shayari add karo — automatically rotate hogi

---

### 🌟 15. Effects On/Off

```js
effects: {
  sparkles:        true,   // ← Background star particles
  floatingHearts:  true,   // ← Floating hearts
  snow:            false,  // ← Snow (true karo winter ke liye ❄️)
  flowers:         true,   // ← Floating flowers 🌸
  butterflies:     true,   // ← Butterflies 🦋
  meteors:         true,   // ← Shooting stars ✨
  cursorTrail:     true,   // ← Custom glow cursor
  autoSlideshow:   true,   // ← Gallery auto-play
  slideshowDelay:  3000,   // ← Auto-play speed (ms)
},
```

---

### 🎆 16. Finale Page (Page 12)

```js
ending: {
  mainText:  "Happy Birthday! 🎉",
  subText:   "Priya",
  message:   "Thank you for being the most incredible person...",
  signature: "With all my love — Arjun ❤️",
},
```

---

## 🖼️ Images — Kaise Add Karein

### Step 1: Photos rename karo

| Section | File Name | Count |
|---------|-----------|-------|
| Timeline | `memory1.jpg`, `memory2.jpg` ... | Jitni chahiye |
| Gallery | `gallery1.jpg`, `gallery2.jpg` ... | Jitni chahiye |
| Polaroid | `p1.jpg`, `p2.jpg` ... | Jitni chahiye |
| Video Thumbnail | `video-thumb.jpg` | 1 |

### Step 2: `assets/images/` folder mein rakho

### Step 3: `config.js` mein path update karo

```js
// Example:
{ src: "assets/images/gallery1.jpg", caption: "Our memory 💕" }
```

> 💡 **Agar photo nahi hai** → Beautiful gradient placeholder automatically dikhega. Koi error nahi!

---

## 🌐 Website Share Kaise Karein

### Option 1 — Netlify (Sabse Aasan, FREE) ⭐

```
1. https://app.netlify.com/drop kholo
2. Apna poora folder drag & drop karo
3. Ek URL milega — share karo! 🎉
```

### Option 2 — GitHub Pages (FREE)

```
1. GitHub pe naya repo banao
2. Saari files upload karo
3. Settings → Pages → Deploy from main
4. URL milega: https://username.github.io/repo-name
```

### Option 3 — Vercel (FREE)

```
1. https://vercel.com par jao
2. "Add New Project" → folder upload karo
3. Deploy → URL share karo
```

### Option 4 — Same WiFi par share karo

```bash
# Node.js hai toh:
npx serve .

# Python hai toh:
python -m http.server 8080

# Phir: http://YOUR_IP:8080 share karo
```

---

## 📱 Pages — Complete Guide

| # | Page | Features |
|---|------|----------|
| 1 | 🔐 **Password Lock** | PIN keypad, 3D gift box, balloons, stars, wrong password shake |
| 2 | 🎂 **Birthday Cake** | Candle blow, fireworks, confetti, flying balloons, emoji explosion |
| 3 | 🗺️ **Memory Timeline** | Scroll animation, image cards, glowing path, infinite memories |
| 4 | 📸 **Photo Gallery** | Masonry grid, lightbox, shimmer loading, gradient fallback, swipe support |
| 5 | 💌 **Love Letter** | Envelope open animation, typewriter effect, floating hearts |
| 6 | 📷 **Polaroid Wall** | Drag & drop, flip animation, gradient placeholder |
| 7 | 🎬 **Special Video** | Cinema mode, glow border, confetti on end, YouTube support |
| 8 | 💖 **Why You're Special** | 3D tilt cards, scroll reveal, animated icons |
| 9 | 💝 **365 Reasons** | Carousel, shayari section, heart burst animation, swipe support |
| 10 | 🎁 **Surprise Gifts** | Gift boxes, reveal animation, coupon/link/message types |
| 11 | 🌳 **Wish Tree** | Glowing leaves, fireflies, night mode, click popup |
| 12 | 🎆 **Final Celebration** | Fireworks engine, confetti rain, emoji rain, butterflies, photo wall |

---

## 🎮 Hidden Features

| Feature | Kaise Use Karein |
|---------|-----------------|
| 🌙 Dark/Light Mode | Top-right button click karo |
| 🎵 Music On/Off | Bottom-right button click karo |
| 🔊 Volume Control | Bottom-right slider drag karo |
| ⌨️ Keyboard PIN | Lock screen pe keyboard se type karo |
| ← → Arrow Keys | Lightbox mein photos navigate karo |
| ESC | Lightbox band karo |
| 👆 Swipe | Gallery aur Reasons pe touch swipe karo |
| 👆👆 Double Tap | Polaroid flip karne ke liye |
| 🖱️ Drag | Polaroid ko move karne ke liye |
| 💫 Click Anywhere | Heart burst effect |

---

## 🐛 Troubleshooting

| Problem | Reason | Fix |
|---------|--------|-----|
| CSS nahi dikh raha, sab plain text | CSS file load nahi hui | **Single file version use karo** |
| Saare pages ek saath dikh rahe | Same ↑ | Single file version use karo |
| Images nahi dikh rahi | Path galat hai | Check karo file name config se match karta hai |
| Music nahi chal raha | Browser policy | Music button manually click karo |
| Video nahi chal raha | File path ya format | MP4 use karo ya YouTube embed |
| Password kaam nahi kar raha | Wrong format | Sirf numbers use karo, quotes ke saath `"1507"` |
| PWA install nahi ho raha | HTTP needed | Netlify/Vercel pe deploy karo (HTTPS chahiye) |
| Mobile pe kuch kaam nahi | Touch events | Latest Chrome/Safari use karo |

---

## ⚙️ Technical Details

```
Language:     HTML5, CSS3, Vanilla JavaScript (ES6+)
Frameworks:   None (Zero dependencies)
File Size:    ~150 KB (single file, without assets)
Browser:      Chrome, Firefox, Safari, Edge (modern)
Mobile:       Fully responsive + touch support
PWA:          Yes (offline support via Service Worker)
Performance:  Lazy loading, shimmer placeholders, deferred rendering
Animations:   Pure CSS + Canvas API (no GSAP needed)
```

---

## 📦 File Size Guide

```
Single HTML file:    ~150 KB
Per gallery photo:   ~100-500 KB (recommended)
Music per track:     ~3-5 MB (MP3, 128kbps)
Video:               ~10-50 MB (MP4)

Total recommended:   < 100 MB for fast loading
```

---

## 💡 Pro Tips

```
✅ Single file version use karo — koi path issue nahi
✅ Photos WebP format mein compress karo (sabse fast)
✅ Music 128kbps MP3 rakho (small size, good quality)
✅ Netlify Drop pe deploy karo — 30 seconds mein live!
✅ Mobile pe bhi test karo pehle
✅ Incognito mode mein test karo — cache issue nahi hogi
✅ Password simple rakho jisse woh aasani se type kar sake
✅ Timing ke liye birthday se 1 din pehle link bhejo
```

---

## 🔒 Privacy Note

```
• Koi data server pe nahi jaata
• Sab kuch user ke browser mein run hota hai
• Password config.js mein plain text mein hai
• Agar private rakhna hai toh link sirf unhe bhejo
```

---

## 📞 Quick Reference Card

```
╔══════════════════════════════════════╗
║   BIRTHDAY SURPRISE — QUICK GUIDE   ║
╠══════════════════════════════════════╣
║  Edit:    config.js                  ║
║  Open:    index.html / single file   ║
║  Photos:  assets/images/             ║
║  Music:   assets/music/              ║
║  Video:   assets/videos/             ║
║  Host:    netlify.com/drop (free)    ║
╠══════════════════════════════════════╣
║  Password:  config.js → password     ║
║  Name:      config.js → person.name  ║
║  Colors:    config.js → colors       ║
║  Letter:    config.js → letter       ║
║  Gifts:     config.js → gifts        ║
╚══════════════════════════════════════╝
```

---

*Made with 💕 — Premium Birthday Surprise Website*
*Ek baar customize karo, lifetime yaad rahega! 🎂*