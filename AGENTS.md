# Agent Instructions

## 🚨 CRITICAL: Read Documentation Files First

**IT IS INCREDIBLY IMPORTANT TO ALWAYS READ THE RELEVANT INDIVIDUAL INSTRUCTIONS FILES WITHIN THE `/docs` DIRECTORY BEFORE GENERATING ANY CODE.**

This is **MANDATORY**, not optional. Every code generation task MUST begin by using the `view` tool to read the appropriate documentation file(s).

## Documentation Files Reference

This repository is a Next.js App Router link-shortener project. The following documentation files contain essential guidelines that **MUST** be read before working on related code:

- **[Authentication](./docs/authentication.md)** - **READ THIS FIRST** for any authentication, login, signup, protected routes, or Clerk-related work
- **[UI Components](./docs/ui-components.md)** - **READ THIS FIRST** for any UI component, button, form, input, dialog, or styling work

## Workflow Requirements

Before writing ANY code:

1. **IDENTIFY** which documentation file(s) apply to your task
2. **READ** the entire relevant file(s) using the `view` tool - do not skip this step
3. **UNDERSTAND** the patterns, conventions, and requirements documented
4. **THEN** generate code following those exact guidelines
5. **VERIFY** your code matches the documented approach

### Example Workflow

```
Task: "Add a login button"
❌ WRONG: Immediately generate a button component
✅ CORRECT:
  1. Use view tool to read ./docs/ui-components.md (UI component guidance)
  2. Use view tool to read ./docs/authentication.md (Clerk sign-in patterns)
  3. Generate code using shadcn/ui Button + Clerk sign-in modal pattern
  4. Verify code follows both documentation files
```

## Project baseline

- Next.js 16 App Router with React 19 and TypeScript in strict mode.
- PostgreSQL hosted by Neon, accessed through Drizzle ORM.
- Clerk provides authentication.
- Tailwind CSS 4 styles the UI; shared components live in `components/ui/`.
- Use the existing npm scripts: `npm run dev`, `npm run lint`, `npm run build`, and `npm run start`.

## Important Reminders

- ⚠️ **NO exceptions**: Every code task requires reading relevant docs first
- 📖 **Use the view tool**: Actually read the files, don't rely on memory or assumptions
- ✅ **Verify compliance**: Check that generated code matches documented patterns
- 🎯 **Stay focused**: Keep changes targeted, preserve existing behavior unless the task requires changes
- 🚫 **Don't assume**: Never assume a feature exists just because it's mentioned in marketing copy or examples

---

**REMEMBER: IF YOU'RE ABOUT TO WRITE CODE, ASK YOURSELF: "DID I READ THE RELEVANT DOCUMENTATION FILE(S) FIRST?"**