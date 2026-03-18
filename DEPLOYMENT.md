# Deployment Guide

## 🚀 Deploying Your Indian Wedding Invitation Website

### **Method 1: Vercel (Recommended)**

#### **Step 1: Install Dependencies**
```bash
cd indian-wedding-invitation
npm install
```

#### **Step 2: Push to GitHub**
```bash
git init
git add .
git commit -m "Initial commit - Indian Wedding Invitation"
git branch -M main
git remote add origin https://github.com/yourusername/indian-wedding-invitation.git
git push -u origin main
```

#### **Step 3: Deploy to Vercel**
1. Go to [vercel.com](https://vercel.com)
2. Sign up/login with GitHub
3. Click "New Project"
4. Select your repository
5. Vercel will automatically detect Next.js and configure settings
6. Click "Deploy"

#### **Step 4: Configure Environment Variables (Optional)**
In Vercel dashboard → Settings → Environment Variables:
- Copy from `.env.example` if using Firebase
- Add your Firebase credentials

---

### **Method 2: Netlify**

#### **Step 1: Build Project**
```bash
npm run build
```

#### **Step 2: Deploy to Netlify**
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the `out` folder
3. Your site will be live instantly!

---

### **Method 3: Traditional Hosting**

#### **Step 1: Export Static Files**
```bash
npm run build
```

#### **Step 2: Upload Files**
- Upload contents of `out` folder to your hosting provider
- Ensure server supports Node.js or static file hosting

---

## 🔧 **Before Deployment Checklist**

### **✅ Required Steps:**
1. **Install dependencies**: `npm install`
2. **Test locally**: `npm run dev`
3. **Customize wedding data**: Edit `src/data/wedding-data.ts`
4. **Add your photos**: Place images in `public/images/`
5. **Add videos**: Place videos in `public/videos/`
6. **Add music**: Place audio files in `public/music/`

### **🎨 Customization Guide:**

#### **Wedding Details** (`src/data/wedding-data.ts`):
```typescript
export const weddingDetails: WeddingDetails = {
  brideName: "Your Bride Name",
  groomName: "Your Groom Name",
  weddingDate: new Date("2024-12-15T10:00:00"),
  // ... other details
}
```

#### **Events**: Update dates, venues, dress codes
#### **Photos**: Replace placeholder images with actual wedding photos
#### **Videos**: Add YouTube URLs or video files
#### **Music**: Replace with your wedding song

---

## 🌐 **Custom Domain Setup**

### **Vercel:**
1. Go to Project Settings → Domains
2. Add your custom domain
3. Update DNS records as instructed

### **Netlify:**
1. Go to Site Settings → Domain Management
2. Add custom domain
3. Update DNS records

---

## 📱 **Mobile Optimization**

Your site is already mobile-optimized with:
- Responsive design
- Touch-friendly buttons
- Fast loading
- PWA ready

---

## 🔍 **SEO Optimization**

The site includes:
- Meta tags for social sharing
- Semantic HTML structure
- Optimized images
- Fast loading times

---

## 📊 **Analytics Setup**

### **Google Analytics:**
1. Create GA4 property
2. Add tracking ID to `app/layout.tsx`
3. Deploy to start tracking

### **Vercel Analytics:**
- Automatically enabled for Vercel deployments
- Check dashboard for visitor insights

---

## 🛡️ **Security Notes**

- HTTPS enabled by default on Vercel/Netlify
- No sensitive data in client-side code
- RSVP forms should include validation
- Consider rate limiting for RSVP submissions

---

## 🎉 **Post-Deployment**

1. **Test all features** - RSVP, navigation, mobile view
2. **Share with friends** - Use the built-in share buttons
3. **Monitor performance** - Check Vercel/Netlify dashboard
4. **Collect RSVPs** - Set up Firebase if using RSVP feature

---

## 🆘 **Troubleshooting**

### **Build Errors:**
- Run `npm install` to install dependencies
- Check Node.js version (18+ recommended)
- Clear cache: `npm run build` again

### **Deployment Issues:**
- Check environment variables
- Verify build logs in deployment dashboard
- Ensure all files are committed to Git

### **RSVP Not Working:**
- Configure Firebase credentials
- Check Firebase security rules
- Verify environment variables

---

## 📞 **Support**

For deployment issues:
- Check Vercel/Netlify documentation
- Review Next.js deployment guides
- Ensure all dependencies are properly installed

---

**🎊 Your beautiful Indian Wedding Invitation website is now ready to share with the world!**
