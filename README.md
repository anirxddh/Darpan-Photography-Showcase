<div align="center">

# Darpan Photography

_Artistry in Motion_

The official portfolio and content studio for Darpan Photography in Deoghar, Jharkhand.

[View the website](https://darpan-photography-jet.vercel.app/) · [Explore the Studio](https://darpan-photography-jet.vercel.app/admin)

<img src="./assets/desktop.jpg" alt="Darpan Photography desktop homepage with a live concert photograph behind the title" width="860">
<p><em>Desktop homepage in showcase mode</em></p>

<img src="./assets/mobile.jpg" alt="Darpan Photography mobile homepage with a compact menu and stacked actions" width="300">
<p><em>Mobile homepage in showcase mode</em></p>

</div>

---

## Contents

- [About the project](#about-the-project)
- [Public website features](#public-website-features)
- [Studio Admin features](#studio-admin-features)
- [Showcase mode](#showcase-mode)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Deploying on Vercel](#deploying-on-vercel)
- [Design and performance](#design-and-performance)
- [Credits](#credits)

## About the project

Darpan Photography covers weddings, editorials, and live events. The website gives visitors a place to browse the work, explore services, and read the Journal. Studio Admin gives the photographer one place to manage the portfolio and the content that appears around it.

NOTE: The code has been kept private for security & privacy reasons.

## Public website features

### Homepage and navigation

The homepage opens with a full-width photography slideshow, a studio introduction, and buttons to view work or get in touch. Visitors can pause the slideshow. Those who prefer reduced motion see a still image. Desktop navigation and the compact mobile menu link directly to the visible homepage sections.

### Portfolio gallery

Visitors can filter the gallery by category and open individual photographs in a full-screen viewer. The viewer supports previous and next controls, arrow keys, touch swipes, and Escape to close. It restores focus to the photo that opened it. Each photo has a title, category, and descriptive alt text.

### Services, testimonials, and photographer profile

Service cards describe the studio's work, including photography, cinematography, drone coverage, wedding coverage, and albums. Cards can include a photograph and a link to the portfolio or Contact section. Published testimonials show the client's quote and attribution, with optional photos and featured cards. The About section introduces Darpan with a biography, experience and shoot figures, and a portrait when selected.

### Journal

The homepage highlights recent published entries and links to the paginated Journal archive. A full article can include a cover, a section and publication date, formatted text, links, and photographs from the library. Excerpt-only entries appear as Journal teasers and stay outside the article sitemap.

### Contact and discovery

- **Contact and footer.** Visitors can use the studio's email, phone number, and social profiles when the owner has configured them. The inquiry form validates input locally. Actual inquiries go through the published contact links.
- **Search and sharing.** Public pages supply canonical URLs and search metadata. The app generates a sitemap and crawler rules, adds structured data to the homepage and eligible Journal articles, and supplies social cards with a branded image fallback.

## Studio Admin features

The owner Studio at `/admin` uses Supabase authentication and an owner allowlist. The Overview shows total photos, published photos, drafts, categories, Journal entries, and recent uploads. It links directly to the upload queue, media placements, photo library, and Journal editor.

### Photography workflow

1. **Upload.** Choose or drag in up to 12 JPEG, PNG, WebP, or AVIF images per queue, with a 4 MiB limit per file. Set the title, category, alt text, and optional description for each image. Review per-file progress and retry individual failures.
2. **Organize and publish.** Search the library by title, filter by category and publication status, sort results, and switch between grid and list views. Edit photo metadata, set a display order, and publish or unpublish from the library.
3. **Assign placements.** Reuse a photo in multiple destinations such as the homepage slideshow, portfolio gallery, or Journal covers. Set the order independently for each destination and enable, disable, or remove placements from the Media workspace. The live site serves a library photo when it is published and has an enabled placement.
4. **Withdraw or delete.** Disable a placement to remove a photo from that destination, or unpublish it to withdraw it across the site. The photo library surfaces pending storage deletions and supports retrying cleanup.

### Content and site settings

| Workspace | What the owner can do |
| --- | --- |
| **Homepage** | Edit the hero eyebrow, heading, accent line, introduction, button labels, and destinations. Toggle the slideshow, gallery, services, testimonials, About, and Journal. Preview the full homepage before publishing. |
| **Journal** | Search and filter entries, edit the title, slug, excerpt, section, and publication date, and format the article with headings, lists, and links. Pick a cover, insert inline library photos, preview the article, and save as draft or publish with article-specific search metadata. |
| **About** | Edit the profile name, introduction, biography, and experience and shoot figures. Select a library photo for the portrait and publish the updated profile. |
| **Services** | Add, edit, publish, and reorder cards. Choose an icon, attach a library photo, and link to the portfolio or Contact section. |
| **Testimonials** | Edit client names, designations, and quotes. Attach an optional photo, feature selected testimonials, and control publication and display order. |
| **Contact** | Update the contact heading and description, public email and phone, social profiles, footer business name, and footer copy and link label. |
| **Settings** | Manage the site name, search title and description, and default social sharing copy. Select an eligible published JPEG or PNG and preview the sharing card before saving. |

## Showcase mode

With `SHOWCASE_MODE=1`, the Vercel site uses five bundled WebP photographs and built-in content. The slideshow, gallery filters, lightbox, and Journal cards run without Supabase. The public footer links to the Studio demo at `/admin`.

The demo shows sample content in the Studio workspaces. Visitors can edit hero copy, toggle homepage sections, and see the result in a browser preview. The owner Studio handles sign-in, persistent edits, uploads, and publishing when Supabase is active.

<div align="center">
<img src="./assets/studio.jpg" alt="Studio demo overview showing its navigation, photo totals, and sample photo library" width="860">
<p><em>Studio demo overview</em></p>
</div>

## Tech stack

| Technology | Role |
| --- | --- |
| Next.js 16, React 19, TypeScript | Public routes, server rendering, and Studio Admin |
| Tailwind CSS 4 | Responsive layouts and styling |
| Framer Motion and Lucide | Transitions and interface icons |
| Supabase | Postgres content, owner authentication, and private photo storage |
| Vercel | Hosting and deployment |

## Project structure

```text
darpan-photography/
├── app/              # Public pages, Studio Admin, and route handlers
├── components/       # Shared public-facing components
├── data/             # Content defaults and showcase photo metadata
├── public/showcase/  # Bundled showcase photographs
├── supabase/         # Database migrations, setup guides, and SQL tests
├── utils/supabase/   # Server clients and content queries
└── tests/           # Application tests
```

## Design and performance

The design puts the photography first with near-black surfaces, warm gold accents, Manrope headings, and Inter body text. The portfolio adapts from a single-column mobile layout to a wider grid on desktop. Studio navigation moves into a drawer on smaller screens.

The slideshow prioritizes the first image and waits for it to load before preparing the next. Gallery images load as needed, and showcase mode serves its bundled WebP photographs directly. Visible keyboard focus, labelled controls, and reduced-motion support cover recurring interactions. The [search setup guide](SEO-AUDIT.md#search-console-and-bing-setup) explains how to verify the domain and submit the sitemap.

## Credits

Photography by Darpan Photography. Website design and development by [Aniruddha Dey](https://github.com/anirxddh).
