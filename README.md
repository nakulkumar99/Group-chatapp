<div align="center">

# 💬 Nakul Chat

**A real-time group chat application built with React, TypeScript & Supabase**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-nakul--chat.vercel.app-6366f1?style=for-the-badge&logo=vercel&logoColor=white)](https://nakul-chat.vercel.app/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[**→ View Live App**](https://nakul-chat.vercel.app/)

</div>

---

## ✨ Features

- 🔐 **Authentication** — Email/password & phone OTP sign-in with password reset
- 💬 **Real-time Messaging** — Instant group messages powered by Supabase Realtime
- 👥 **Group Management** — Create, join, and manage password-protected groups
- 😄 **Emoji Reactions** — React to messages with emoji pickers
- 📌 **Pinned Messages** — Pin important messages in any group
- 🎙️ **Voice Messages** — Record and send audio messages
- ✅ **Read Receipts** — See who has read each message
- 🟢 **Online Presence** — Live online/offline status indicators
- 🔍 **Message Search** — Search through chat history
- 🌙 **Dark / Light Mode** — Theme toggle with persistence
- 🖼️ **Avatar & Wallpaper** — Customise your profile and chat wallpapers
- 🛡️ **Admin Dashboard** — Full moderation panel (users, groups, audit logs, content reports)

---

## 🛠️ Tech Stack

| Layer            | Technology               |
| ---------------- | ------------------------ |
| Framework        | React 18 + Vite          |
| Language         | TypeScript 5             |
| Styling          | Tailwind CSS + shadcn/ui |
| Backend / DB     | Supabase (PostgreSQL)    |
| Realtime         | Supabase Realtime        |
| Auth             | Supabase Auth            |
| State / Fetching | TanStack Query v5        |
| Routing          | React Router v6          |
| Animations       | Framer Motion            |
| Forms            | React Hook Form + Zod    |
| Deployment       | Vercel                   |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) ≥ 18 or [Bun](https://bun.sh/)
- A [Supabase](https://supabase.com/) project

### Clone & Install

```bash
# 1. Clone the repository
git clone https://github.com/your-username/Group-chatapp-main.git

# 2. Enter the project directory
cd Group-chatapp-main

# 3. Install dependencies
npm install
# or with bun
bun install
```

### Environment Variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Run Locally

```bash
npm run dev
# or
bun dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

---

## 📁 Folder Structure

```
Group-chatapp-main/
├── api/
│   └── supabase-proxy.js          # Vercel serverless proxy
├── public/                        # Static assets
├── src/
│   ├── components/
│   │   ├── admin/                 # Admin dashboard panels
│   │   │   ├── AdminDashboard.tsx
│   │   │   ├── AdminSidebar.tsx
│   │   │   ├── AuditLogs.tsx
│   │   │   ├── BanUserModal.tsx
│   │   │   ├── ContentModeration.tsx
│   │   │   ├── GroupManagement.tsx
│   │   │   └── ...
│   │   ├── layout/                # Layout wrappers
│   │   ├── profile/               # Profile-related components
│   │   ├── ui/                    # shadcn/ui primitives
│   │   ├── ChatInput.tsx          # Message input with voice/emoji
│   │   ├── ChatSearchBar.tsx      # In-chat search
│   │   ├── CreateGroupModal.tsx   # Create new group dialog
│   │   ├── EmojiReactionPicker.tsx
│   │   ├── GroupCard.tsx          # Group list item
│   │   ├── MessageBubble.tsx      # Individual message display
│   │   ├── PinnedMessagesBar.tsx
│   │   ├── ReadReceiptAvatars.tsx
│   │   ├── ScrollToBottomButton.tsx
│   │   └── VoiceRecorder.tsx
│   ├── hooks/                     # Custom React hooks
│   │   ├── useAuth.tsx
│   │   ├── useGroups.ts
│   │   ├── useMessages.ts
│   │   ├── usePresence.ts
│   │   ├── useReactions.ts
│   │   ├── useReadReceipts.ts
│   │   ├── useVoiceRecorder.ts
│   │   └── ...
│   ├── integrations/
│   │   └── supabase/              # Supabase client & generated types
│   ├── lib/
│   │   ├── utils.ts
│   │   ├── validations.ts
│   │   └── searchMessages.ts
│   ├── pages/
│   │   ├── Auth.tsx               # Login / sign-up page
│   │   ├── Index.tsx              # Group listing (home)
│   │   ├── ChatRoom.tsx           # Active chat view
│   │   ├── Profile.tsx            # User profile settings
│   │   ├── Admin.tsx              # Admin panel entry
│   │   └── NotFound.tsx
│   ├── App.tsx                    # Router & providers
│   └── main.tsx                   # App entry point
├── supabase/
│   ├── config.toml                # Supabase local config
│   └── migrations/                # SQL migration files
├── .env                           # Environment variables (not committed)
├── index.html
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── vite.config.ts
```

---

## 🗄️ Database

The app uses Supabase with the following core tables:

- `profiles` — User profiles and avatar URLs
- `groups` — Chat groups with optional passwords
- `group_members` — Group membership records
- `messages` — Chat messages (text, image, audio)
- `message_reactions` — Emoji reactions per message
- `pinned_messages` — Pinned message references
- `read_receipts` — Per-user read tracking
- `audit_logs` — Admin activity history
- `content_reports` — Flagged content queue

Schema migrations live in [`supabase/migrations/`](./supabase/migrations/).

---

## 📜 Scripts

| Command              | Description                          |
| -------------------- | ------------------------------------ |
| `npm run dev`        | Start dev server at `localhost:5173` |
| `npm run build`      | Production build to `dist/`          |
| `npm run preview`    | Preview the production build         |
| `npm run lint`       | Run ESLint                           |
| `npm run test`       | Run Vitest unit tests                |
| `npm run test:watch` | Run tests in watch mode              |

---

## 🌐 Deployment

The app is deployed on **Vercel** with a serverless proxy for Supabase requests.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/Group-chatapp-main)

Set the environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in your Vercel project settings.

---

<div align="center">

Made with ❤️ · [Live App →](https://nakul-chat.vercel.app/)

</div>
