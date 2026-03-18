# 🌬️ AirSense AI: Hyperlocal Pollution Intelligence

AirSense AI is a next-generation web application that provides real-time, hyperlocal air quality intelligence. It goes beyond simple numbers by providing an **AI-powered Health Advisory Bot** that proactively suggests travel warnings and health precautions based on your specific district's pollution levels.

![AirSense AI Dashboard](https://raw.githubusercontent.com/lucide-icons/lucide/main/icons/wind.svg)

---

## ✨ Key Features

- **🤖 AI Health Advisor Bot:** Automatically appears when pollution is high. Provides actionable, layman-friendly advice ("Do's" and "Don'ts"), identifies "At Risk" groups, and issues dynamic **Travel Warnings** (e.g., "Avoid travelling here for at least 4 hours").
- **📍 District-Level Autocomplete Search:** A smart search bar that fetches granular location data, allowing you to search for specific districts, cities, or areas instantly.
- **🔐 Secure Authentication:** Full user authentication (Sign In & Sign Up) powered securely by **Supabase**.
- **☁️ Real-time Air Quality Data:** Fetches live PM2.5, PM10, and US AQI data using the Open-Meteo Air Quality API.
- **🗺️ Interactive AQI Map:** Visualizes pollution data on a dynamic grid map over your selected area.
- **🕒 Search History:** Automatically saves your location searches to the cloud (Supabase Database) so you never lose track of the places you monitor.
- **🎨 Premium UI/UX:** Built with a stunning dark-mode glassmorphism aesthetic, smooth micro-animations, and a highly responsive design.

---

## 🛠️ Technology Stack

- **Frontend:** [React](https://reactjs.org/) + [Vite](https://vitejs.dev/)
- **Backend / Database:** [Supabase](https://supabase.com/) (PostgreSQL & Auth)
- **APIs:** [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) & [Geocoding API](https://open-meteo.com/en/docs/geocoding-api)
- **Maps:** [Leaflet](https://leafletjs.com/) with React-Leaflet
- **Icons:** [Lucide-React](https://lucide.dev/)
- **Styling:** Vanilla CSS (Glassmorphism, CSS Variables, Keyframe Animations)

---

## 🚀 Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

- Node.js (v16+ recommended)
- npm or yarn
- A [Supabase](https://supabase.com/) account (for Auth and Database)

### 1. Clone & Install

```bash
git clone https://github.com/your-username/airsense-ai.git
cd airsense-ai
npm install
```

### 2. Set Up Supabase Database

Go to your Supabase project's SQL Editor and run the following script to create the required tables for Search History:

```sql
-- Create the search_history table
CREATE TABLE IF NOT EXISTS public.search_history (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    city TEXT NOT NULL,
    admin2 TEXT,
    country TEXT,
    lat DOUBLE PRECISION NOT NULL,
    lng DOUBLE PRECISION NOT NULL,
    us_aqi INTEGER,
    pm2_5 DOUBLE PRECISION,
    pm10 DOUBLE PRECISION,
    searched_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- Enable RLS and setup policies
ALTER TABLE public.search_history ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can insert their own searches" 
ON public.search_history FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can view their own searches" 
ON public.search_history FOR SELECT USING (auth.uid() = user_id);
```

### 3. Run the App Locally

Start the Vite development server:

```bash
npm run dev
```

Visit `http://localhost:5173` (or the port shown in your terminal) to view the app!

---

## 🎨 Design Philosophy

AirSense AI was designed to make complex environmental data accessible to everyone. Instead of overwhelming users with dense scientific charts, the app translates raw PM2.5 data into beautiful, color-coded UIs and straightforward conversational advice from the AI Assistant.

## 📄 License

This project is licensed under the MIT License.
