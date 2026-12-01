# K10 Football — AI-Powered Football Network

![K10 Football — Football Club & Player Management Platform](docs/screenshots/cover.jpg)

K10 Football is a validated football network that connects **players, coaches, clubs, agents, and academies** through verified achievements and AI-powered matching. Every role gets its own dashboard, analytics, and tools — built with a modern, high-performance frontend stack.

🌐 **Live site:** https://k10-eta.vercel.app/

---

## 📊 Dashboards

### ⚽ Player Dashboard

<p><img src="docs/screenshots/player-dashboard.jpg" width="49%" /> <img src="docs/screenshots/player-analytics.jpg" width="49%" /></p>
<p><img src="docs/screenshots/player-game-reports.jpg" width="49%" /> <img src="docs/screenshots/player-my-cv.jpg" width="49%" /></p>

- Profile header with rating, tier, current club, and contract info
- Performance analytics: skill radar (Vision, Strength, Pace, Passing, Shooting, Dribbling) plus pass/shot/dribble accuracy
- **My CV** builder with profile completion tracking, PDF download, and share-to-agent
- Image & video galleries with views and likes
- Game reports with coach ratings, clubs interested, and quick stats (profile views, likes, reports)

### 🧑‍🏫 Coach Dashboard

<p><img src="docs/screenshots/coach-dashboard.jpg" width="49%" /> <img src="docs/screenshots/coach-analytics.jpg" width="49%" /></p>
<p><img src="docs/screenshots/coach-gallery.jpg" width="49%" /> <img src="docs/screenshots/coach-my-cv.jpg" width="49%" /></p>

- Individual Coach / Club Coach mode toggle
- Coach profile analysis radar (Tactics, Leadership, Communication, Adaptability, Discipline, Development)
- Tournament stats: wins, matches, clean sheets, losses
- CV with key accomplishments, major trophies, skills, and courses
- Pending game reports to create, clubs interested, and coaching quick stats

### 🏟️ Club Dashboard

<p><img src="docs/screenshots/club-dashboard.jpg" width="49%" /> <img src="docs/screenshots/club-scouting-board.jpg" width="49%" /></p>
<p><img src="docs/screenshots/club-cvs-library.jpg" width="49%" /> <img src="docs/screenshots/club-analytics.jpg" width="49%" /></p>

- Club overview with stat cards: players, coaches, liked CVs, profile shares
- Analytics: players & coaches monitored over time, position interest distribution
- Scouting board and CVs library for talent discovery
- Coaches & players roster tables with status tracking
- Recent activity feed (CV views, profile shares, scout views, roster updates) and built-in chat

### 🛡️ Admin Dashboard

<p><img src="docs/screenshots/admin-dashboard.jpg" width="49%" /> <img src="docs/screenshots/admin-players.jpg" width="49%" /></p>
<p><img src="docs/screenshots/admin-approvals.jpg" width="49%" /> <img src="docs/screenshots/admin-payments.jpg" width="49%" /></p>

- Platform overview: total users, monthly revenue, pending verifications, active subscriptions
- User management for players, coaches, academies, agents, and clubs
- Membership plans, membership grants, approvals, and payments
- Revenue overview and membership growth analytics
- Pending approvals queue and recent activity tracking

---

## 🚀 Features

- **Role-Based Dashboards** — tailored experiences for Players, Coaches, Clubs, Agents, Academies, and Admins
- **Verified Achievements** — a secure system to track and validate footballing milestones
- **AI-Powered Matching** — intelligent algorithms to connect talent with opportunities
- **Real-time Analytics** — interactive charts and data visualizations using Recharts
- **Advanced Data Management** — high-performance tables with filtering and sorting via TanStack Table
- **Responsive & Modern UI** — built with Radix UI primitives and Tailwind CSS 4
- **Dark/Light Mode** — full theme support with `next-themes`

## 🛠️ Tech Stack

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)

| Category | Technologies |
| --- | --- |
| **Framework** | [Next.js 16](https://nextjs.org/) (App Router), React 19 |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **Styling & UI** | [Tailwind CSS 4](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), [Lucide React](https://lucide.dev/) |
| **State & Data** | Redux Toolkit, RTK Query, [TanStack Table](https://tanstack.com/table/v8) |
| **Forms & Validation** | [React Hook Form](https://react-hook-form.com/), [Zod](https://zod.dev/) |
| **Charts & Motion** | [Recharts](https://recharts.org/), [@dnd-kit](https://dndkit.com/), `react-fast-marquee`, `tw-animate-css` |
| **Auth** | JWT, Role-Based Access Control (RBAC) |
| **Deployment** | Vercel |

## 📦 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (Latest LTS recommended)
- [pnpm](https://pnpm.io/) (Recommended package manager)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/pronoy656/K10-Football.git
   cd K10-Football
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Run the development server:
   ```bash
   pnpm dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 🏗️ Project Structure

- `src/app/`: Next.js App Router pages and layouts.
  - `(auth)/`: Authentication-related routes (Login, Reset Password, etc.).
  - `dashboard/`: Main application dashboards categorized by user roles.
- `src/components/`: Reusable UI components (Tables, Charts, Layouts).
- `src/hooks/`: Custom React hooks.
- `src/lib/`: Utility functions and library configurations.
- `src/providers/`: Context providers (AuthGuard, Theme, etc.).
- `src/assets/`: Local assets (Styles, Images).
- `public/`: Static assets (Icons, Favicons).

## 🙋 My Contribution

**Pronoy Pal** ([@pronoy656](https://github.com/pronoy656)) — Frontend Developer.
Built the role-based dashboards for every role (Player, Coach, Club, Agent, Academy, Admin)
and handled the frontend–backend REST API integration, including JWT authentication and
role-based access control.

> This is a team project. Original repository: https://github.com/mohammad-anar/ddi-frontend
> Live site: https://k10-eta.vercel.app/

## 🚀 Deployment

The project is optimized for deployment on [Vercel](https://vercel.com/):

```bash
pnpm build
```

## 📄 License

This project is private and proprietary.
