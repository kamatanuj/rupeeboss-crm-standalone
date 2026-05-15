# Rupeeboss CRM - Standalone Version

## 🚀 Quick Start

This is a **standalone, portable version** of the Rupeeboss CRM that works on any static web hosting without server-side dependencies.

### What Works
- ✅ View all 174 leads
- ✅ Search and filter leads
- ✅ View lead summaries
- ✅ View full conversation transcripts
- ✅ Follow-ups (stored in browser localStorage)
- ✅ Document upload/download (stored in browser localStorage)
- ✅ Email generation from transcripts
- ✅ Sentiment analysis display
- ✅ Admin/user login system
- ✅ Pagination

### What Doesn't Work (requires server)
- ❌ Auto-update from ElevenLabs API
- ❌ Server-side data persistence (uses localStorage instead)
- ❌ Multi-user sync (each browser is independent)

## 📦 Deployment Options

### Option 1: Cloudflare Pages (Recommended)
```bash
npx wrangler pages deploy . --project-name=rupeeboss-standalone
```

### Option 2: Netlify
```bash
npm install -g netlify-cli
netlify deploy --prod --dir=.
```

### Option 3: Vercel
```bash
npm install -g vercel
vercel --prod
```

### Option 4: Any Web Server
Just upload these files to any web server:
- `index.html` - Main application
- `dashboard_data.json` - Lead data
- `followups.json` - Default follow-ups
- `rupeeboss-logo.jpg` - Logo

### Option 5: GitHub Pages
1. Push to GitHub repo
2. Enable GitHub Pages in settings
3. Select main branch

## 🔐 Default Login Credentials

- **Admin:** admin / admin123
- **User:** user / user123

## 📝 Data Storage

All data is stored in the browser's localStorage:
- Follow-ups: `rupeeboss_followups`
- Documents: `rupeeboss_documents`
- Deleted leads: `rupeeboss_deleted_leads`
- User credentials: `crm_credentials`

## 🔄 Updating Lead Data

To update with new leads:
1. Replace `dashboard_data.json` with new data
2. Increment version in `index.html` (line 12)
3. Redeploy

## 📊 Current Stats
- Total Leads: 174
- HOT Leads: 63
- COLD Leads: 111
- Last Updated: May 15, 2026

## 🆘 Support

For issues or questions, contact the development team.
