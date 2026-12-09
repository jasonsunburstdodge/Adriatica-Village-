# Preview deployment

The canonical source is the main branch of this repository. Import into Vercel as a Next.js project, use npm install and npm run build, and retain the generated preview domain. The site requires a Next.js host rather than static file hosting because the form handler and HTTP redirects use server capabilities.

Keep search indexing disabled and do not attach adriaticavillage.com during review. Configure environment variables only after the client approves providers.

The GitHub Actions verification workflow builds the site and uses Chromium to check all collection routes at 390, 768, 1024, 1440 and 1920 pixels. It saves full-page screenshots at 390, 768 and 1440 pixels as an artifact. Review the actual run result and inspect screenshots before marking acceptance complete. Lighthouse, rich results validation, complete redirect audit and delivery tests remain separate launch gates.

No preview deployment has been verified yet.
