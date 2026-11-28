# Authentication

## Overview

All authentication in this application is handled exclusively by **Clerk**. No other authentication methods should be implemented or used.

## Protected Routes

- `/dashboard` is a protected route requiring user authentication
- Users must be logged in to access the dashboard
- Unauthenticated users attempting to access `/dashboard` should be redirected to sign in

## Redirection Rules

- If a logged-in user visits the homepage (`/`), redirect them to `/dashboard`
- If an unauthenticated user tries to access `/dashboard`, redirect them to sign in

## Sign-In / Sign-Up Behavior

- Both sign-in and sign-up flows must launch as **modals**
- Do not create separate dedicated sign-in or sign-up pages
- Use Clerk's modal components for authentication flows

## Implementation Guidelines

- Use Clerk's React components and hooks (`useAuth()`, `useUser()`, `<SignIn />`, `<SignUp />`, etc.)
- Leverage Clerk's middleware for route protection in Next.js App Router
- Never implement custom authentication logic or store passwords/tokens manually
