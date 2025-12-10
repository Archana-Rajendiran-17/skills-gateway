# Deploying Opportune Hub to Vercel

## ✅ Changes Completed
- Title changed to "Opportune Hub"
- "Made with Emergent" badge removed from code
- Meta description updated
- Code cleaned and ready for deployment

## Prerequisites
1. A Vercel account (sign up at https://vercel.com)
2. Your code pushed to a Git repository (GitHub, GitLab, or Bitbucket)

## Deployment Steps

### Option 1: Deploy via Vercel CLI

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Navigate to your frontend directory:**
   ```bash
   cd /app/frontend
   ```

3. **Login to Vercel:**
   ```bash
   vercel login
   ```

4. **Deploy:**
   ```bash
   vercel
   ```

5. **Follow the prompts:**
   - Link to existing project or create new
   - Confirm project settings
   - Deploy!

### Option 2: Deploy via Vercel Dashboard (Recommended)

1. **Push your code to GitHub/GitLab/Bitbucket**

2. **Go to Vercel Dashboard:**
   - Visit https://vercel.com/dashboard
   - Click "Add New" → "Project"

3. **Import your repository:**
   - Select your Git provider
   - Choose your repository
   - Click "Import"

4. **Configure Build Settings:**
   ```
   Framework Preset: Create React App
   Root Directory: frontend
   Build Command: yarn build
   Output Directory: build
   Install Command: yarn install
   ```

5. **Environment Variables (if needed):**
   - Add `REACT_APP_BACKEND_URL` with your backend URL
   - Or update the `.env` file in your repository

6. **Click "Deploy"**

## Important Notes

### Backend Deployment
- Your backend (FastAPI) needs to be deployed separately
- Options for backend:
  - Vercel (using Python runtime)
  - Railway
  - Render
  - AWS/Google Cloud
  - DigitalOcean

### Update Backend URL
After deploying your backend, update the `REACT_APP_BACKEND_URL` in:
- Frontend `.env` file, or
- Vercel environment variables

### Database (MongoDB)
- Current setup uses local MongoDB
- For production, use:
  - MongoDB Atlas (recommended)
  - Other cloud MongoDB providers
- Update `MONGO_URL` in backend environment variables

## File Structure for Vercel

Your project is already structured correctly:
```
/app/
├── frontend/          # React app (deploy this to Vercel)
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── .env
└── backend/           # FastAPI (deploy separately)
    ├── server.py
    ├── requirements.txt
    └── .env
```

## Troubleshooting

### Build Fails
- Ensure all dependencies are in `package.json`
- Check that build command is `yarn build`
- Verify Node.js version compatibility

### Environment Variables Not Working
- Prefix all React env vars with `REACT_APP_`
- Add them in Vercel dashboard under Project Settings → Environment Variables

### 404 on Refresh
- Vercel automatically handles React Router
- If issues persist, add `vercel.json` with rewrites

## Result
✅ No "Made with Emergent" badge will appear on Vercel
✅ Title will show as "Opportune Hub"
✅ Clean, professional deployment

## Support
- Vercel Docs: https://vercel.com/docs
- React Deployment: https://create-react-app.dev/docs/deployment

---
**Note:** When deployed to Vercel, the "Made with Emergent" badge will NOT appear since it's only injected by Emergent's platform infrastructure.
