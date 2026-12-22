# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Rules

- Must not use `--update-snapshots` with Playwright e2e. User handle verify & update visual change if needed.
- Must not modify eslint.config.js and disable lint rules

- Must check UI screenshot & behaviour after any changes with Playwright MCP tool. The check should cover mobile/tablet/destop breakpoints. Should fix and improve iteration toop you find problem & less quality stuff.

## Project Overview

Coffee Timer is a simple, relaxing timer application built with Next.js 16 App Router, featuring web push notifications, customizable sound presets, and bilingual support (English/Japanese). The app uses a modern tech stack with TypeScript, Tailwind CSS 4, and Zustand for state management.

## Essential Commands

### Development

```bash
# Start development server (runs on port 3009)
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start

# Lint code
pnpm lint
```

### Testing

```bash
# Run accessibility tests with Playwright
pnpm test:a11y

# Run accessibility tests with UI mode
pnpm test:a11y:ui
```

## Architecture Overview

### State Management (Zustand + localStorage)

The app uses **three separate Zustand stores** with localStorage persistence:

1. **timerStore** (`lib/stores/timerStore.ts`)

   - Core timer logic: `timeRemaining`, `initialTime`, `isRunning`, `isPaused`
   - Actions: `setTime()`, `start()`, `pause()`, `reset()`, `tick()`
   - Persisted to `timer-storage` in localStorage

2. **settingsStore** (`lib/stores/settingsStore.ts`)

   - User preferences: `soundPreset`, `volume`
   - Actions: `setSoundPreset()`, `setVolume()`
   - Persisted to `settings-storage` in localStorage

3. **notificationStore** (`lib/stores/notificationStore.ts`)
   - Notification state: `permission`, `isEnabled`
   - Service Worker registration status
   - Actions: `setPermission()`, `setEnabled()`, `setServiceWorkerReady()`
   - Persisted to `notification-storage` in localStorage

### Internationalization (next-intl)

- **Routing**: App Router with `[locale]` dynamic segment (`/en/`, `/ja/`)
- **Middleware**: `middleware.ts` handles locale routing and redirects
- **Configuration**:
  - `i18n/routing.ts` - Locale definitions
  - `i18n/request.ts` - Server-side i18n setup
  - `messages/en.json` and `messages/ja.json` - Translation files
- **Components**: Use `useTranslations()` hook for client components
- **Static Generation**: Both locales are pre-rendered at build time

### Audio System

- **Manager**: `lib/audio/audioManager.ts` - Singleton instance
- **Sound Files**: Located in `public/sounds/` (gentle-bell.mp3, chime.mp3, etc.)
- **Presets**: 'gentle-bell', 'chime', 'soft-alarm', 'digital-beep', 'none'
- **Usage**: `audioManager.play(preset, volume)` and `audioManager.stop()`

### Notification System

- **Manager**: `lib/notifications/notificationManager.ts`
- **Service Worker**: Expected at `/sw.js` in public directory (handles background notifications)
- **Key Functions**:
  - `isNotificationSupported()` - Browser capability check
  - `requestNotificationPermission()` - Permission flow
  - `registerServiceWorker()` - SW registration
  - `showNotification(options)` - Display notifications via SW
- **Components**:
  - `ServiceWorkerRegistration.tsx` - Registers SW on mount
  - `NotificationTest.tsx` - Test notification functionality

### PWA Configuration

- **Manifest**: `app/manifest.ts` - Dynamic manifest generation
- **Icons**: Multiple sizes in `public/` (192x192, 512x512, maskable variants)
- **Features**:
  - App shortcuts (Start Timer, Settings)
  - Share target integration
  - Screenshots for app stores
  - Standalone display mode

## Component Structure

### Timer Components (`components/timer/`)

- **TimerDisplay.tsx** - Circular SVG progress ring with color-coded states
  - Green (#10B981): running
  - Amber (#FBBF24): paused
  - Red: completed
  - Gray: idle
- **TimerControls.tsx** - Start/Pause/Reset buttons
- **TimeInput.tsx** - Minutes and seconds input fields

### Settings Components (`components/settings/`)

- **SettingsPanel.tsx** - Radix UI Dialog modal
- **SoundSelector.tsx** - Radix UI Select for sound presets with preview
- **VolumeControl.tsx** - Radix UI Slider (0-100)
- **NotificationToggle.tsx** - Permission request and enable/disable

### Notification Components (`components/notifications/`)

- **ServiceWorkerRegistration.tsx** - Auto-registers SW on app load
- **NotificationTest.tsx** - Test button to verify notification functionality

### Other Components

- **LanguageToggle.tsx** - EN/JA locale switcher using next-intl navigation

## Styling System

### Tailwind CSS 4

- **Config**: `tailwind.config.ts` with custom color palette
- **CSS Variables**: Defined in `app/globals.css`
  - `--color-bg-primary`: #F9FAFB (light gray)
  - `--color-primary-green`: #10B981 (main action color)
  - `--color-accent-amber`: #FBBF24 (pause state)
- **Design Principles**:
  - Soft shadows for depth
  - Rounded corners (rounded-lg, rounded-full)
  - Smooth transitions
  - Focus rings for accessibility

### Animation

- **Framer Motion**: Used for smooth transitions and pulse effects
- **Key Patterns**:
  - Pulse animation during timer countdown
  - Fade in/out for modals
  - Scale animations for buttons

## Important Patterns

### Client vs Server Components

- Timer, settings, and notification components are client components (`'use client'`)
- Layout and page components use server components where possible
- i18n works with both server and client components via next-intl

### Timer Tick Pattern

- Timer uses `useEffect` with `setInterval` for countdown
- Calls `timerStore.tick()` every second when `isRunning`
- Auto-stops at zero and triggers notification + sound

### Notification Permission Flow

1. User enables notifications in settings
2. Request browser permission via `requestNotificationPermission()`
3. Register Service Worker if not already registered
4. When timer completes, call `showNotification()` which posts message to SW
5. SW shows notification even if page is in background/closed

### Sound Playback Pattern

- Check if preset is 'none' before playing
- Stop any currently playing audio before starting new
- Apply volume normalization (0-100 → 0.0-1.0)

## Development Notes

### Port Configuration

- Development server runs on **port 3009** (not 3000)
- Configured in `package.json`: `"dev": "next dev --port 3009"`
- Playwright also configured for port 3009

### TypeScript Paths

- `@/*` alias maps to project root (configured in `tsconfig.json`)
- Use for imports: `import { useTimerStore } from '@/lib/stores/timerStore'`

### Accessibility Testing

- Uses Playwright with @axe-core/playwright
- Test file: `tests/accessibility.spec.ts`
- Tests WCAG 2.1 AA compliance
- Run with `pnpm test:a11y`

### Build Optimization

- Static Site Generation (SSG) for both locales
- Middleware handles locale routing efficiently
- Optimized bundle splitting with Next.js 15

## Common Tasks

### Adding a New Locale

1. Add locale to `i18n/routing.ts` locales array
2. Create `messages/{locale}.json` with translations
3. Update build configuration if needed (SSG should handle automatically)

### Adding a New Sound Preset

1. Add `.mp3` file to `public/sounds/`
2. Add preset name to `SoundPreset` type in `lib/stores/settingsStore.ts`
3. Add translation keys to `messages/en.json` and `messages/ja.json`
4. Sound will automatically appear in selector

### Modifying Timer Colors

1. Update CSS variables in `app/globals.css`
2. Or modify color values in `components/timer/TimerDisplay.tsx`
3. Maintain accessibility contrast ratios

### Testing Notifications

1. Use NotificationTest component in settings
2. Ensure HTTPS or localhost (required for notifications)
3. Check browser console for Service Worker logs
4. Verify SW is registered in DevTools → Application → Service Workers

## Known Limitations

- Notifications require HTTPS in production (or localhost for development)
- Service Worker must be registered before notifications work
- Audio playback requires user interaction on some browsers
- localStorage persistence means state survives page reloads but not browser data clearing

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
