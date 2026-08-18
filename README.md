# Shinwa GrowthScan Production Starter

This version performs a real server-side fetch of a submitted public website and checks observable signals such as title, meta description, H1, CTA language, contact details, social links, service language, trust language, HTTPS and viewport configuration.

Deploy on Vercel: import the repository, deploy, then attach a subdomain such as growthscan.shinwaagency.co.za. Vercel supports server-side Functions for API routes and automatically deploys connected Git repositories. See the official Vercel documentation for deployment details.

For a true production lead system, add a database/CRM, email notifications, rate limiting, analytics and an AI provider. Never expose AI/API secrets in browser code.
