# Hisham Ardwan Marketplace

Arabic-first multi-vendor marketplace for products and services across Arab countries.

## Stack
- Static frontend: HTML, CSS, JavaScript
- Authentication, Postgres, Row Level Security and image storage: Supabase
- Contact and order negotiation: direct WhatsApp links
- Hosting workflow: GitHub Pages

## Supabase setup
The frontend uses the project's public publishable key. It is safe for browser use only while Row Level Security and table/storage policies remain enabled. Never add a service-role key to this repository.

The database migrations create marketplace tables, vendor application workflow, protected role assignment and review RPC. The owner account is provisioned automatically when `hishamar1996@gmail.com` signs up. Register with that exact email to obtain the owner role. No user accounts existed when setup was completed.

## Publish
1. Open GitHub **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow deploys the repository contents whenever a commit is pushed to `main`.
4. In Supabase Authentication URL Configuration, set the production Site URL and add the deployed GitHub Pages URL to Redirect URLs.
5. Test email confirmation, sign-in, vendor application, store approval, listing moderation and WhatsApp contact before sharing the site.

## Current scope
- Public approved listings for products and services
- Search and product/service filters
- Email/password registration and login
- Vendor applications and owner/moderator approval
- Vendor store creation and listing submission
- Image upload to the `listing-images` bucket
- Admin moderation of stores and listings
- Direct WhatsApp contact

## Not yet complete
- English UI translation
- Custom domain
- Payments, subscriptions and commissions (deferred; initial model is direct WhatsApp contact)
- Automated end-to-end browser testing
