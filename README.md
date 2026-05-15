# AI Meal Analyzer

A modern, full-stack MVP application built for hackathons to analyze meals instantly using computer vision and AI. Powered by Google Gemini 3.1, React (Vite), and Express.

## Features
- **Instant Nutrition Breakdown**: Upload/Drag-and-drop food photos and get calories, macros, fiber, sugar, and sodium estimates.
- **Smart Health Score**: AI grades your meal on a 1-10 health spectrum.
- **Actionable AI Feedback**: Get hydration tips and suggestions for healthier alternatives.
- **History Tracking**: LocalStorage-based memory to view past meals and track daily calories.
- **Voice Summary**: Readaloud feature for summaries utilizing Web Speech API.
- **Beautiful UI**: Modern dark theme with transparent glass-morphism, animated cards, and responsive charts.

## Tech Stack
**Frontend**: React 19, Tailwind CSS v4, Framer Motion, Recharts, React-Dropzone
**Backend**: Node.js, Express, `tsx`, `esbuild`
**AI Model**: Google Gemini Flash Preview (`gemini-3-flash-preview`) 

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Set Up Environment Variables
Open the `.env.example` file and configure your API keys. Inside `.env.example`:
```
GEMINI_API_KEY="YOUR_API_KEY_HERE"
```

### 3. Run the Development Server
```bash
npm run dev
```
The server will start on `http://localhost:3000` executing both the backend express code and vite React app middleware on the same port seamlessly!

### 4. Build for Production
To bundle the backend and frontend for deployment:
```bash
npm run build
```
Start the production server via:
```bash
npm start
```

## Deployment Steps
The application is pre-configured to run easily inside a container like Cloud Run or a Platform-as-a-Service like Render or Heroku.
1. The app binds to `0.0.0.0` automatically.
2. The `start` script will be invoked on container start. Ensure `process.env.GEMINI_API_KEY` is set in the environment variables vault of your target deployment platform.

## Demo Flow for Hackathons
1. Show the modern **Landing Page**.
2. Click "Start Analyzing" to open the **Dashboard**.
3. Upload an aesthetic dinner picture showing different foods.
4. Watch the glowing AI loading animation spin up.
5. Demonstrate the generated Pi-Chart and health tips. Click "Listen to Summary".
6. Navigate to the **History** tab to show the tracker memory.

Good luck!
