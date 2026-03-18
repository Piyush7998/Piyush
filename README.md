# Indian Wedding Invitation Website

A modern, premium Indian wedding invitation website built with Next.js, React, and Tailwind CSS.

## Features

- 🎨 **Beautiful Design**: Elegant Indian wedding aesthetic with gold and floral themes
- 📱 **Fully Responsive**: Mobile-first design that works on all devices
- ✨ **Smooth Animations**: Framer Motion powered animations and transitions
- 📅 **Event Details**: Multiple wedding events (Haldi, Mehendi, Sangeet, Wedding, Reception)
- ⏰ **Countdown Timer**: Live countdown to the wedding day
- 📸 **Photo Gallery**: Beautiful photo gallery with lightbox
- 📍 **Venue Location**: Google Maps integration
- 📝 **RSVP System**: Complete RSVP form with database integration
- 🎵 **Background Music**: Wedding music with play/pause controls
- 🌍 **Multi-language**: English and Hindi support
- 📱 **PWA Ready**: Installable as a mobile app

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS with custom wedding theme
- **Animations**: Framer Motion
- **Icons**: Lucide React, React Icons
- **Database**: Firebase (for RSVP and guest management)
- **Deployment**: Vercel ready

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd indian-wedding-invitation
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
```

4. Configure Firebase:
- Create a Firebase project
- Add your Firebase credentials to `.env.local`

5. Run the development server:
```bash
npm run dev
```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
src/
├── app/                 # Next.js app directory
├── components/          # React components
│   ├── sections/        # Main sections
│   └── ui/             # Reusable UI components
├── data/               # Static data
├── lib/                # Utility functions
├── styles/             # Global styles
└── types/              # TypeScript type definitions
```

## Customization

### Wedding Details

Edit `src/data/wedding-data.ts` to customize:
- Bride and Groom names
- Wedding date and events
- Photos and videos
- Family details

### Styling

The wedding theme uses custom Tailwind CSS colors:
- `gold` (50-900): Gold color palette
- `rose` (50-900): Rose color palette
- `cream`: Cream background color

### Firebase Configuration

1. Create a Firebase project
2. Enable Authentication and Firestore
3. Add your credentials to `.env.local`:
```
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

## Deployment

### Vercel

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Other Platforms

The project is configured to work with any platform that supports Next.js.

## Features Overview

### 1. Hero Section
- Animated couple names
- Wedding date display
- Call-to-action button
- Parallax background effects

### 2. Invitation Opening
- Envelope animation
- Sound effects
- Smooth transition to main site

### 3. Couple Story
- Timeline format
- Scroll-based animations
- Photo integration

### 4. Event Details
- Multiple wedding events
- Expandable cards
- Dress code information
- Venue details

### 5. RSVP System
- Form validation
- Guest management
- Database storage
- Admin dashboard

### 6. Photo Gallery
- Grid layout
- Lightbox view
- Lazy loading
- Category filtering

### 7. Music Player
- Background music
- Play/pause controls
- Volume control

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support, please open an issue in the GitHub repository or contact the development team.

---

Made with ❤️ for Priya & Rohan's wedding celebration
