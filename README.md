# Restock Maps - Legal Documents

This folder contains the Privacy Policy and Terms of Service for Restock Maps, hosted on GitHub Pages.

## Setup GitHub Pages

1. Push this repository to GitHub
2. Go to repository Settings → Pages
3. Under "Source", select "Deploy from a branch"
4. Select branch: `main` (or `master`)
5. Select folder: `/docs`
6. Click "Save"

## URLs

Once GitHub Pages is enabled, your legal documents will be available at:

- Homepage: `https://[your-username].github.io/pokemaps_regen/`
- Privacy Policy: `https://[your-username].github.io/pokemaps_regen/privacy.html`
- Terms of Service: `https://[your-username].github.io/pokemaps_regen/terms.html`

## Update App Configuration

After deploying, update these files with your GitHub Pages URLs:

1. `apps/mobile/app.config.ts` - Add privacy policy URL
2. `APP_STORE_LISTING.md` - Replace `[your-privacy-policy-url]` and `[your-terms-url]`

## Files

- `index.html` - Landing page with links to legal docs
- `privacy.html` - Privacy Policy page
- `privacy.md` - Privacy Policy markdown source
- `terms.html` - Terms of Service page
- `terms.md` - Terms of Service markdown source

## Updating Content

To update the legal documents:

1. Edit `privacy.md` or `terms.md`
2. Copy changes to parent directory: `cp docs/privacy.md PRIVACY_POLICY.md`
3. Commit and push to GitHub
4. Changes will be live in a few minutes

## Contact

support@restockmaps.com
