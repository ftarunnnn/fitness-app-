# Deployment Guide

This guide covers deploying the FitnessAI application to production.

## Prerequisites

- Node.js 18+ installed
- Vercel account (free tier works)
- Supabase project created
- Anthropic API key
- Sentry account (optional, for error monitoring)

## Environment Variables

Create a `.env.local` file with the following variables:

```bash
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# OAuth Providers (Optional)
# NEXT_PUBLIC_GOOGLE_CLIENT_ID=your_google_client_id
# NEXT_PUBLIC_APPLE_CLIENT_ID=your_apple_client_id

# Anthropic AI Configuration
ANTHROPIC_API_KEY=your_anthropic_api_key

# Sentry Error Monitoring
NEXT_PUBLIC_SENTRY_DSN=your_sentry_dsn
```

## Database Setup

1. Go to your Supabase project dashboard
2. Navigate to the SQL Editor
3. Run the schema SQL from `supabase/schema.sql`
4. Run the seed data SQL from `supabase/seed-exercises.sql` (optional)
5. Enable Row Level Security (RLS) policies are included in the schema

### Storage Setup

1. In Supabase, create a storage bucket named `images`
2. Make it public
3. Create folders: `profiles`, `meals`, `progress`

## Vercel Deployment

### Option 1: Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy
vercel
```

### Option 2: Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Click "Add New Project"
3. Import your GitHub repository
4. Configure environment variables in Vercel dashboard
5. Click "Deploy"

### Environment Variables in Vercel

Add these in your Vercel project settings:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `ANTHROPIC_API_KEY`
- `NEXT_PUBLIC_SENTRY_DSN`

## Post-Deployment Steps

### 1. Verify Database Connection

Check that the app can connect to Supabase by:
- Navigating to the app
- Attempting to sign up/login
- Checking browser console for errors

### 2. Test AI Features

- Navigate to `/coach`
- Send a test message to verify Anthropic API is working
- Check browser console for API errors

### 3. Test Image Uploads

- Navigate to profile settings
- Try uploading a profile photo
- Verify it appears in Supabase Storage

### 4. Test Notifications

- Enable notifications in browser settings
- Verify service worker is registered
- Test notification scheduling

### 5. Configure Sentry (Optional)

If using Sentry:
1. Create a new project in Sentry
2. Add the DSN to environment variables
3. Verify error tracking is working by triggering an error

## Monitoring

### Sentry

Sentry is configured for error monitoring. Check your Sentry dashboard for:
- Error rates
- Performance metrics
- User feedback

### Vercel Analytics

Vercel provides built-in analytics:
- Page views
- Web Vitals
- Geographic distribution

## Troubleshooting

### Build Errors

If the build fails:
1. Check environment variables are set correctly
2. Verify all dependencies are installed
3. Check Vercel build logs for specific errors

### Database Connection Issues

If the app can't connect to Supabase:
1. Verify `NEXT_PUBLIC_SUPABASE_URL` is correct
2. Check Supabase project is active
3. Verify RLS policies allow access
4. Check browser console for specific errors

### AI Features Not Working

If the AI coach doesn't respond:
1. Verify `ANTHROPIC_API_KEY` is valid
2. Check API key has sufficient credits
3. Verify API endpoint is accessible
4. Check browser console for API errors

### Image Uploads Failing

If image uploads fail:
1. Verify Supabase Storage bucket exists
2. Check bucket is public
3. Verify file size is under 5MB
4. Check browser console for specific errors

## Performance Optimization

The app includes several performance optimizations:

- Lazy loading for heavy components (charts, animations)
- Image optimization with Next.js Image component
- Code splitting with dynamic imports
- React Query for data caching
- Service worker for offline support

### Lighthouse Scores

Target scores:
- Performance: 90+
- Accessibility: 95+
- Best Practices: 90+
- SEO: 90+

Run Lighthouse to verify:
```bash
npm run build
npm run start
# Then run Lighthouse in Chrome DevTools
```

## Security Checklist

- [ ] Environment variables are set in Vercel (not committed to git)
- [ ] Supabase RLS policies are enabled
- [ ] API keys are server-side only (Anthropic)
- [ ] Rate limiting is enabled on API routes
- [ ] Input validation is implemented
- [ ] HTTPS is enforced (automatic on Vercel)
- [ ] CORS is configured correctly

## Scaling Considerations

### Database

- Supabase handles scaling automatically
- Monitor database size in Supabase dashboard
- Consider upgrading plan for higher limits

### API Routes

- Rate limiting prevents abuse
- Consider implementing caching for frequently accessed data
- Monitor API response times in Sentry

### Storage

- Supabase Storage has generous free tier
- Monitor storage usage
- Implement cleanup for old images if needed

## Backup Strategy

- Supabase provides automated backups
- Export database schema regularly
- Backup environment variables securely
- Keep deployment history in Git

## Support

For issues with:
- **Vercel**: [Vercel Support](https://vercel.com/support)
- **Supabase**: [Supabase Support](https://supabase.com/support)
- **Anthropic**: [Anthropic Support](https://support.anthropic.com)
- **Sentry**: [Sentry Support](https://sentry.io/support/)
