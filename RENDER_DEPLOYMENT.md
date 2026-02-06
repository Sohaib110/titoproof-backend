# TitoProof Backend - Render Deployment Guide

## Prerequisites

- A [Render](https://render.com) account
- Your code pushed to a GitHub/GitLab repository
- MongoDB Atlas database (or other cloud MongoDB provider)

---

## Step 1: Create a New Web Service

1. Log in to your Render dashboard
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub/GitLab repository
4. Select the `titoproof-backend` repository

---

## Step 2: Configure Build & Start Commands

| Setting | Value |
|---------|-------|
| **Name** | `titoproof-backend` |
| **Runtime** | `Node` |
| **Build Command** | `npm install && npm run build` |
| **Start Command** | `npm start` |

> **Important:** The build command compiles TypeScript to JavaScript. The start command runs the compiled `dist/index.js` file.

---

## Step 3: Set Environment Variables

In the **Environment** section, add the following variables:

| Key | Value | Description |
|-----|-------|-------------|
| `NODE_ENV` | `production` | Sets production mode |
| `PORT` | `10000` | Render assigns port automatically, but you can set this |
| `DATABASE_MODE` | `mongodb` | Use MongoDB for persistence |
| `MONGODB_URI` | `mongodb+srv://<user>:<pass>@<cluster>.mongodb.net/?retryWrites=true&w=majority` | Your MongoDB Atlas connection string |
| `DB_NAME` | `titoproof` | Database name |

> **Note:** Replace the `MONGODB_URI` with your actual MongoDB Atlas connection string.

---

## Step 4: Deploy

1. Click **"Create Web Service"**
2. Render will automatically:
   - Install dependencies (`npm install`)
   - Build the project (`npm run build`)
   - Start the server (`npm start`)

---

## Troubleshooting

### Error: Cannot find module './index.ts'

**Cause:** Render is trying to run TypeScript directly instead of compiled JavaScript.

**Fix:** Ensure your commands are set correctly:
- Build Command: `npm install && npm run build`
- Start Command: `npm start`

### Error: Cannot connect to MongoDB

**Cause:** MongoDB URI is incorrect or IP not whitelisted.

**Fix:**
1. Verify `MONGODB_URI` is correct in Render environment variables
2. In MongoDB Atlas, go to **Network Access** → **Add IP Address** → **Allow Access from Anywhere** (`0.0.0.0/0`)

### Error: Port already in use

**Cause:** Hardcoded port conflict.

**Fix:** Ensure your code uses `process.env.PORT`:
```javascript
const PORT = process.env.PORT || 3000;
```

---

## File Reference

### render.yaml (Optional - for Infrastructure as Code)

If you prefer declarative configuration, a `render.yaml` file is included in the repo:

```yaml
services:
  - type: web
    name: titoproof-backend
    runtime: node
    buildCommand: npm install && npm run build
    startCommand: npm start
    envVars:
      - key: NODE_ENV
        value: production
```

### package.json Scripts

```json
{
  "scripts": {
    "dev": "ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  }
}
```

---

## Quick Checklist

- [ ] Repository connected to Render
- [ ] Build command: `npm install && npm run build`
- [ ] Start command: `npm start`
- [ ] `NODE_ENV` set to `production`
- [ ] `DATABASE_MODE` set to `mongodb`
- [ ] `MONGODB_URI` configured with Atlas connection string
- [ ] `DB_NAME` set to `titoproof`
- [ ] MongoDB Atlas IP whitelist includes `0.0.0.0/0`

---

## Support

If deployment still fails, check the Render logs for specific error messages and verify all environment variables are correctly set.
