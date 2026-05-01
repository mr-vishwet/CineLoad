# CineLoad - Development Plan & Project Context

> **Status:** Active Development  
> **Last Updated:** 2026-05-02  
> **Version:** 0.1.0-alpha

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Design System](#design-system)
3. [Color Palette](#color-palette)
4. [Typography](#typography)
5. [Spacing System](#spacing-system)
6. [Border Radius](#border-radius)
7. [Elevation & Depth](#elevation--depth)
8. [Component Library](#component-library)
9. [Screen Inventory](#screen-inventory)
10. [Architecture & Tech Stack](#architecture--tech-stack)
11. [Development Phases](#development-phases)
12. [Current Progress Tracker](#current-progress-tracker)
13. [File Structure](#file-structure)
14. [API Integrations](#api-integrations)
15. [Performance Guidelines](#performance-guidelines)
16. [Accessibility](#accessibility)

---

## Project Overview

**CineLoad** is a premium movie & series downloader application with an immersive, cinematic UI. The brand personality is high-performance and theatrical, designed for cinephiles and media collectors who value high-fidelity visuals and a frictionless downloading experience.

### Target Audience
- Cinephiles and media collectors
- Users who value HD/4K content with lossless audio
- People who prefer a private screening room experience

### Core Features
- Search & browse movies/series via IMDb integration
- Quality selection (480p, 1080p, 4K UHD)
- Multi-language audio support
- Series season/episode selection with batch download
- Download format options (ZIP archive or organized folders)
- Real-time download progress tracking
- PlayIMDb embedded browser for streaming
- Settings & storage management

---

## Design System

### Brand & Style
- **Style:** High-Contrast / Modern with cinematic lean
- **Foundation:** "True Dark" with deep black (#0D0D0F) for infinite depth
- **Primary Accent:** Warm amber (#F5A623) mimicking cinema projector glow
- **Typography:** Sleek, high-contrast headlines with functional body copy
- **Atmosphere:** Theatrical, low-light optimized, premium

### Layout Model
- **Desktop:** Fixed grid, 1280px max-width container
- **Mobile:** Fluid grid with responsive breakpoints
- **Baseline Grid:** 4px for vertical rhythm
- **Margins:** 24px for breathing room
- **Gutters:** 20px between content blocks

---

## Color Palette

### Foundation Colors
| Token | Hex | Usage |
|-------|-----|-------|
| `background` / `surface-dim` | `#0D0D0F` | App background, true dark foundation |
| `surface` | `#131315` | Primary surface layer |
| `surface-container-lowest` | `#0e0e10` | WebView backgrounds, deepest layer |
| `surface-container-low` | `#1b1b1d` | Input fields, elevated surfaces |
| `surface-container` | `#1f1f21` | Cards, list items |
| `surface-container-high` | `#2a2a2c` | Active/hover card states |
| `surface-container-highest` | `#353437` | Maximum elevation surfaces |
| `surface-bright` | `#39393b` | Highlighted surface elements |

### Surface Tint (Amber Accent Family)
| Token | Hex | Usage |
|-------|-----|-------|
| `primary-container` | `#F5A623` | Primary buttons, active states, progress fills |
| `primary` | `#ffc880` | Secondary highlights, icons |
| `primary-fixed` | `#ffddb4` | Light amber backgrounds |
| `primary-fixed-dim` | `#ffb955` | Surface tint, dimmed primary |
| `on-primary` | `#452b00` | Text on primary backgrounds |
| `on-primary-container` | `#644000` | Text on primary container |
| `on-primary-fixed` | `#291800` | Text on primary fixed (used on amber buttons) |
| `on-primary-fixed-variant` | `#633f00` | Variant text on primary fixed |
| `inverse-primary` | `#835500` | Inverted primary for light themes |

### Neutral / Text Colors
| Token | Hex | Usage |
|-------|-----|-------|
| `on-surface` | `#e5e1e4` | Primary text, headings |
| `on-surface-variant` | `#d7c3ae` | Secondary text, metadata |
| `on-background` | `#e5e1e4` | Text on background |
| `inverse-surface` | `#e5e1e4` | Inverted surface (light mode) |
| `inverse-on-surface` | `#303032` | Text on inverted surface |

### Secondary Colors
| Token | Hex | Usage |
|-------|-----|-------|
| `secondary` | `#c6c6cb` | Secondary actions |
| `secondary-container` | `#45474b` | Secondary button backgrounds |
| `secondary-fixed` | `#e2e2e7` | Light secondary backgrounds |
| `secondary-fixed-dim` | `#c6c6cb` | Dimmed secondary |
| `on-secondary` | `#2e3034` | Text on secondary |
| `on-secondary-container` | `#b4b5ba` | Text on secondary container |
| `on-secondary-fixed` | `#1a1c1f` | Text on secondary fixed |
| `on-secondary-fixed-variant` | `#45474b` | Variant text on secondary fixed |

### Tertiary Colors (Blue Accent)
| Token | Hex | Usage |
|-------|-----|-------|
| `tertiary` | `#9bd9ff` | Info states, completion badges |
| `tertiary-container` | `#3ac2ff` | Bright blue accents |
| `tertiary-fixed` | `#c4e7ff` | Light tertiary backgrounds |
| `tertiary-fixed-dim` | `#7cd0ff` | Dimmed tertiary |
| `on-tertiary` | `#00344a` | Text on tertiary |
| `on-tertiary-container` | `#004d6a` | Text on tertiary container |
| `on-tertiary-fixed` | `#001e2c` | Text on tertiary fixed |
| `on-tertiary-fixed-variant` | `#004c69` | Variant text on tertiary fixed |

### Error Colors
| Token | Hex | Usage |
|-------|-----|-------|
| `error` | `#ffb4ab` | Error states, destructive actions |
| `error-container` | `#93000a` | Error backgrounds |
| `on-error` | `#690005` | Text on error |
| `on-error-container` | `#ffdad6` | Text on error container |

### Outline & Border Colors
| Token | Hex | Usage |
|-------|-----|-------|
| `outline` | `#9f8e7a` | Primary outline, borders |
| `outline-variant` | `#524534` | Secondary borders, dividers |

### Additional Reference Colors (Used in Figma Screens)
| Color | Hex | Usage |
|-------|-----|-------|
| `#1C1C1F` | Card surface, search bar background, bottom sheet background |
| `#8A8A9A` | Muted text, inactive icons, placeholder text |
| `#F0F0F5` | High-contrast white for primary info |
| `#141416` | Bottom nav background, settings card background |
| `#16161A` | Browser chrome bar background |

---

## Typography

### Heading Font: **Outfit** (Geometric, editorial, cinematic)

| Style | Size | Weight | Line Height | Letter Spacing | Usage |
|-------|------|--------|-------------|----------------|-------|
| `display-lg` | 48px | 700 | 1.1 | -0.02em | Hero headlines |
| `h1` | 32px | 600 | 1.2 | - | Section titles, movie titles |
| `h2` | 24px | 600 | 1.3 | - | Sub-sections, card titles |
| `h3` | 20px | 500 | 1.4 | - | Episode titles, list headers |

### Body Font: **Inter** (Functional, legible, data-focused)

| Style | Size | Weight | Line Height | Letter Spacing | Usage |
|-------|------|--------|-------------|----------------|-------|
| `body-lg` | 18px | 400 | 1.6 | - | Long-form descriptions |
| `body-md` | 16px | 400 | 1.5 | - | Default body text |
| `body-sm` | 14px | 400 | 1.5 | - | Metadata, secondary info |
| `label-md` | 12px | 600 | 1.2 | 0.05em | Labels, badges, chips |
| `label-sm` | 11px | 500 | 1.2 | - | Small labels, timestamps |

### Typography Rules
- Use tight letter spacing for large headlines (display-lg: -0.02em)
- Use slight tracking (0.05em) for uppercase labels at small scales
- Outfit for all headings and display text
- Inter for all UI elements, body copy, and data-heavy labels

---

## Spacing System

Based on a **4px baseline grid**:

| Token | Value | Usage |
|-------|-------|-------|
| `base` | 4px | Smallest unit, icon padding |
| `xs` | 8px | Tight spacing, chip gaps |
| `sm` | 12px | Related item spacing |
| `md` | 16px | Component internal padding |
| `gutter` | 20px | Grid gutters, between content blocks |
| `lg` | 24px | Section spacing, card padding |
| `margin` | 24px | Page margins |
| `xl` | 32px | Large section gaps, hero padding |

### Spacing Guidelines
- Related items (title + year): `xs` (8px)
- Component padding: `md` (16px) or `lg` (24px)
- Between sections: `xl` (32px)
- Page margins: `margin` (24px)

---

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `sm` | 0.25rem (4px) | Badges, small elements |
| `DEFAULT` | 0.5rem (8px) | Buttons, input fields |
| `md` | 0.75rem (12px) | Movie posters, content containers |
| `lg` | 1rem (16px) | Cards, bento grid items |
| `xl` | 1.5rem (24px) | Large containers, bottom sheets top |
| `full` | 9999px | Chips, pills, FABs, avatars |

### Shape Rules
- Movie posters & content containers: 12px (`card_radius`)
- Buttons: 8px (`button_radius`) for "clickable" precision
- Categories & metadata tags: 24px pill shape (`chip_radius`)
- Bottom sheets: 20px top radius
- FABs & avatars: Full circle

---

## Elevation & Depth

### Tonal Layering System
| Layer | Background | Usage |
|-------|------------|-------|
| Background | `#0D0D0F` | App base, infinite depth |
| Surface | `#131315` | Primary surface |
| Card | `#1f1f21` | Content cards |
| Elevated | `#2a2a2c` | Active/hover states |

### Shadow System
- **Soft Shadow:** `rgba(0,0,0,0.4)` with 12px blur, 4px Y offset
- **Card Hover:** Scale 1.02x + intensified shadow
- **Bottom Nav:** `0 -4px 20px rgba(0,0,0,0.5)` (upward shadow)
- **FAB Glow:** `0 0 25px rgba(245,166,35,0.4)` (amber glow)
- **Top App Bar:** `shadow-lg shadow-black/40`
- **Bottom Sheet:** `0 -8px 40px rgba(0,0,0,0.6)`

### Glass Effects
- **Modal Backdrop:** 10px backdrop blur, 60% opacity of `#0D0D0F`
- **Bottom Nav:** `backdrop-blur-md` with `rgba(20,20,22,0.95)`
- **Top App Bar:** `backdrop-blur-md` with `rgba(13,13,15,0.9)`

---

## Component Library

### Buttons
| Type | Background | Text | Border | Radius |
|------|-----------|------|--------|--------|
| Primary | `#F5A623` | Black (`#291800`) | None | 8px / 12px / full |
| Secondary | Transparent | `#F0F0F5` | `#8A8A9A` 1px | 8px / 12px |
| Ghost | `rgba(255,255,255,0.05)` | `#e5e1e4` | `rgba(255,255,255,0.1)` 1px | 8px |
| Icon Only | `rgba(255,255,255,0.05)` | `#F5A623` | None | full (circle) |

### Chips
- **Shape:** 24px pill radius (`rounded-full`)
- **Background:** `rgba(255,255,255,0.05)`
- **Border:** `rgba(255,255,255,0.1)` 1px
- **Active:** `#F5A623/10` background with `#F5A623` border & text
- **Font:** `label-md` (12px, 600, 0.05em tracking)

### Cards
- **Radius:** 12px standard, 16px for bento/featured
- **Background:** `#1f1f21` (surface-container)
- **Border:** `rgba(255,255,255,0.05)` 1px
- **Hover:** Border `#F5A623/30`, scale 1.02x
- **Overlay:** Gradient at bottom for text readability over images

### Input Fields
- **Background:** `#1C1C1F`
- **Border:** `#2A2A2E` 1.5px
- **Focus Border:** `#F5A623`
- **Radius:** 14px
- **Padding:** 16px horizontal, icon on left

### Progress Bars
- **Track:** `#141416` (surface) with `#353437` border
- **Fill:** Gradient `#F5A623` → `#FFD580` / `#ffc880`
- **Height:** 6px (1.5 in Tailwind rem)
- **Radius:** Full

### Lists / Dividers
- **Separator:** `rgba(255,255,255,0.05)` 1px
- **Hover:** `rgba(28,28,31,0.5)` background shift

### Bottom Navigation
- **Background:** `rgba(20,20,22,0.95)` with `backdrop-blur-md`
- **Border Top:** `rgba(255,255,255,0.05)` 1px
- **Shadow:** `0 -4px 20px rgba(0,0,0,0.5)`
- **Top Radius:** 16px (`rounded-t-xl`)
- **Height:** 80px (with pb-safe)
- **Active Icon:** `#F5A623` with `FILL: 1`
- **Inactive Icon:** `#8A8A9A` at 60% opacity
- **Label:** Outfit, 10px, medium, uppercase, wide tracking

### Top App Bar
- **Background:** `rgba(13,13,15,0.9)` with `backdrop-blur-md`
- **Border Bottom:** `rgba(28,28,31)` 1px
- **Height:** 64px (py-4 + content)
- **Logo:** Outfit, 20px, black, `#F5A623` text

### FAB (Floating Action Button)
- **Size:** 56px (14x14 in Tailwind)
- **Background:** `#F5A623`
- **Shadow:** `0 0 25px rgba(245,166,35,0.4)`
- **Radius:** Full
- **Badge:** Red circle, 24px, top-right corner

### Bottom Sheets
- **Top Radius:** 20px
- **Background:** `#1C1C1F`
- **Border Top:** `rgba(255,255,255,0.1)` 1px
- **Shadow:** `0 -8px 40px rgba(0,0,0,0.6)`
- **Handle:** 36px wide, 6px height, `rgba(255,255,255,0.2)`

### Quality Selection Cards
- **Layout:** 3-column grid
- **Default:** `#131315` background, `rgba(255,255,255,0.05)` border
- **Selected:** `#2a2a2c` background, `#F5A623` 2px border, amber glow
- **Badge:** `#F5A623` background, black text, "Best" label

### Toggle Switches
- **Size:** 44x24px (w-11 h-6)
- **On:** `#F5A623` background, white knob (translate-x-6)
- **Off:** `#353437` background, outline knob (translate-x-1)

---

## Screen Inventory

### 1. CineLoad Home (`cineload_home/`)
- **File:** `cineload_home.html`, `cineload_home.png`
- **Features:** Hero search bar, category chips, IMDb explore section, featured bento grid
- **Nav State:** Search active (amber)

### 2. IMDb Browser (`imdb_browser/`)
- **File:** `imdb_browser.html`, `imdb_browser.png`
- **Features:** Custom Chrome bar, WebView simulation, movie hero banner, poster overlay, metadata, cast bento grid
- **Tabs:** IMDb (active), PlayIMDb
- **FAB:** PlayIMDb button with amber glow

### 3. PlayIMDb Browser (`playimdb_browser/`)
- **File:** `playimdb_browser.html`, `playimdb_browser.png`
- **Features:** Browser chrome, video player overlay, related movies grid, scanning overlay with progress
- **FAB:** Download button with badge count (3)
- **Tabs:** PlayIMDb (active), WatchList

### 4. Movie Preview Sheet (`movie_preview_sheet/`)
- **File:** `movie_preview_sheet.html`, `movie_preview_sheet.png`
- **Features:** Bottom sheet modal, poster + metadata row, genre chips, action buttons (IMDb + Download)
- **Backdrop:** Blurred background overlay

### 5. Download Options (`download_options/`)
- **File:** `download_options.html`, `download_options.png`
- **Features:** Quality selection (480p/1080p/4K), language chips, server selection, download CTA
- **Best Badge:** On 1080p option

### 6. Series Selection (`series_selection/`)
- **File:** `series_selection.html`, `series_selection.png`
- **Features:** Poster + metadata header, quality dropdown, season tabs, episode list with thumbnails, select all, download stats
- **Stats:** Asymmetric 2:1 grid (strategy card + est. time)

### 7. Series Selection Format (`series_selection_format/`)
- **File:** `series_selection_format.html`, `series_selection_format.png`
- **Features:** Two-column layout, poster sidebar, season chips, episode list, format selection (ZIP vs folders)
- **Nav State:** Library active

### 8. Series Selection with Formats (`series_selection_with_formats/`)
- **File:** `series_selection_with_formats.html`, `series_selection_with_formats.png`
- **Features:** Combined series selection + format radio buttons, dynamic format label in CTA
- **JS:** `updateDownloadFormat()` function

### 9. Downloads Progress (`downloads_progress/`)
- **File:** `downloads_progress.html`, `downloads_progress.png`
- **Features:** Tab navigation (All/Downloading/Completed/Failed), download cards with progress bars, speed indicator, completed actions
- **Nav State:** Downloads active

### 10. Settings (`settings/`)
- **File:** `settings.html`, `settings.png`
- **Features:** User profile, download preferences (quality, location, auto-retry), storage bar, network toggle, sign out
- **Nav State:** Settings active (4-item nav)

---

## Architecture & Tech Stack

### Current Stack (Frontend Prototypes)
- **HTML5** with semantic structure
- **Tailwind CSS** (CDN) with custom config
- **Google Fonts:** Outfit + Inter
- **Material Symbols Outlined** for icons
- **Dark Mode:** Class-based (`dark` on `<html>`)

### Planned Production Stack
- **Frontend Framework:** [To be determined - React/Vue/Svelte/Tauri]
- **Desktop:** Tauri or Electron for cross-platform
- **Mobile:** React Native or Flutter (if needed)
- **State Management:** [To be determined]
- **Build Tool:** Vite
- **API Layer:** Fetch/Axios with TypeScript

### Design System Implementation
- Tailwind config extracted to shared config file
- CSS custom properties for all color tokens
- Component library with consistent props API
- Theme provider for dark/light mode switching

---

## Development Phases

### Phase 1: Foundation & Setup ✅
- [x] Design system documentation (DESIGN.md)
- [x] Figma screen exports (10 screens)
- [x] Color palette extraction
- [x] Typography scale definition
- [x] Spacing system definition
- [x] Component specifications
- [ ] Project scaffolding (framework selection, repo setup)
- [ ] Tailwind config extraction to shared config
- [ ] CSS custom properties for all tokens

### Phase 2: Core Components 🔄
- [ ] Button variants (Primary, Secondary, Ghost, Icon)
- [ ] Chip components (Category, Genre, Language, Quality)
- [ ] Card components (Movie, Episode, Download, Settings)
- [ ] Input fields with focus states
- [ ] Progress bars with gradient fill
- [ ] Toggle switches
- [ ] Bottom navigation (3-item and 4-item variants)
- [ ] Top app bar with logo
- [ ] Bottom sheet modal
- [ ] FAB with badge support
- [ ] Quality selection cards
- [ ] Tab navigation (horizontal)

### Phase 3: Screen Implementation 📋
- [ ] **CineLoad Home** - Search, categories, featured sections
- [ ] **IMDb Browser** - Chrome bar, WebView, movie details
- [ ] **PlayIMDb Browser** - Video player, related content, scanning overlay
- [ ] **Movie Preview Sheet** - Bottom sheet modal
- [ ] **Download Options** - Quality, language, server selection
- [ ] **Series Selection** - Seasons, episodes, batch selection
- [ ] **Series Selection Format** - Format options (ZIP/Folder)
- [ ] **Downloads Progress** - Tabs, progress cards, actions
- [ ] **Settings** - Profile, preferences, storage, network

### Phase 4: State Management & Routing 📋
- [ ] Navigation routing between screens
- [ ] Search state management
- [ ] Download queue state
- [ ] Series selection state (seasons, episodes, quality)
- [ ] Settings persistence
- [ ] Download progress tracking

### Phase 5: API Integration 📋
- [ ] IMDb API integration (search, metadata, ratings)
- [ ] Movie/series search functionality
- [ ] Download link resolution
- [ ] Server availability checking
- [ ] Multi-language audio detection
- [ ] Quality availability checking

### Phase 6: Download Engine 📋
- [ ] Download manager service
- [ ] Multi-threaded downloading
- [ ] Pause/resume functionality
- [ ] Retry logic with auto-retry toggle
- [ ] ZIP archive creation
- [ ] Organized folder structure creation
- [ ] Speed calculation & ETA estimation
- [ ] Storage management & cache clearing

### Phase 7: Polish & Performance 📋
- [ ] Animation system (transitions, micro-interactions)
- [ ] Loading states & skeleton screens
- [ ] Error handling & empty states
- [ ] Offline mode support
- [ ] Performance optimization (lazy loading, virtualization)
- [ ] Accessibility audit (WCAG 2.1 AA)
- [ ] Keyboard navigation
- [ ] Screen reader support

### Phase 8: Testing & Launch 📋
- [ ] Unit tests for components
- [ ] Integration tests for flows
- [ ] E2E testing for critical paths
- [ ] Cross-platform testing (Windows, macOS, Linux)
- [ ] Beta release & feedback collection
- [ ] Bug fixes & refinement
- [ ] Production launch

---

## Current Progress Tracker

### Completed ✅
1. Design system documentation in `cineload_cinematic/DESIGN.md`
2. All 10 Figma screens exported as HTML + PNG
3. Color palette fully extracted and documented
4. Typography scale defined with Outfit + Inter
5. Spacing system on 4px baseline grid
6. Border radius tokens defined
7. Elevation & depth system documented
8. Component specifications written

### In Progress 🔄
- Nothing currently active

### Next Up ⏭️
1. Project scaffolding and framework selection
2. Extract Tailwind config to shared configuration
3. Create CSS custom properties for all color tokens
4. Build base component library

### Blockers 🚧
- None currently

---

## File Structure

```
stitch_cineload_movie_downloader/
├── cineload_cinematic/
│   └── DESIGN.md                          # Design system documentation
├── cineload_home/
│   ├── cineload_home.html                 # Home screen HTML
│   └── cineload_home.png                  # Home screen screenshot
├── imdb_browser/
│   ├── imdb_browser.html                  # IMDb browser screen
│   └── imdb_browser.png
├── playimdb_browser/
│   ├── playimdb_browser.html              # PlayIMDb browser screen
│   └── playimdb_browser.png
├── movie_preview_sheet/
│   ├── movie_preview_sheet.html           # Preview bottom sheet
│   └── movie_preview_sheet.png
├── download_options/
│   ├── download_options.html              # Download quality options
│   └── download_options.png
├── series_selection/
│   ├── series_selection.html              # Series episode selection
│   └── series_selection.png
├── series_selection_format/
│   ├── series_selection_format.html       # Format selection screen
│   └── series_selection_format.png
├── series_selection_with_formats/
│   ├── series_selection_with_formats.html # Combined selection + formats
│   └── series_selection_with_formats.png
├── downloads_progress/
│   ├── downloads_progress.html            # Downloads progress screen
│   └── downloads_progress.png
├── settings/
│   ├── settings.html                      # Settings screen
│   └── settings.png
└── DEVELOPMENT_PLAN.md                    # This file
```

---

## API Integrations

### Planned APIs
| API | Purpose | Status |
|-----|---------|--------|
| OMDb API / TMDB API | Movie & series metadata, search, ratings | Not started |
| IMDb Scraper (via PlayIMDb) | Browsing & streaming integration | Not started |
| Download Source APIs | Resolving download links | Not started |
| Server Health Check | Available server detection | Not started |

### Data Models (Planned)
```typescript
interface Movie {
  id: string;
  title: string;
  year: number;
  rating: number;
  runtime: string;
  genres: string[];
  poster: string;
  backdrop: string;
  plot: string;
  director: string;
  writers: string[];
  cast: CastMember[];
  certification: string;
}

interface Series extends Movie {
  seasons: Season[];
  totalEpisodes: number;
}

interface Season {
  number: number;
  episodes: Episode[];
}

interface Episode {
  number: number;
  title: string;
  duration: string;
  size: string;
  rating?: number;
  thumbnail?: string;
  selected: boolean;
}

interface DownloadOption {
  quality: '480p' | '720p' | '1080p' | '4K';
  size: string;
  format: 'zip' | 'folder';
  languages: string[];
  servers: Server[];
}

interface DownloadTask {
  id: string;
  title: string;
  quality: string;
  language: string;
  totalSize: string;
  progress: number;
  speed: string;
  eta: string;
  status: 'downloading' | 'paused' | 'completed' | 'failed';
}
```

---

## Performance Guidelines

### Rendering
- Lazy load images with `loading="lazy"`
- Use `object-cover` for consistent image aspect ratios
- Implement virtual scrolling for long episode lists
- Debounce search input (300ms)

### Bundle Size
- Code split by route/screen
- Lazy load heavy components (WebView, video player)
- Tree-shake unused Tailwind utilities in production
- Optimize Material Symbols (subset to used icons only)

### Network
- Cache API responses with TTL
- Implement request deduplication
- Use progressive loading for images (blur placeholders)
- Batch download metadata requests

### Memory
- Clear WebView cache periodically
- Dispose of unused DOM nodes in SPAs
- Limit concurrent downloads to prevent memory pressure
- Implement download queue with max parallel limit

---

## Accessibility

### Color Contrast
- Primary text (`#e5e1e4` on `#0D0D0F`): WCAG AAA compliant
- Secondary text (`#d7c3ae` on `#0D0D0F`): WCAG AA compliant
- Amber accent (`#F5A623` on `#0D0D0F`): WCAG AA compliant
- Error states (`#ffb4ab` on `#0D0D0F`): WCAG AA compliant

### Keyboard Navigation
- All interactive elements must be focusable
- Visible focus indicators (amber outline)
- Logical tab order following visual layout
- Keyboard shortcuts for common actions

### Screen Readers
- Semantic HTML structure
- ARIA labels for icon-only buttons
- Live regions for download progress updates
- Descriptive alt text for all images

### Motion
- Respect `prefers-reduced-motion` media query
- Provide toggle for animations in settings
- Keep transitions under 300ms
- Avoid auto-playing video/audio

---

## Notes & Conventions

### Naming Conventions
- Files: `snake_case.html` matching parent folder name
- CSS classes: Tailwind utility classes, custom classes in `kebab-case`
- Components: `PascalCase` when framework is selected
- Variables: `camelCase` for JS, `kebab-case` for CSS custom properties

### Git Conventions
- Commits: Conventional Commits format (`feat:`, `fix:`, `docs:`, etc.)
- Branches: `feature/description`, `fix/description`, `release/x.x.x`
- PRs: Require review before merge, link to issues

### Code Quality
- ESLint for JavaScript/TypeScript linting
- Prettier for code formatting
- Stylelint for CSS consistency
- TypeScript strict mode when framework selected
