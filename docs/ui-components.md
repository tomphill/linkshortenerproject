# UI Components

## shadcn/ui Components

**CRITICAL**: ALL UI elements in this application MUST use shadcn/ui components. DO NOT create custom components.

### Rules

1. **Always use shadcn/ui** - Every UI element (buttons, forms, dialogs, cards, inputs, etc.) must be a shadcn/ui component
2. **No custom components** - Do not create custom React components for UI elements that shadcn/ui already provides
3. **Component location** - All shadcn/ui components live in `components/ui/`
4. **Installation** - Use `npx shadcn@latest add <component-name>` to add new components when needed

### Common Components

Import shadcn/ui components from `@/components/ui/`:

```typescript
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog"
```

### Before Creating Any UI Element

1. Check if shadcn/ui has a component for it
2. If the component exists in `components/ui/`, use it
3. If the component doesn't exist yet, install it via CLI first
4. Never build a custom alternative to an existing shadcn/ui component

### Examples

**✅ Correct**:
```typescript
<Button variant="outline" size="lg">Click me</Button>
```

**❌ Incorrect**:
```typescript
<button className="px-4 py-2 rounded-md">Click me</button>
```
