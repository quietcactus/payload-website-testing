# CLAUDE.md - AI Assistant Guide

This document provides essential context for AI assistants working with this codebase.

## Project Overview

This is a **Payload Website Template** - a production-ready website/blog platform built with:

- **Payload CMS 3.73.0** - TypeScript-native headless CMS
- **Next.js 15.4** - React framework with App Router
- **PostgreSQL** - Database via Vercel Postgres adapter
- **TailwindCSS v4** - Styling with typography plugin
- **shadcn/ui** - Component library (Radix UI-based)

## Quick Reference

### Essential Commands

```bash
# Development
pnpm dev              # Start dev server (Next.js + Payload)
pnpm build            # Production build
pnpm start            # Start production server

# Type Safety (run after schema changes)
pnpm generate:types   # Generate Payload TypeScript types
tsc --noEmit          # Validate TypeScript without emitting

# Testing
pnpm test             # Run all tests (integration + e2e)
pnpm test:int         # Vitest integration tests only
pnpm test:e2e         # Playwright E2E tests only

# Linting
pnpm lint             # Run ESLint
pnpm lint:fix         # Auto-fix linting issues

# Database
pnpm payload migrate  # Run migrations
```

### Path Aliases

```typescript
@/*             → ./src/*
@payload-config → ./src/payload.config.ts
```

## Project Structure

```
src/
├── app/
│   ├── (frontend)/           # Public frontend routes
│   │   ├── page.tsx          # Homepage
│   │   ├── [slug]/page.tsx   # Dynamic pages
│   │   ├── posts/            # Blog listing
│   │   └── search/           # Search page
│   └── (payload)/            # Payload admin routes
│       └── admin/            # Admin panel
│
├── collections/              # Payload collection configs
│   ├── Users/                # Auth-enabled users
│   ├── Pages/                # CMS pages with layout builder
│   ├── Posts/                # Blog posts
│   ├── Media/                # File uploads
│   └── Categories.ts         # Post taxonomy
│
├── blocks/                   # Content blocks for layout builder
│   ├── ArchiveBlock/         # Collection archive
│   ├── CallToAction/         # CTA sections
│   ├── Content/              # Rich text content
│   ├── Form/                 # Form builder blocks
│   ├── MediaBlock/           # Images/video
│   └── RenderBlocks.tsx      # Block renderer
│
├── heros/                    # Page hero components
│   ├── HighImpact/
│   ├── MediumImpact/
│   ├── LowImpact/
│   └── PostHero/
│
├── components/               # Reusable React components
│   ├── ui/                   # shadcn/ui components
│   ├── Card/
│   ├── Media/
│   ├── RichText/
│   └── ...
│
├── access/                   # Access control functions
│   ├── authenticated.ts
│   ├── authenticatedOrPublished.ts
│   └── anyone.ts
│
├── hooks/                    # Payload hooks
│   ├── revalidateRedirects.ts
│   └── populatePublishedAt.ts
│
├── fields/                   # Reusable field configs
│   ├── defaultLexical.ts     # Lexical editor config
│   ├── link.ts
│   └── linkGroup.ts
│
├── utilities/                # Helper functions
│   ├── getDocument.ts        # Fetch documents
│   ├── getGlobals.ts         # Fetch globals
│   ├── generateMeta.ts       # SEO metadata
│   └── ...
│
├── providers/                # React context providers
│   ├── Theme/                # Dark mode
│   └── HeaderTheme/
│
├── Header/                   # Global header config
├── Footer/                   # Global footer config
├── plugins/                  # Payload plugin configs
├── migrations/               # Database migrations
└── payload.config.ts         # Main Payload configuration
```

## Key Collections

| Collection | Purpose | Key Features |
|------------|---------|--------------|
| **Users** | Authentication | Auth-enabled, name field |
| **Pages** | CMS pages | Draft mode, layout builder, SEO, live preview |
| **Posts** | Blog content | Categories, authors, search integration |
| **Media** | File uploads | Multiple image sizes, focal point, alt text |
| **Categories** | Taxonomy | Nested docs support |

## Key Globals

| Global | Purpose |
|--------|---------|
| **Header** | Site navigation |
| **Footer** | Footer content and links |

## Configured Plugins

- **Redirects** - URL redirect management
- **Nested Docs** - Hierarchical categories
- **SEO** - Meta title/description/image
- **Form Builder** - Dynamic form creation
- **Search** - Full-text search on posts
- **Vercel Blob Storage** - File storage provider

## Development Workflow

### Adding a New Collection

1. Create collection config in `src/collections/`
2. Add to `collections` array in `payload.config.ts`
3. Run `pnpm generate:types` to update types
4. Create any necessary access control in `src/access/`
5. Add hooks in collection's `hooks/` folder if needed

### Adding a New Block

1. Create block folder in `src/blocks/`
2. Add block config (`config.ts`) and component (`Component.tsx`)
3. Add to the layout builder field in relevant collections
4. Run `pnpm generate:types`

### Creating Frontend Pages

1. Add route in `src/app/(frontend)/`
2. Use `getPayload()` to fetch data
3. Use existing components from `src/components/`

## Code Conventions

### TypeScript

- Strict mode enabled
- Always import types from generated `payload-types.ts`
- Use proper typing for Payload operations

```typescript
import type { Page, Post } from '@/payload-types'
```

### Access Control Patterns

```typescript
// Use existing patterns from src/access/
import { authenticated } from '@/access/authenticated'
import { authenticatedOrPublished } from '@/access/authenticatedOrPublished'
```

### Component Structure

- Server Components by default
- Client Components use `'use client'` directive
- UI components use shadcn/ui from `@/components/ui/`

### Styling

- TailwindCSS for styling
- CSS variables for theming
- Prose typography for rich text content

## Testing

### Integration Tests (Vitest)

- Location: `tests/int/`
- Pattern: `*.int.spec.ts`
- Uses Payload's local API directly

```bash
pnpm test:int
```

### E2E Tests (Playwright)

- Location: `tests/e2e/`
- Pattern: `*.e2e.spec.ts`
- Tests frontend functionality in browser

```bash
pnpm test:e2e
```

## Environment Variables

Required variables (see `.env.example`):

```bash
POSTGRES_URL=             # PostgreSQL connection string
PAYLOAD_SECRET=           # Payload encryption secret
NEXT_PUBLIC_SERVER_URL=   # Public site URL
CRON_SECRET=              # Scheduled jobs secret
PREVIEW_SECRET=           # Draft preview secret
```

## Database

- **Adapter**: Vercel Postgres (`@payloadcms/db-vercel-postgres`)
- **Migrations**: Located in `src/migrations/`
- **Run migrations**: `pnpm payload migrate`

## Deployment

### Vercel (Recommended)

- Configured with `vercel.json`
- Cron job for scheduled publishing
- Uses Vercel Blob for file storage

### Docker

- Multi-stage Dockerfile for optimized images
- `docker-compose.yml` for local PostgreSQL

## Important Files

| File | Purpose |
|------|---------|
| `src/payload.config.ts` | Main Payload configuration |
| `src/app/(frontend)/layout.tsx` | Frontend layout with providers |
| `src/fields/defaultLexical.ts` | Rich text editor configuration |
| `src/plugins/index.ts` | Centralized plugin configuration |
| `tailwind.config.mjs` | Tailwind configuration |
| `next.config.js` | Next.js configuration |

## Cache Revalidation

Content changes trigger on-demand revalidation via hooks:

- `src/collections/Pages/hooks/revalidatePage.ts`
- `src/collections/Posts/hooks/revalidatePost.ts`
- `src/Header/hooks/revalidateHeader.ts`
- `src/Footer/hooks/revalidateFooter.ts`

## Live Preview

Pages and Posts support live preview:

- Configure preview paths in `src/utilities/generatePreviewPath.ts`
- Uses `@payloadcms/live-preview-react`

## Additional Documentation

- **AGENTS.md** - Detailed Payload CMS development patterns and security rules
- **README.md** - Project setup and feature documentation

## Common Tasks

### Fetch Data in Server Components

```typescript
import { getPayload } from 'payload'
import config from '@payload-config'

const payload = await getPayload({ config })
const { docs } = await payload.find({ collection: 'posts' })
```

### Add Custom Fields

```typescript
// In collection config
fields: [
  {
    name: 'myField',
    type: 'text',
    required: true,
  },
]
```

### Create Access Control

```typescript
// src/access/myAccess.ts
import type { Access } from 'payload'

export const myAccess: Access = ({ req: { user } }) => {
  return Boolean(user)
}
```

## Security Reminders

1. **Local API bypasses access control by default** - Use `overrideAccess: false` when passing user
2. **Always pass `req` to nested operations in hooks** - Maintains transaction safety
3. **Use context flags to prevent infinite hook loops**

See `AGENTS.md` for comprehensive security patterns.
