# 🔧 Code Snippets for Common Customizations

Quick copy-paste code for common changes you might want to make.

---

## 📸 Image URLs

### Using Your Own Photos

**Option 1: Imgur (Easiest)**
1. Go to [imgur.com](https://imgur.com)
2. Click "New post"
3. Upload your image
4. Right-click image → "Copy image address"
5. Use the URL in memories.js

**Option 2: Cloudinary (Professional)**
1. Sign up at [cloudinary.com](https://cloudinary.com) (free)
2. Upload images
3. Copy the URL
4. Use in memories.js

### Example Image URLs:
```javascript
// Good URL format:
"https://images.unsplash.com/photo-1234567890/image.jpg?w=800"
"https://i.imgur.com/ABC123.jpg"
"https://res.cloudinary.com/your-cloud/image/upload/v123/photo.jpg"

// Bad URL format (won't work):
"C:/Users/photos/image.jpg"  // ❌ Local file path
"image.jpg"  // ❌ Relative path
```

---

## 💾 Adding a New Memory

Copy this template into `src/data/memories.js`:

```javascript
{
  id: 7,  // Next number in sequence
  title: "Your Memory Title Here",
  date: "January 12, 2025",
  image: "https://your-image-url-here.com/photo.jpg",
  quote: "A short, romantic quote about this moment",
  fullStory: `Write your full story here. You can make it as long as you want.
  
  You can have multiple paragraphs too.
  
  Just keep writing until you've told the whole story.`,
  whyItMatters: "Explain why this particular moment is special to you both"
}
```

**Important**: Add a comma after the previous memory object!

---

## 💌 Adding a New Letter

Copy this template into `src/data/letters.js`:

```javascript
{
  id: 7,  // Next number in sequence
  title: "Your Letter Title",
  openWhen: "you need to smile",  // Optional! Can be null
  message: `Dear [Her Name],

Write your letter here. Be heartfelt and genuine.

You can have multiple paragraphs.

Express your feelings honestly.

Love always,
[Your Name]`
}
```

---

## 💕 Adding a New "Little Thing"

Copy this template into `src/data/loveReasons.js`:

```javascript
{
  id: 21,  // Next number in sequence
  reason: "The Name of What You Love",
  description: "A detailed explanation of why you love this about her. Be specific and personal.",
  icon: "💖"  // Choose any emoji
}
```

**Popular emojis to use:**
- 😊 😍 🥰 😘 💕 💖 💗 💝 💘 ❤️ 
- 🌹 🌸 🌺 🌻 🌷 ✨ 🌟 ⭐ 💫 
- 🎵 🎶 🎨 📚 ☕ 🎭 🌈 🦋

---

## 🎵 Adding Background Music

### Step 1: Prepare the music file
- Format: MP3 (best compatibility)
- Size: Keep under 5MB for fast loading
- Quality: 128kbps or 192kbps is fine

### Step 2: Add to project
```bash
# Create music folder if it doesn't exist
mkdir public/music

# Copy your music file there
# Name it something simple like: love-song.mp3
```

### Step 3: Use in MemoryDetail page

In `src/pages/MemoryDetail.jsx`, find line ~84:
```jsx
{/* Music toggle - you can add actual music URL */}
<MusicToggle />
```

Change it to:
```jsx
{/* Music toggle with your song */}
<MusicToggle musicUrl="/music/love-song.mp3" />
```

### Multiple Songs for Different Memories

You can add different songs for different memories:

```jsx
// In MemoryDetail.jsx
<MusicToggle musicUrl={
  memory.id === 1 ? "/music/song1.mp3" :
  memory.id === 2 ? "/music/song2.mp3" :
  "/music/default-song.mp3"
} />
```

---

## 🎨 Changing Colors

### Main Pink Color
Find and replace in all CSS files:
```css
/* Old pink */
#ff9a9e
#fad0c4

/* Replace with your preferred color (example: purple) */
#a18cd1
#fbc2eb
```

### Background Colors
In individual page CSS files, find:
```css
background: linear-gradient(135deg, #color1 0%, #color2 100%);
```

Replace with your colors!

**Color palette generators:**
- [coolors.co](https://coolors.co)
- [uigradients.com](https://uigradients.com)

---

## 🔐 Changing Secret Question

In `src/pages/Secret.jsx`, lines 19-25:

```javascript
// CUSTOMIZE THIS: Change the question and correct answer
const secretQuestion = "What's our special song?";
const correctAnswer = "perfect by ed sheeran"; // lowercase, case-insensitive

// Or try these:
// "What did I first say to you?"
// "What's your nickname that only I use?"
// "Where did we have our first kiss?"
// "What's our anniversary date?" → "march 15"
```

### Change the Success Message

Lines 28-38, edit the `secretContent`:
```javascript
const secretContent = {
  title: "You Got It! 🎉",  // Change this
  message: `Your custom success message here!
  
  Write whatever you want her to see.
  
  This is your secret message to her.`  // Change this
};
```

---

## 📝 Changing Promises

In `src/pages/Promise.jsx`, find the promise section (around line 25-50):

```jsx
<p>
  I promise to [your custom promise here].
</p>

<p>
  I promise to [another promise].
</p>
```

Add as many promises as you want!

---

## 🎥 Adding a Video Message

### In the Secret Page

In `src/pages/Secret.jsx`, find the "special-content" div (line ~90):

Replace:
```jsx
<div className="special-content">
  <p className="special-note">
    💝 You can add a special video, photo, or voice message here 💝
  </p>
</div>
```

With:
```jsx
<div className="special-content">
  <video controls style={{width: '100%', borderRadius: '15px'}}>
    <source src="/videos/message-for-you.mp4" type="video/mp4" />
  </video>
  <p className="special-note" style={{marginTop: '1rem'}}>
    A special message just for you 💝
  </p>
</div>
```

Then put your video file in: `public/videos/message-for-you.mp4`

---

## 🖼️ Adding an Image Gallery

Want to add multiple images to a memory? In `src/pages/MemoryDetail.jsx`:

```jsx
// Add after the memory-story div
<div style={{
  display: 'grid',
  gridTemplateColumns: 'repeat(auto-fit, minmax(200px, 1fr))',
  gap: '1rem',
  marginTop: '2rem'
}}>
  <img src="image1.jpg" alt="Memory 1" style={{borderRadius: '10px'}} />
  <img src="image2.jpg" alt="Memory 2" style={{borderRadius: '10px'}} />
  <img src="image3.jpg" alt="Memory 3" style={{borderRadius: '10px'}} />
</div>
```

---

## 🎯 Adding a Navigation Menu

Want a menu to jump between sections? In `src/App.jsx`, add before Routes:

```jsx
<nav style={{
  position: 'fixed',
  top: '20px',
  right: '20px',
  zIndex: 1000,
  background: 'rgba(255, 255, 255, 0.1)',
  backdropFilter: 'blur(10px)',
  padding: '1rem',
  borderRadius: '15px'
}}>
  <Link to="/" style={{color: 'white', margin: '0 0.5rem'}}>Home</Link>
  <Link to="/memories" style={{color: 'white', margin: '0 0.5rem'}}>Memories</Link>
  <Link to="/letters" style={{color: 'white', margin: '0 0.5rem'}}>Letters</Link>
</nav>
```

Don't forget to import Link:
```jsx
import { BrowserRouter as Router, Routes, Route, Link } from 'react-router-dom';
```

---

## 🌐 Custom Domain Name

After deploying to Netlify or Vercel:

1. Go to domain settings
2. Add custom domain
3. Examples:
   - `our-story.netlify.app` → `ourstory.com`
   - Buy domain from [namecheap.com](https://namecheap.com) or [godaddy.com](https://godaddy.com)

---

## 📱 Adding a Splash Screen

In `public/index.html`, add inside `<body>`:

```html
<div id="splash-screen" style="
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #1e1e2e 0%, #2d1b3d 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
">
  <h1 style="color: white; font-size: 2rem;">Loading Our Story... 💕</h1>
</div>
<script>
  window.addEventListener('load', function() {
    setTimeout(() => {
      document.getElementById('splash-screen').style.display = 'none';
    }, 2000);
  });
</script>
```

---

## 🎁 Adding a Download Button (for Photos)

In MemoryDetail page:

```jsx
<a 
  href={memory.image}
  download="our-memory.jpg"
  style={{
    display: 'inline-block',
    padding: '0.8rem 1.5rem',
    background: 'rgba(255, 192, 203, 0.3)',
    color: 'white',
    textDecoration: 'none',
    borderRadius: '25px',
    marginTop: '1rem'
  }}
>
  Download This Photo 📸
</a>
```

---

## 💬 Adding a Counter

Show "Days together" counter on the landing page:

```jsx
// In Landing.jsx, add this function at the top:
const getDaysTogether = () => {
  const startDate = new Date('2024-03-15'); // Your start date
  const today = new Date();
  const diff = today - startDate;
  return Math.floor(diff / (1000 * 60 * 60 * 24));
};

// Then in the JSX, add:
<p className="days-counter">
  {getDaysTogether()} days of loving you 💕
</p>
```

---

## 🔔 Adding Confetti on Landing Page

Install package:
```bash
npm install react-confetti
```

In `Landing.jsx`:
```jsx
import Confetti from 'react-confetti';

// Add this in the component:
const [showConfetti, setShowConfetti] = useState(false);

// In the return JSX:
{showConfetti && <Confetti />}

// Trigger it when clicking the button:
<button onClick={() => {
  setShowConfetti(true);
  setTimeout(() => navigate('/memories'), 2000);
}}>
  Begin Our Journey 💫
</button>
```

---

## 🎨 Font Customization

Change fonts in `src/App.css`:

```css
/* Current fonts */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

/* Add your preferred font */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&display=swap');

/* Then update */
body {
  font-family: 'Playfair Display', serif;
}
```

Browse fonts at [fonts.google.com](https://fonts.google.com)

---

## 🚀 Performance: Lazy Loading Images

For faster loading, add in memory cards:

```jsx
<img 
  src={memory.image}
  alt={memory.title}
  loading="lazy"  // Add this
  className="memory-card-image"
/>
```

---

## 💾 Saving to Home Screen (PWA)

Already included! Users can add to home screen:
- iOS: Share → Add to Home Screen
- Android: Menu → Add to Home Screen

---

Remember: After any change, save the file and refresh your browser to see the update!

**Need help with something not listed here? The code is well-commented - read through the files!** 💪
