# Shadcn Base Template

A pre-configured base template for React + TypeScript + Vite projects with shadcn/ui components, Supabase integration, and theme configuration.

## Features

- React 19 + TypeScript + Vite
- Tailwind CSS 4 with pre-configured theme
- shadcn/ui components (all components included)
- Supabase authentication & database integration
- React Router DOM for routing
- TanStack Query for data fetching
- Protected routes with authentication
- Sidebar navigation with collapsible groups
- Dark mode support with next-themes
- Form handling with react-hook-form + Zod validation

## Getting Started

1. Clone this template
2. Install dependencies: `npm install` or `bun install`
3. Create a `.env` file with your Supabase credentials:
   ```
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```
4. Run the development server: `npm run dev` (runs on port 7001)

## Project Structure

- `/src/components/ui` - shadcn/ui components
- `/src/components/sidebar` - Sidebar navigation components
- `/src/contexts` - React contexts (Auth, Sidebar)
- `/src/pages` - Page components
- `/src/lib` - Utility functions and Supabase client

## Scripts

- `npm run dev` - Start development server on port 7001
- `npm run build` - Build for production
- `npm run preview` - Preview production build on port 7001
- `npm run lint` - Run ESLint
