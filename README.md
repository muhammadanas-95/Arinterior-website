# AR Interior & Design

[Visit the studio website](https://www.arinteriorsgd.com/) · [Project gallery](Website/src/data/arInteriorData.ts) · [Frontend](Website/src/)

A portfolio for an interior design studio in Sargodha, Pakistan. Visitors can compare room designs, inspect the materials and fittings in each project, and contact the studio about a similar space.

| Kitchen | Wardrobe | Media wall |
| :---: | :---: | :---: |
| ![Modern classic kitchen](Website/public/Kitchen-1.webp) | ![Glass wardrobe](Website/public/wardrobe-1.webp) | ![TV media wall](Website/public/Media-wall-1.webp) |

## Explore the portfolio

- **Browse by room.** Filter 14 projects across kitchens, wardrobes and media walls. Open a project to see its photograph and design details without leaving the gallery.
- **Compare finishes.** Step through the featured projects or inspect a listing for details such as tinted glass, drawer finishes and built-in lighting.
- **Start an enquiry.** Open the contact form from the services section or use the floating WhatsApp button to reach the studio.

## How the site is built

The site uses React 19, TypeScript, Tailwind CSS and Motion. Vite serves the frontend and builds the static site. Project content lives in the repository, so browsing the gallery needs no database.

| Area | Source |
| --- | --- |
| Page sections, navigation and modal state | [App.tsx](Website/src/App.tsx) |
| Project descriptions, services and image references | [arInteriorData.ts](Website/src/data/arInteriorData.ts) |
| Category filters and project details | [Gallery](Website/src/components/NewListingsSection.tsx) · [Detail view](Website/src/components/ListingDetailModal.tsx) |
| Photography, video and search engine files | [Public assets](Website/public/) |

## Run locally

Use Node.js 22.12 or later with npm. From the repository root, run

```bash
cd Website
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). Choose **Kitchens**, open a project, then close it to return to the filtered gallery.

The [contact form](Website/src/components/ContactModal.tsx) sends enquiries through FormSubmit. Local previews use the configured recipient, so avoid submitting test messages to the studio.

## Check and build

Run these commands from `Website/`.

| Command | Purpose |
| --- | --- |
| `npm run lint` | Check TypeScript without emitting files |
| `npm run build` | Generate the static site in `dist/` |
| `npm run preview` | Preview the generated build locally |
