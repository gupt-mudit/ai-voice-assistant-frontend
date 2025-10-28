# 🛒 Shopkeeper Assistant - Frontend

Beautiful voice-enabled web app with chat for your LiveKit agent!

## ✨ Features

- 🎤 **Voice Interface**: Talk naturally in Hindi + English
- 💬 **Chat Panel**: See conversation history
- 📦 **Inventory Display**: View stock when agent shares it
- 📱 **Mobile Responsive**: Works on phone, tablet, desktop
- 🎨 **Modern UI**: Beautiful gradient design with animations
- 🔊 **Audio Visualizer**: See voice activity in real-time

## 🚀 Quick Start

### 1. Make sure your agent is running:
```bash
cd ../shopkeeper-assistant
python agent.py dev
```

### 2. Start the frontend:
```bash
npm run dev
```

### 3. Open browser:
```
http://localhost:3000
```

### 4. Click "Start Voice Assistant" and allow microphone!

## 💬 Try These Commands

- "Namaste" or "Hello"
- "5kg aloo add karo"
- "Show me inventory"
- "Set reminder for tomorrow"
- "Generate bill"

## 📁 Project Structure

```
frontend/
├── app/
│   ├── page.tsx              # Main page with connection UI
│   └── api/
│       └── token/
│           └── route.ts      # Token generation API
├── components/
│   └── VoiceAssistantUI.tsx  # Voice + Chat UI
├── .env.local                # LiveKit credentials
└── package.json
```

## 🔧 Configuration

All LiveKit credentials are in `.env.local`:
- `NEXT_PUBLIC_LIVEKIT_URL`: Your LiveKit Cloud URL
- `LIVEKIT_API_KEY`: Your API key
- `LIVEKIT_API_SECRET`: Your API secret

## 📱 Mobile Usage

1. Open on your phone browser (Safari/Chrome)
2. Allow microphone access
3. Works perfectly on mobile!

## 🎨 Customization

**Change colors**: Edit Tailwind classes in `VoiceAssistantUI.tsx`
**Add features**: Modify components to add buttons, forms, etc.
**Change layout**: Adjust flex/grid layouts in the components

## 🚀 Next Steps

1. **Test on mobile**: Open on your phone
2. **Add PWA**: Convert to installable app
3. **Deploy**: Host on Vercel/Netlify

## 🐛 Troubleshooting

**Agent not responding?**
- Make sure `python agent.py dev` is running
- Check browser console for errors
- Verify microphone permission granted

**No audio?**
- Check browser audio settings
- Try different browser (Chrome recommended)
- Check system volume

**Token errors?**
- Verify `.env.local` has correct credentials
- Restart Next.js dev server

## 🎉 Enjoy!

Your shopkeeper now has a beautiful voice interface! 🛒✨
# ai-voice-assistant-frontend
