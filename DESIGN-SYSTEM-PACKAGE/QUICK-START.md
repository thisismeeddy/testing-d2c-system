# Quick Start Guide - Ken Design System

Get up and running in 5 minutes.

---

## ⚡ Installation

### 1. Install Dependencies

```bash
# Core dependencies
npm install @radix-ui/react-checkbox
npm install @radix-ui/react-dialog
npm install @radix-ui/react-dropdown-menu
npm install @radix-ui/react-label
npm install @radix-ui/react-popover
npm install @radix-ui/react-progress
npm install @radix-ui/react-radio-group
npm install @radix-ui/react-scroll-area
npm install @radix-ui/react-select
npm install @radix-ui/react-separator
npm install @radix-ui/react-slider
npm install @radix-ui/react-slot
npm install @radix-ui/react-switch
npm install @radix-ui/react-tabs
npm install @radix-ui/react-toast
npm install @radix-ui/react-toggle
npm install @radix-ui/react-tooltip
npm install @radix-ui/react-avatar
npm install @radix-ui/react-accordion
npm install @radix-ui/react-alert-dialog
npm install @radix-ui/react-collapsible
npm install @radix-ui/react-context-menu
npm install @radix-ui/react-navigation-menu
npm install @radix-ui/react-menubar

# Icon library
npm install lucide-react

# Utilities
npm install class-variance-authority clsx tailwind-merge

# Tailwind CSS v4 (if not installed)
npm install tailwindcss@next @tailwindcss/postcss@next
```

Or install all at once:

```bash
npm install @radix-ui/react-checkbox @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-label @radix-ui/react-popover @radix-ui/react-progress @radix-ui/react-radio-group @radix-ui/react-scroll-area @radix-ui/react-select @radix-ui/react-separator @radix-ui/react-slider @radix-ui/react-slot @radix-ui/react-switch @radix-ui/react-tabs @radix-ui/react-toast @radix-ui/react-toggle @radix-ui/react-tooltip @radix-ui/react-avatar @radix-ui/react-accordion @radix-ui/react-alert-dialog @radix-ui/react-collapsible @radix-ui/react-context-menu @radix-ui/react-navigation-menu @radix-ui/react-menubar lucide-react class-variance-authority clsx tailwind-merge
```

---

## 📁 File Structure

### Copy these files to your project:

```
your-project/
├── src/
│   ├── styles/
│   │   └── theme.css                    ← FROM PACKAGE
│   └── app/
│       └── components/
│           └── ui/                      ← ENTIRE FOLDER FROM PACKAGE
│               ├── button.tsx
│               ├── input.tsx
│               ├── switch.tsx
│               └── ... (all components)
```

---

## 🎨 Setup Theme

### Step 1: Import theme.css in your root

**In your `src/app/layout.tsx` or `src/app/App.tsx`:**

```tsx
import '@/styles/theme.css'
```

### Step 2: Configure Tailwind (if using v4)

**Create `postcss.config.js`:**

```js
export default {
  plugins: {
    '@tailwindcss/postcss': {},
  },
}
```

**Your `src/styles/theme.css` already includes:**
```css
@import "tailwindcss";
/* ... all token definitions ... */
```

---

## 🧪 Test Installation

Create a test component to verify everything works:

**`src/app/test-design-system.tsx`:**

```tsx
'use client'

import * as React from 'react'
import { Button } from './components/ui/button'
import { Input } from './components/ui/input'
import { Switch } from './components/ui/switch'
import { Checkbox } from './components/ui/checkbox'
import { Label } from './components/ui/label'

export default function TestDesignSystem() {
  const [isDark, setIsDark] = React.useState(false)
  const [checked, setChecked] = React.useState(false)

  return (
    <div className={isDark ? 'dark min-h-screen bg-background p-8' : 'min-h-screen bg-background p-8'}>
      <div className="max-w-2xl mx-auto space-y-6">
        <div className="flex items-center justify-between">
          <h1 className="text-2xl font-semibold">Ken Design System Test</h1>
          <div className="flex items-center gap-2">
            <Label htmlFor="mode">Dark Mode</Label>
            <Switch id="mode" checked={isDark} onCheckedChange={setIsDark} />
          </div>
        </div>

        <div className="space-y-4 rounded-lg border p-6">
          <h2>Buttons</h2>
          <div className="flex gap-3">
            <Button variant="cta">CTA Button</Button>
            <Button variant="outline">Outline</Button>
            <Button variant="ghost">Ghost</Button>
          </div>
        </div>

        <div className="space-y-4 rounded-lg border p-6">
          <h2>Form Components</h2>
          <div className="space-y-3">
            <div>
              <Label htmlFor="email">Email</Label>
              <Input id="email" type="email" placeholder="you@example.com" />
            </div>
            <div className="flex items-center gap-2">
              <Checkbox id="terms" checked={checked} onCheckedChange={setChecked} />
              <Label htmlFor="terms">Accept terms and conditions</Label>
            </div>
          </div>
        </div>

        <div className="text-sm text-muted-foreground">
          ✅ If you see styled components with proper colors, the system is working!
        </div>
      </div>
    </div>
  )
}
```

---

## 🌓 Light/Dark Mode Setup

### Method 1: Simple Class Toggle

```tsx
function App() {
  const [mode, setMode] = useState<'light' | 'dark'>('light')

  return (
    <div className={mode === 'dark' ? 'dark' : ''}>
      <button onClick={() => setMode(mode === 'light' ? 'dark' : 'light')}>
        Toggle Mode
      </button>
      {/* Your app */}
    </div>
  )
}
```

### Method 2: Using Switch Component

```tsx
import { Switch } from '@/app/components/ui/switch'
import { Label } from '@/app/components/ui/label'

function ThemeToggle() {
  const [isDark, setIsDark] = useState(false)

  React.useEffect(() => {
    document.documentElement.classList.toggle('dark', isDark)
  }, [isDark])

  return (
    <div className="flex items-center gap-2">
      <Label htmlFor="theme">Dark Mode</Label>
      <Switch id="theme" checked={isDark} onCheckedChange={setIsDark} />
    </div>
  )
}
```

---

## 📦 Component Import Paths

All components follow this pattern:

```tsx
import { Button } from '@/app/components/ui/button'
import { Input } from '@/app/components/ui/input'
import { Card, CardHeader, CardTitle, CardContent } from '@/app/components/ui/card'
import { AlertDialog, AlertDialogTrigger, AlertDialogContent } from '@/app/components/ui/alert-dialog'
```

**Note:** Adjust `@/` alias to match your tsconfig.json paths configuration.

---

## 🎯 Your First Component

Here's a complete form example:

```tsx
import { Button } from '@/app/components/ui/button'
import { Input } from '@/app/components/ui/input'
import { Label } from '@/app/components/ui/label'
import { Checkbox } from '@/app/components/ui/checkbox'
import { Card, CardHeader, CardTitle, CardContent } from '@/app/components/ui/card'

export function SignupForm() {
  return (
    <Card className="w-full max-w-md">
      <CardHeader>
        <CardTitle>Create Account</CardTitle>
      </CardHeader>
      <CardContent className="space-y-4">
        <div className="space-y-2">
          <Label htmlFor="name">Full Name</Label>
          <Input id="name" placeholder="John Doe" />
        </div>
        
        <div className="space-y-2">
          <Label htmlFor="email">Email</Label>
          <Input id="email" type="email" placeholder="john@example.com" />
        </div>
        
        <div className="space-y-2">
          <Label htmlFor="password">Password</Label>
          <Input id="password" type="password" placeholder="••••••••" />
        </div>
        
        <div className="flex items-center gap-2">
          <Checkbox id="terms" />
          <Label htmlFor="terms" className="text-sm">
            I agree to the terms and conditions
          </Label>
        </div>
        
        <Button variant="cta" className="w-full">
          Sign Up
        </Button>
      </CardContent>
    </Card>
  )
}
```

---

## ✅ Verification Checklist

- [ ] All dependencies installed
- [ ] theme.css copied to `src/styles/`
- [ ] All UI components copied to `src/app/components/ui/`
- [ ] theme.css imported in root layout/app
- [ ] Test component renders correctly
- [ ] Light/dark mode toggle works
- [ ] Colors change when toggling theme
- [ ] No console errors
- [ ] TypeScript compiles successfully

---

## 🐛 Common Issues

### Issue: "Module not found" errors
**Solution:** Check your tsconfig.json paths configuration:
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

### Issue: Colors not appearing
**Solution:** 
1. Verify theme.css is imported in your root component
2. Check browser dev tools → Elements → Computed styles for CSS variables

### Issue: Dark mode not working
**Solution:** 
1. Add `dark` class to root element
2. Verify `.dark` selectors exist in theme.css

### Issue: TypeScript errors
**Solution:** Ensure all @radix-ui packages are installed with correct versions

---

## 📚 Next Steps

1. ✅ **Read Guidelines.md** - Understand the design system rules
2. ✅ **Browse components/** - See all available components
3. ✅ **Check examples/** - View implementation patterns
4. ✅ **Build!** - Start creating with the design system

---

## 🎉 Success!

You're now ready to build with the Ken Design System.

**Need help?** Refer to:
- `Guidelines.md` for detailed rules
- Component files for API reference
- `examples/` for implementation patterns

---

**Last Updated:** January 5, 2026
