# 🚀 Local Setup Guide: HoloGuard

Follow these steps to run the Holistic Steganography & Intelligence platform on your local machine.

## 1. Prerequisites
- **Node.js**: Version 18.x or higher
- **Supabase**: A free Supabase project for PostgreSQL (or any PostgreSQL instance)
- **Gemini API Key**: From [Google AI Studio](https://aistudio.google.com/)

## 2. Initial Setup
1. **Extract the ZIP** file you downloaded.
2. Open your terminal in the project root.
3. Install dependencies:
   ```bash
   npm install
   ```

## 3. Configuration (Crucial)
Create a file named `.env` in the root directory (copy from `.env.example`):
```env
# Database (PostgreSQL)
DATABASE_URL=your_supabase_connection_string

# Authentication
JWT_SECRET=any_random_secure_string

# AI Features
MY_GEMINI_KEY=your_gemini_api_key
```

> **Note**: For `DATABASE_URL`, use the **Transaction Pooler** URL (usually port 6543) from Supabase settings for better performance.

## 4. Running the Project
The project uses a combined Express + Vite setup. To start the entire stack:
```bash
npm run dev
```

The application will be accessible at `http://localhost:3000`.

## 5. Deployment Build
To build for production:
```bash
npm run build
npm start
```

## Troubleshooting AI Quota Limits
If you see **"AI Quota Limit Hit"**:
- Gemini image generation models have daily limits on free-tier keys.
- The app will automatically fall back to high-quality random assets from the cloud storage so you can still test the steganography features.
- To increase limits, you can set up billing in your Google Cloud project [here](https://aistudio.google.com/app/billing).
