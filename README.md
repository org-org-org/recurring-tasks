**English** | [简体中文](./README.zh-CN.md)

# Recurring Tasks

A zero-dependency, single-file web app for managing periodic recurring tasks with automatic cycle-based reset.

**No build tools. No server. No signup.** Just open `index.html` in your browser.

## Why This Exists

Most task/todo apps handle recurring tasks poorly:
- They create a **new instance** every repeat cycle, cluttering your list
- They can't express **"complete once within a date range"** (e.g., finish sometime Mon–Fri)
- They show **all future tasks**, not just what's relevant today

This app takes a different approach: tasks live in **cycles** (daily, weekly, biweekly, monthly), and you only need to complete them **once per cycle**. When the cycle ends, the task auto-resets. Simple.

## Features

### Flexible Repeat Types

| Type | How it works | Config |
|------|-------------|--------|
| Daily | Resets every day at midnight | — |
| Weekly | Complete once within a weekday range | Start/end day |
| Weekly (multi-period) | Multiple independent periods per week | Period list |
| Biweekly | Complete once every 14 days | Start date |
| Monthly | Complete once per month cycle | Day of month |
| One-time | Auto-deletes after deadline | Days remaining |

### Core Functionality

- **Group management** — Organize tasks into collapsible groups; create, rename, or delete groups
- **Smart filtering** — "Today only" mode (default) hides tasks not in their active period; toggle completed task visibility
- **Partial completion** — Three-state toggle: not done → partially done today → fully completed
- **Undo** — 5-second toast with one-click undo after completing a task
- **Progress bar** — Gradient progress bar for today's tasks (with special style at 100%)
- **Export/Import** — JSON backup and restore

### Visual Design

- **Frosted glass cards** — Semi-transparent cards with `backdrop-blur`, letting your custom wallpaper show through
- **Smooth animations** — Hover lift, group collapse transitions, modal scale-in, toast slide-in
- **Completion states** — Green tint for completed, orange border for partially done, orange ring for deadline-today
- **Sticky action bar** — Filters and progress bar stay visible while scrolling

## Getting Started

1. Download or clone this repo
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari)
3. Start adding tasks

That's it. Data is saved to `localStorage` automatically.

## Customization

### Background Image

Edit the CSS variable in `index.html`:

```css
:root {
    --bg-image: url('./your-image.png');
}
```

### Card Transparency

Adjust Tailwind opacity classes in the HTML:

- Task cards: search for `bg-white/60` — lower number = more transparent (range 0–100)
- Sticky bar: same pattern
- Blur intensity: `backdrop-blur-md` — options: `sm` / `md` / `lg` / `xl`

## Tech Stack

- **Vue 3** — Composition API, loaded via CDN
- **Tailwind CSS** — Loaded via CDN
- **Storage** — `localStorage` (no server needed)
- **Architecture** — Single HTML file (~1300 lines), zero build step

## Data Structure

```javascript
{
  tasks: [
    {
      id: 'unique-id',
      name: 'Task name',
      repeatType: 'daily' | 'weekly' | 'weekly-multi' | 'biweekly' | 'monthly' | 'once',
      // Weekly
      weekStart: 1-7,  // Mon=1, Sun=7
      weekEnd: 1-7,
      // Weekly multi-period
      periods: [{ start: 1, end: 3 }, { start: 4, end: 5 }],
      currentPeriodIndex: 0,
      // Monthly
      monthDay: 1-31,
      // Biweekly
      startDate: 'YYYY-MM-DD',
      // One-time
      days: number,
      deadline: 'YYYY-MM-DD',
      // Group
      group: 'Group name',
      // Partial completion
      allowPartialDone: boolean,
      todayPartialDone: boolean,
      todayPartialDoneDate: 'YYYY-MM-DD',
      // State
      completed: boolean,
      completedAt: ISO timestamp
    }
  ],
  lastChecked: 'YYYY-MM-DD'
}
```

## License

[MIT](./LICENSE)
