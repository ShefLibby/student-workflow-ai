# student-workflow-ai# StudyFlow

> Turn messy class notes into summaries, flashcards, quizzes, and cheat sheets in 10 seconds.

An AI-powered study assistant and task manager for college students. Built to cut the time between "I have a pile of notes" and "I'm actually studying."

**🔗 [Live Demo](https://your-vercel-url.vercel.app)** &nbsp;•&nbsp; **🎥 [Demo Video](https://your-loom-url)** &nbsp;•&nbsp; **💻 [Source](https://github.com/your-username/student-workflow-ai)**

![StudyFlow dashboard screenshot](./public/screenshots/dashboard.png)

---

## The problem

College students juggle assignments across 4–6 classes, each with its own deadlines, reading load, and study materials. The friction isn't a lack of tools — it's that nothing connects task management to actually *doing* the work. StudyFlow is a single workspace where you track what's due and generate the study materials you need to finish it.

## Features

### 🧠 AI Study Assistant
Paste raw notes from any class. Get back a structured study packet:
- 3–4 sentence summary
- Key concept list
- 8 flashcards (click to flip)
- 5-question multiple choice quiz with explanations
- One-page markdown cheat sheet

![Study Assistant screenshot](./public/screenshots/study-assistant.png)

### 📋 Task Management
Create, edit, and complete assignments. Each task has a title, due date, priority, and status. Row-level security in Supabase keeps each user's data isolated.

### ⚡ Smart Prioritization
A toggle that re-sorts your task list by a composite score of priority weight and days-until-due, so the highest-impact work surfaces first.

### 🔐 Authentication
Email + password auth via Supabase, with protected routes and per-user data scoping.

## Tech stack

| Layer | Tool |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Database | Supabase (Postgres) |
| Auth | Supabase Auth |
| AI | OpenAI API (gpt-4o-mini, JSON mode) |
| Hosting | Vercel |

## Architecture

```
┌─────────────┐      ┌──────────────┐      ┌──────────────┐
│   Next.js   │─────▶│   Supabase   │      │  OpenAI API  │
│  App Router │      │  Postgres +  │      │  gpt-4o-mini │
│             │      │     Auth     │      │   JSON mode  │
└──────┬──────┘      └──────────────┘      └──────▲───────┘
       │                                           │
       └───────────────────────────────────────────┘
              /api/study route (server-side)
```

The Study Assistant flow: client posts notes to `/api/study` → server calls OpenAI with a structured system prompt forcing JSON output → response is rendered in tabbed UI on the client. The API key never touches the browser.

## Database schema

```sql
create table tasks (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users not null,
  title text not null,
  due_date timestamptz,
  priority text check (priority in ('low','med','high')) default 'med',
  status text check (status in ('todo','doing','done')) default 'todo',
  created_at timestamptz default now()
);

alter table tasks enable row level security;
create policy "own tasks" on tasks for all using (auth.uid() = user_id);
```

## Local setup

```bash
git clone https://github.com/your-username/student-workflow-ai.git
cd student-workflow-ai
npm install
cp .env.example .env.local   # then fill in your keys
npm run dev
```

You'll need:
- A Supabase project (URL + anon key)
- An OpenAI API key with credits loaded
- Node 18+

Run the SQL above in your Supabase SQL editor before first use.

## Project structure

```
student-workflow-ai/
├── app/
│   ├── (auth)/          # sign in / sign up routes
│   ├── dashboard/       # task management
│   ├── study/           # AI study assistant
│   └── api/
│       └── study/       # OpenAI proxy route
├── components/
│   ├── ui/              # shadcn primitives
│   ├── tasks/           # task cards, forms
│   └── study/           # flashcard, quiz, cheat sheet
├── lib/
│   ├── supabase/        # client + server helpers
│   └── prompts.ts       # AI system prompts
└── public/screenshots/
```

## What I learned

- **Prompt engineering as a UI concern.** Forcing JSON mode with a strict schema was the difference between a flaky demo and a reliable feature. The system prompt is effectively part of the product spec.
- **Row-level security from day one.** Setting up RLS policies in Supabase before writing any queries meant I never had to retrofit authorization logic.
- **Server-side AI calls only.** Keeping the OpenAI key on the server side via Next.js route handlers — never the client — is a small architectural decision with big security implications.
- **Polish > scope.** I cut three planned features to make the one centerpiece feature feel finished. Recruiters notice depth, not breadth.

## Roadmap

- [ ] Canvas / LMS integration for auto-importing assignments
- [ ] Conversational tutor chatbot per class
- [ ] Voice note input
- [ ] Collaborative study groups
- [ ] Mobile app (React Native)
- [ ] Calendar sync (Google Calendar)

## License

MIT

---

Built by [Your Name](https://github.com/your-username) · [LinkedIn](https://linkedin.com/in/your-handle)
