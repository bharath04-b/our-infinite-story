# 🚀 Quick Start Guide

## To Run the App:

1. **Open Terminal** in the project folder
2. Run:
   ```bash
   npm start
   ```
3. **Browser opens automatically** at http://localhost:3000

---

## ✏️ Quick Customization Checklist

### ✅ Must Do Before Sharing:

1. **Edit Memories** → `src/data/memories.js`
   - Replace sample photos with your real photos
   - Write your real stories
   - Add real dates

2. **Write Letters** → `src/data/letters.js`
   - Write personal love letters
   - Make them heartfelt and genuine

3. **Customize "Little Things"** → `src/data/loveReasons.js`
   - List actual things you love about her
   - Be specific and personal

4. **Set Secret Question** → `src/pages/Secret.jsx` (line 19-20)
   - Change the question
   - Change the answer
   - Edit the secret message

5. **Personalize Promise** → `src/pages/Promise.jsx`
   - Edit the promises to match your relationship
   - Add your signature

---

## 📸 Where to Get Images:

### Option 1: Your Own Photos (Best!)
- Upload to a service like [Imgur](https://imgur.com) or [Cloudinary](https://cloudinary.com)
- Copy the direct image URL
- Use in memories.js

### Option 2: Free Stock Photos
- [Unsplash](https://unsplash.com) - High quality, free
- [Pexels](https://pexels.com) - Great romantic photos
- Copy the image URL (right-click → Copy Image Address)

---

## 🎵 Adding Music:

1. Get a royalty-free song or use your special song
2. Put the file in: `public/music/song.mp3`
3. In `src/pages/MemoryDetail.jsx`, line 84:
   ```jsx
   <MusicToggle musicUrl="/music/song.mp3" />
   ```

---

## 🌐 Deploy Online (Free):

### Easiest: Netlify
1. Run: `npm run build`
2. Go to [netlify.com/drop](https://app.netlify.com/drop)
3. Drag the `build` folder
4. Get your URL!

### Alternative: Vercel
1. Install: `npm install -g vercel`
2. Run: `npm run build` then `vercel`
3. Follow prompts
4. Get your URL!

---

## 💡 Pro Tips:

- **Test on your phone** before sending
- **Proofread everything** - typos kill romance
- **Use high-quality photos** - blurry pics = less impact
- **Be authentic** - write from your heart
- **Time it right** - send at a meaningful moment

---

## 🆘 Quick Fixes:

### App won't start?
```bash
rm -rf node_modules
npm install
npm start
```

### Images not showing?
- Check URLs are valid
- Use https:// not http://
- Make sure images are publicly accessible

### Changes not appearing?
- Save the file
- Refresh browser (Cmd/Ctrl + R)
- Or stop server (Ctrl + C) and restart (`npm start`)

---

## 📱 Test Checklist:

- [ ] All images load correctly
- [ ] All text is personalized
- [ ] Secret question works
- [ ] Tested on mobile phone
- [ ] Tested on desktop
- [ ] All buttons work
- [ ] Music plays (if added)
- [ ] No typos anywhere
- [ ] Navigation flows smoothly

---

**When everything looks perfect, deploy it and send her the link! 💖**

Remember: The effort you put into customizing this will mean everything to her. Good luck! 🌟
