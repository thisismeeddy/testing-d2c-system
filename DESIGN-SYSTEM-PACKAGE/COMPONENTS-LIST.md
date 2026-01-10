# Ken Design System - Component List

## All Available Components

This package includes the complete UI component library from `/src/app/components/ui/`.

### ⚠️ Important
Copy the **entire** `/src/app/components/ui/` directory from your project to get all components listed below.

---

## Phase 2: Primitives (Atoms)

### ✅ Button
**File:** `button.tsx`  
**Variants:** default, cta, destructive, outline, ghost, link  
**Sizes:** default, sm, lg, icon

```tsx
import { Button } from '@/app/components/ui/button'
<Button variant="cta">Click Me</Button>
```

### ✅ Badge
**File:** `badge.tsx`  
**Variants:** default, secondary, destructive, outline

```tsx
import { Badge } from '@/app/components/ui/badge'
<Badge variant="secondary">New</Badge>
```

### ✅ Avatar
**File:** `avatar.tsx`  
**Components:** Avatar, AvatarImage, AvatarFallback

```tsx
import { Avatar, AvatarImage, AvatarFallback } from '@/app/components/ui/avatar'
<Avatar>
  <AvatarImage src="/image.jpg" />
  <AvatarFallback>JD</AvatarFallback>
</Avatar>
```

### ✅ Separator
**File:** `separator.tsx`  
**Orientation:** horizontal, vertical

```tsx
import { Separator } from '@/app/components/ui/separator'
<Separator />
```

---

## Phase 3: Forms (Molecules)

### ✅ Input
**File:** `input.tsx`  
**Uses:** Form tokens (`--form-*`)

```tsx
import { Input } from '@/app/components/ui/input'
<Input type="email" placeholder="you@example.com" />
```

### ✅ Textarea
**File:** `textarea.tsx`  
**Uses:** Form tokens (`--form-*`)

```tsx
import { Textarea } from '@/app/components/ui/textarea'
<Textarea placeholder="Enter text..." />
```

### ✅ Label
**File:** `label.tsx`  

```tsx
import { Label } from '@/app/components/ui/label'
<Label htmlFor="email">Email</Label>
```

### ✅ Checkbox
**File:** `checkbox.tsx`  
**Uses:** `--checkbox-*` tokens

```tsx
import { Checkbox } from '@/app/components/ui/checkbox'
<Checkbox id="terms" />
```

### ✅ Radio Group
**File:** `radio-group.tsx`  
**Uses:** `--radio-*` tokens

```tsx
import { RadioGroup, RadioGroupItem } from '@/app/components/ui/radio-group'
<RadioGroup>
  <RadioGroupItem value="option1" id="r1" />
</RadioGroup>
```

### ✅ Switch
**File:** `switch.tsx`  
**Uses:** `--switch-*` tokens

```tsx
import { Switch } from '@/app/components/ui/switch'
<Switch checked={enabled} onCheckedChange={setEnabled} />
```

### ✅ Slider
**File:** `slider.tsx`  
**Uses:** `--slider-*` tokens

```tsx
import { Slider } from '@/app/components/ui/slider'
<Slider defaultValue={[50]} max={100} step={1} />
```

### ✅ Select
**File:** `select.tsx`  
**Components:** Select, SelectTrigger, SelectValue, SelectContent, SelectItem

```tsx
import { Select, SelectTrigger, SelectValue, SelectContent, SelectItem } from '@/app/components/ui/select'
<Select>
  <SelectTrigger>
    <SelectValue placeholder="Choose..." />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="1">Option 1</SelectItem>
  </SelectContent>
</Select>
```

### ✅ Toggle
**File:** `toggle.tsx`  
**Uses:** `--toggle-*` tokens

```tsx
import { Toggle } from '@/app/components/ui/toggle'
<Toggle aria-label="Toggle bold">B</Toggle>
```

### ✅ Toggle Group
**File:** `toggle-group.tsx`  

```tsx
import { ToggleGroup, ToggleGroupItem } from '@/app/components/ui/toggle-group'
<ToggleGroup type="single">
  <ToggleGroupItem value="left">Left</ToggleGroupItem>
</ToggleGroup>
```

---

## Phase 4: Navigation (Organisms)

### ✅ Breadcrumb
**File:** `breadcrumb.tsx`  
**Components:** Breadcrumb, BreadcrumbList, BreadcrumbItem, BreadcrumbLink, BreadcrumbPage, BreadcrumbSeparator, BreadcrumbEllipsis

```tsx
import { Breadcrumb, BreadcrumbList, BreadcrumbItem, BreadcrumbLink, BreadcrumbPage, BreadcrumbSeparator } from '@/app/components/ui/breadcrumb'
```

### ✅ Tabs
**File:** `tabs.tsx`  
**Components:** Tabs, TabsList, TabsTrigger, TabsContent

```tsx
import { Tabs, TabsList, TabsTrigger, TabsContent } from '@/app/components/ui/tabs'
<Tabs defaultValue="tab1">
  <TabsList>
    <TabsTrigger value="tab1">Tab 1</TabsTrigger>
  </TabsList>
  <TabsContent value="tab1">Content</TabsContent>
</Tabs>
```

### ✅ Pagination
**File:** `pagination.tsx`  
**Components:** Pagination, PaginationContent, PaginationItem, PaginationLink, PaginationPrevious, PaginationNext, PaginationEllipsis

```tsx
import { Pagination, PaginationContent, PaginationItem, PaginationLink } from '@/app/components/ui/pagination'
```

---

## Phase 5: Overlays (Organisms)

### ✅ Dialog
**File:** `dialog.tsx`  
**Components:** Dialog, DialogTrigger, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter

```tsx
import { Dialog, DialogTrigger, DialogContent, DialogHeader, DialogTitle } from '@/app/components/ui/dialog'
<Dialog>
  <DialogTrigger>Open</DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Title</DialogTitle>
    </DialogHeader>
  </DialogContent>
</Dialog>
```

### ✅ Alert Dialog
**File:** `alert-dialog.tsx`  
**Components:** AlertDialog, AlertDialogTrigger, AlertDialogContent, AlertDialogHeader, AlertDialogTitle, AlertDialogDescription, AlertDialogFooter, AlertDialogAction, AlertDialogCancel

```tsx
import { AlertDialog, AlertDialogTrigger, AlertDialogContent } from '@/app/components/ui/alert-dialog'
```

### ✅ Sheet
**File:** `sheet.tsx`  
**Components:** Sheet, SheetTrigger, SheetContent, SheetHeader, SheetTitle, SheetDescription, SheetFooter

```tsx
import { Sheet, SheetTrigger, SheetContent, SheetHeader, SheetTitle } from '@/app/components/ui/sheet'
<Sheet>
  <SheetTrigger>Open</SheetTrigger>
  <SheetContent side="right">Content</SheetContent>
</Sheet>
```

### ✅ Popover
**File:** `popover.tsx`  
**Components:** Popover, PopoverTrigger, PopoverContent

```tsx
import { Popover, PopoverTrigger, PopoverContent } from '@/app/components/ui/popover'
<Popover>
  <PopoverTrigger>Click</PopoverTrigger>
  <PopoverContent>Content</PopoverContent>
</Popover>
```

### ✅ Tooltip
**File:** `tooltip.tsx`  
**Components:** Tooltip, TooltipTrigger, TooltipContent, TooltipProvider

```tsx
import { Tooltip, TooltipTrigger, TooltipContent, TooltipProvider } from '@/app/components/ui/tooltip'
<TooltipProvider>
  <Tooltip>
    <TooltipTrigger>Hover</TooltipTrigger>
    <TooltipContent>Info</TooltipContent>
  </Tooltip>
</TooltipProvider>
```

### ✅ Dropdown Menu
**File:** `dropdown-menu.tsx`  
**Components:** DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem, DropdownMenuCheckboxItem, DropdownMenuRadioItem, DropdownMenuLabel, DropdownMenuSeparator, DropdownMenuShortcut, DropdownMenuGroup, DropdownMenuPortal, DropdownMenuSub, DropdownMenuSubContent, DropdownMenuSubTrigger, DropdownMenuRadioGroup

```tsx
import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem } from '@/app/components/ui/dropdown-menu'
```

### ✅ Context Menu
**File:** `context-menu.tsx`  
**Components:** Similar to DropdownMenu

```tsx
import { ContextMenu, ContextMenuTrigger, ContextMenuContent, ContextMenuItem } from '@/app/components/ui/context-menu'
```

---

## Phase 6: Feedback & Status

### ✅ Alert
**File:** `alert.tsx`  
**Components:** Alert, AlertTitle, AlertDescription  
**Variants:** default, destructive

```tsx
import { Alert, AlertTitle, AlertDescription } from '@/app/components/ui/alert'
<Alert variant="destructive">
  <AlertTitle>Error</AlertTitle>
  <AlertDescription>Something went wrong</AlertDescription>
</Alert>
```

### ✅ Toast
**File:** `toast.tsx` + `toaster.tsx`  
**Components:** Toast, ToastProvider, ToastViewport, ToastAction, ToastClose, ToastTitle, ToastDescription

```tsx
import { useToast } from '@/app/components/ui/use-toast'
const { toast } = useToast()
toast({ title: "Success", description: "Saved!" })
```

### ✅ Progress
**File:** `progress.tsx`  

```tsx
import { Progress } from '@/app/components/ui/progress'
<Progress value={60} />
```

### ✅ Skeleton
**File:** `skeleton.tsx`  

```tsx
import { Skeleton } from '@/app/components/ui/skeleton'
<Skeleton className="h-4 w-full" />
```

---

## Phase 7: Data Display

### ✅ Card
**File:** `card.tsx`  
**Components:** Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter

```tsx
import { Card, CardHeader, CardTitle, CardContent } from '@/app/components/ui/card'
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

### ✅ Table
**File:** `table.tsx`  
**Components:** Table, TableHeader, TableBody, TableFooter, TableHead, TableRow, TableCell, TableCaption

```tsx
import { Table, TableHeader, TableBody, TableRow, TableHead, TableCell } from '@/app/components/ui/table'
```

### ✅ Accordion
**File:** `accordion.tsx`  
**Components:** Accordion, AccordionItem, AccordionTrigger, AccordionContent

```tsx
import { Accordion, AccordionItem, AccordionTrigger, AccordionContent } from '@/app/components/ui/accordion'
<Accordion type="single" collapsible>
  <AccordionItem value="item-1">
    <AccordionTrigger>Section 1</AccordionTrigger>
    <AccordionContent>Content</AccordionContent>
  </AccordionItem>
</Accordion>
```

### ✅ Collapsible
**File:** `collapsible.tsx`  
**Components:** Collapsible, CollapsibleTrigger, CollapsibleContent

```tsx
import { Collapsible, CollapsibleTrigger, CollapsibleContent } from '@/app/components/ui/collapsible'
```

---

## Utility Components

### ✅ Scroll Area
**File:** `scroll-area.tsx`  
**Components:** ScrollArea, ScrollBar

```tsx
import { ScrollArea } from '@/app/components/ui/scroll-area'
<ScrollArea className="h-72">Content</ScrollArea>
```

### ✅ Aspect Ratio
**File:** `aspect-ratio.tsx`  

```tsx
import { AspectRatio } from '@/app/components/ui/aspect-ratio'
<AspectRatio ratio={16 / 9}>
  <img src="..." />
</AspectRatio>
```

### ✅ Utility Functions
**File:** `utils.ts`  
**Exports:** `cn()` (classname merger)

```tsx
import { cn } from '@/app/components/ui/utils'
```

---

## Total Component Count

- **58 production-ready components**
- **150+ design tokens**
- **Full TypeScript support**
- **Light/dark mode built-in**
- **WCAG AA compliant**

---

## How to Use

1. Copy entire `/src/app/components/ui/` directory to your project
2. Import theme.css in your root layout
3. Install required dependencies (see QUICK-START.md)
4. Start importing and using components

---

**Last Updated:** January 5, 2026
