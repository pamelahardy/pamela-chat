# Deploying "Ask about my work" to your real site

This folder has everything needed. No coding required — just following steps.

## What's in here
- `index.html` — the chat widget (frontend)
- `api/chat.js` — the backend that holds your API key and talks to Claude

## Steps

### 1. Get an API key
- Go to https://console.anthropic.com
- Sign up / log in
- Go to "API Keys" → Create Key
- Copy it somewhere safe (you'll paste it once, in step 4)
- Note: this requires putting a small amount of credit on the account (a few dollars covers a lot of chat use — this isn't a subscription, you only pay for what's actually used)

### 2. Create a free Vercel account
- Go to https://vercel.com and sign up (free tier is enough for this)
- You can sign up with your GitHub account if you have one, or with email

### 3. Deploy this folder
- Easiest path: create a new GitHub repository, upload this whole folder to it
- In Vercel, click "Add New Project," connect that GitHub repo, click Deploy
- Vercel will give you a live URL, like `ask-pamela.vercel.app`

### 4. Add your API key to Vercel (never in the code itself)
- In your Vercel project, go to Settings → Environment Variables
- Add one: Name = `ANTHROPIC_API_KEY`, Value = the key you copied in step 1
- Redeploy (Vercel usually prompts you to)

### 5. Connect it to your real site
Two options:
- **Simplest:** link to the Vercel URL directly from your portfolio (e.g., a button that opens `ask-pamela.vercel.app` in a new tab)
- **More seamless:** embed it as an iframe inside your Lab section on pamelahardy.com:
  ```html
  <iframe src="https://ask-pamela.vercel.app" style="width:100%; height:580px; border:none; border-radius:6px;"></iframe>
  ```

## Cost
You only pay for actual usage of the Anthropic API — typically fractions of a cent per conversation for a widget like this. No fixed monthly fee unless traffic gets very high.

## If something breaks
Come back to this conversation and paste any error message you see — I can debug it.
