# Lunaris - ADHD Medication Tracking App

Build a complete mobile-first React web app called **Lunaris** (also referred to as MedLedger in the disclaimer). It is a personal medication tracking tool for ADHD medications. The app runs at 390px width (iPhone viewport), uses React 19 + TypeScript + Vite 6 + Tailwind CSS v4 + React Router v7 + lucide-react icons.

---

## Tech Stack & Setup

- **Framework**: React 19, TypeScript, Vite 6
- **Styling**: Tailwind CSS v4 (using `@import "tailwindcss"` and `@theme` blocks)
- **Icons**: `lucide-react` (all icons come from here)
- **Routing**: `react-router-dom` v7
- **Fonts**: Geist (body), Geist Mono (monospace data), JetBrains Mono (buttons/primary UI) - loaded via Google Fonts in index.html

---

## Design System / Theme Tokens

The app supports **Light mode** and **Dark mode**. Define all colors as CSS custom properties inside a Tailwind `@theme` block in `src/index.css`.

### Light Mode Colors (default)
```
background: #F2F3F0
foreground: #111111
card: #FFFFFF
card-foreground: #111111
primary: #FF8400 (orange - the default accent color)
primary-foreground: #111111
secondary: #E7E8E5
secondary-foreground: #111111
muted: #F2F3F0
muted-foreground: #666666
border: #CBCCC9
destructive: #D93C15
success: #DFE6E1
success-foreground: #004D1A
warning: #E9E3D8
warning-foreground: #804200
error: #E5DCDA
error-foreground: #8C1C00
info: #DFDFE6
info-foreground: #000066
partial: #FFD4A8 (light orange, used for partial compliance in calendar)
```

### Dark Mode Colors
```
background: #111111
foreground: #FFFFFF
card: #1A1A1A
card-foreground: #FFFFFF
primary: #FF8400 (stays the same)
primary-foreground: #111111
secondary: #2E2E2E
secondary-foreground: #FFFFFF
muted: #2E2E2E
muted-foreground: #B8B9B6
border: #2E2E2E
destructive: #FF5C33
```

### Accent Color Themes
The app supports swappable accent colors. The default is **Orange (#FF8400)**. Additional themes:
- **Teal**: primary becomes #38BDF8, background #F0F9FF
- **Purple**: primary becomes #A855F7, background #FAF5FF
- **Green**: primary becomes #22C55E, background #F0FDF4
- **Red**, **Blue**, **Coral**, **Pink**, **Grey**, **Indigo** (shown as swatches in Appearance settings)

### Font Families
```
--font-family-primary: "JetBrains Mono", monospace (buttons, UI labels)
--font-family-secondary: "Geist", sans-serif (body text, headings)
--font-family-mono: "Geist Mono", monospace (timestamps, data values)
```

### Border Radius
```
--radius-m: 16px (cards, containers)
--radius-pill: 999px (buttons, badges, inputs)
```

---

## Shared Components

### StatusBar
A phone-style status bar at the top of every screen:
- Left: time string (e.g. "9:41") in Inter font, 16px, semibold
- Right: signal, wifi, battery-full icons from lucide-react, 16px, gap 6px
- Height: 62px, horizontal padding 20-24px

### BottomNav (Tab Bar)
A pill-shaped bottom tab bar present on main screens (Home, Log, Calendar, Insights, Settings):
- Container: white card, rounded-[36px], height 62px, border, shadow, padding 4px
- 5 tabs: HOME (house), LOG (pill), CALENDAR (calendar), INSIGHTS (chart-no-axes-column), SETTINGS (settings)
- Active tab: orange (#FF8400) background fill with rounded-[26px], text and icon in foreground color
- Inactive tab: muted-foreground color text and icon
- Tab labels: 10px, font-semibold, tracking 0.5px, Geist font
- Outer container: padding top 12px, sides 21px, bottom 21px

### Toggle Switch
Custom toggle used in Settings and Log screens:
- Width 40px, height 24px, rounded-full
- Off: secondary background (#E7E8E5)
- On: primary background (#FF8400)
- Knob: 20x20px white circle with shadow, slides between left 2px and right 18px

---

## Screens (Routes)

### 1. Home Dashboard (`/`)
**Layout**: StatusBar > scrollable content > BottomNav (HOME active)

**Greeting Section**:
- Row: greeting text (left) + streak badge (right)
- Greeting: "Good Morning, Alex" with waving hand emoji, 22px bold Geist + subtitle "Tuesday, May 26" 14px muted
- Streak badge: pill-shaped (#FF8400 bg), flame icon + "12 days" in Geist Mono 12px semibold

**Schedule Header**:
- Row: "Today's Schedule" (18px semibold) + "3 medications" (13px muted)

**Medication Cards** (3 cards in vertical stack, gap 12px):
Each card: white bg, rounded-16px, border, shadow-sm, padding 16px, horizontal layout
- Left: medication name (bold 16px Geist) + time (monospace 14px Geist Mono)
- Right: status pill badge with icon + label
  - Taken: green bg (#DFE6E1), green text (#004D1A), check icon
  - Pending: amber bg (#E9E3D8), amber text (#804200), clock-3 icon
  - Missed: red bg (#E5DCDA), red text (#8C1C00), x icon

**Sample data**:
- Adderall XR 20mg, 8:00 AM, Taken
- Ritalin 10mg, 2:00 PM, Pending
- Concerta 36mg, 9:00 PM, Missed

**Log Medication Button**:
- Full-width, height 48px, orange bg, rounded-full (999px)
- Plus icon + "Log Medication" in JetBrains Mono 14px medium

---

### 2. Medication Reminder (`/reminder`)
**Layout**: StatusBar > centered content (no BottomNav)

Full-screen reminder notification view:
- Alert badge at top: bell icon + "Medication Reminder" in amber/warning colors, pill-shaped
- Large orange circle (96px) with pill icon (40px) centered
- Title: "Time to take your medication" 22px bold, centered, text wraps
- Subtitle: "Don't forget -- consistency is key" 14px muted, centered
- Med card: white bg, rounded-16px, border, shadow, padding 24px, centered layout
  - "Ritalin 10mg" 20px bold
  - "1 tablet - Oral" 14px muted
  - Time badge: secondary bg pill, clock-3 icon + "Scheduled for 2:00 PM" Geist Mono
- Two buttons stacked (gap 12px):
  - "Log Now": orange bg, full-width, 48px tall, pill-shaped
  - "Snooze 10 min": secondary bg (#E7E8E5), full-width, 48px tall, pill-shaped
- Both buttons use JetBrains Mono font

**Alternative reminder variant** (shown lower in design): simpler layout with larger text
- Soft orange circle (#FFF3E0) with pill icon in orange
- "Ritalin" in 32px bold, "10mg" in 22px muted
- alarm-clock icon + "Scheduled: 2:00 PM"

---

### 3. Log Medication (`/log`)
**Layout**: StatusBar > NavBar (back arrow + "Log Medication") > scrollable content (no BottomNav)

**Nav Bar**: arrow-left icon + "Log Medication" title, 18px semibold, gap 12px, height 48px

**Med Header Row**:
- Left: "Ritalin 10mg" 17px bold + "1 tablet - Oral" 13px muted
- Right: time badge (secondary bg pill) clock-3 icon + "2:03 PM" Geist Mono

**Photo Section**:
- Full-width container, height 140px, white bg, rounded-16px, border
- camera icon (32px muted) + "Take photo of medication" text centered

**Questions Card**:
- White bg, rounded-16px, border, shadow, overflow hidden
- List of yes/no toggle questions separated by 1px border dividers:
  1. "Did you eat before taking?"
  2. "Did you take your full dose?"
  3. "Did you drink water with it?"
  4. "Were you at home?"
  5. "Taking early or late?"
- Each row: 14px text left, toggle switch right, padding 14px horizontal 16px

**Confirm Log Button**:
- Full-width, 48px, orange bg, pill-shaped, "Confirm Log" JetBrains Mono

---

### 4. Add Medication (`/add`)
**Layout**: StatusBar > NavBar (back arrow + "Add Medication") > scrollable form (no BottomNav)

**Form Fields** (vertical stack, gap ~16-20px):

1. **Medication Name**: label "Medication Name" + text input (pill-shaped, muted bg, border, placeholder "e.g. Adderall XR")
2. **Dose + Unit Row**: side-by-side
   - Dose input (flex-1, placeholder "e.g. 20")
   - Unit select dropdown (width 120px, "mg" with chevron-down)
3. **Frequency**: select dropdown ("Once daily" with chevron-down)
4. **Time(s) to take**: text input (placeholder "8:00 AM")
5. **Add photo of tablet**: label + photo frame (80px tall, secondary bg, camera icon + "Tap to add photo")
6. **Indication / Reason (optional)**: text input (placeholder "e.g. ADHD focus support")
7. **Require photo when logging**: toggle row in white card with border

All inputs: height 40px, rounded-full (999px), muted/background fill, border, padding horizontal 16px

**Save Medication Button**: full-width, 48px, orange, pill-shaped, "Save Medication" JetBrains Mono

---

### 5. Evening Check-in (`/insights`)
**Layout**: StatusBar > scrollable content > BottomNav (INSIGHTS active)

**Header**:
- moon icon (32px, primary/orange color)
- "Evening Check-in" 24px bold
- "How was your day? Rate each area from 1-10." 14px muted

**Question Sliders** (4 cards, gap 16px):
Each card: white bg, rounded-12px, border, padding 16px
- Header row: question text (14px medium) + score "N/10" (14px bold, orange)
- Slider bar: 8px tall, secondary bg (#E7E8E5) with orange fill proportional to value
- Scale labels: "1" left, "5" center, "10" right (12px muted)

**Questions**:
1. "How focused did you feel today?" - 7/10
2. "How anxious did you feel today?" - 4/10
3. "Any stomach upset today?" - 2/10
4. "How well did you sleep last night?" - 8/10

**Add custom question** link: circle-plus icon + text, 13px muted, centered

**Submit Check-in Button**: full-width, 48px, orange, pill-shaped

---

### 6. Calendar View (`/calendar`)
**Layout**: StatusBar > scrollable content > BottomNav (CALENDAR active)

**Header Row**: "Calendar" 24px bold + month nav (chevron-left, "May 2026", chevron-right)

**Legend**: three colored dots with labels
- Grey (#E7E8E5) = Missed
- Light orange (#FFD4A8) = Partial
- Orange (#FF8400) = All taken

**Calendar Grid** (white card, rounded-12px, border, padding 12px):
- Day headers: Mon-Sun, 11px semibold muted, centered
- 5 week rows, gap 4-6px between rows and cells
- Each day cell: flex-1, 42px tall, rounded-8px
- Color-coded by status: orange (all taken), light orange (partial), grey (missed/empty/future)
- Selected day (26): 2px solid foreground ring
- Day numbers: 13px semibold

**Day Detail Card** (below calendar, white bg, rounded-12px, border, padding 16px):
- Header: "Mon, May 26" bold + "Today" orange text
- Med entries with colored dots:
  - Green dot (#FF8400) + "Adderall XR 20mg" + "8:02 AM" mono + green check icon
  - Light orange dot (#FFD4A8) + "Ritalin 10mg" + "Pending" in orange

---

### 7. Settings (`/settings`)
**Layout**: StatusBar > scrollable content > BottomNav (SETTINGS active)

**Title**: "Settings" 24px bold

**Tracking Preferences Section**:
- Section label: "TRACKING PREFERENCES" 11px semibold, tracking 0.5px, muted color
- White card, rounded-12px, border, with toggle rows separated by 1px dividers:
  1. "Evening check-in questions" / "Rate focus, anxiety & more at 10 PM" + toggle (ON)
  2. "Require photo when logging" / "Must photograph medication to log" + toggle (OFF)
  3. "Logging questions" / "Ask yes/no questions when logging" + toggle (OFF)

**Custom Questions Section**:
- Section label: "CUSTOM QUESTIONS"
- White card with draggable question rows:
  - grip-vertical icon + question text + x (remove) button
  - Questions: "Did you eat before taking?", "Did you take your full dose?", "Did you drink water with it?", "Were you at home?"
  - Rows separated by 1px dividers
- "+ Add Custom Question" button: muted bg, rounded-full, border, shadow-sm, plus icon + JetBrains Mono text

**Reminders Section**:
- Section label: "REMINDERS"
- White card with rows:
  1. "Evening check-in time" / "Daily reminder to complete ratings" + "10:00 PM" (orange, Geist Mono)
  2. "Medication reminders" / "Get notified before each dose"

---

### 8. Insights - Chart Builder (`/insights/chart`)
**Layout**: StatusBar > scrollable content > BottomNav (INSIGHTS active)

**Title**: "Insights" 24px bold

**Y-Axis Metric Selector**:
- Label: "Y-AXIS METRIC" 11px semibold muted, tracking 0.5px
- Dropdown button: white card, rounded-12px, border, height 48px, padding horizontal 16px
- Shows brain icon (activity icon) + "Focus Score" + chevron-down
- Tapping opens the Metric Picker modal

**Time Range Pills**:
- Label: "TIME RANGE"
- 4 pills in a row: "1W", "2W", "1M", "3M"
- Active pill: orange bg (#FF8400), foreground text
- Inactive pills: secondary bg (#E7E8E5), muted text
- Height 36px, rounded-full, flex-1

**Group By (Optional)**:
- Label: "GROUP BY (OPTIONAL)"
- Dropdown: white card, brain icon + "Ate Before Medication" or "Took On Time" + chevron-down

**Chart Card** (white bg, rounded-12px, border, padding 12px):
- Header: metric name bold + pill badge showing "14 days" or "30 days" in soft orange (#FFF3E0)
- Subtitle: "Grouped by: Ate Before Medication" 12px muted
- **Bar Chart Area**:
  - Y-axis: "10" at top left
  - Grouped bars with value labels above (e.g. "7.2", "5.1")
  - Bar colors: orange (#FF8400) for primary group, light orange (#FFD4A8) for secondary
  - X-axis labels: group names (e.g. "Yes", "No" or "Early", "On Time", "Late") + count "n=9"
- **Summary Stats Row**: 4 stat boxes in a row
  - Each: muted bg (#F2F3F0), rounded-8px, padding 10-12px, centered
  - Label on top (11px muted): "Avg", "High", "Low", "Entries"
  - Value below (18-20px bold): "6.3", "9", "3", "14"
- **Disclaimer Banner**: info bg (#DFDFE6), rounded-8px, padding 8-12px
  - info icon (14px, info-foreground) + disclaimer text 11px
  - "Based on your personal logs only -- discuss patterns with your healthcare provider"

---

### 9. Insights - Metric Picker (Modal/Bottom Sheet)
Triggered from the Insights Chart Builder metric dropdown.

**Overlay**: dark semi-transparent background (#00000066)

**Bottom Sheet**: white bg, top corners rounded-16px, slides up from bottom
- **Header**: "Select Metric" 18px semibold + X close button (28px circle, secondary bg)
- **Search Box**: pill-shaped input, muted bg, border, search icon + "Search metrics..." placeholder
- **Metric List** (scrollable):
  - **EVENING RATINGS** section header (11px semibold muted, tracking 1.2px):
    - Focus Score (selected - orange text, filled radio)
    - Anxiety Level
    - Stomach Comfort
    - Sleep Quality
    - Energy Level
    - Mood
  - **LOGGING QUESTIONS** section header:
    - Ate Before Medication
    - Full Dose Taken
    - Took With Water
    - At Home
    - On Time
  - Each row: 44px tall, text 15px, radio button right-aligned
  - Selected: orange fill radio + orange text
  - Unselected: outlined radio + foreground text
- **Done Button**: full-width, 48px, orange, pill-shaped, "Done" JetBrains Mono

---

### 10. First Launch - Disclaimer (`/disclaimer`)
**Layout**: StatusBar > scrollable content (no BottomNav)

Centered content with a shield/lock icon in orange at top (inside a soft orange circle).

**Title**: "MedLedger" 24px bold + "Important Disclaimer" 16px muted below

**Sections** (each with bold orange header + body text 13-14px):

1. **PURPOSE**: "MedLedger is a personal tracking tool designed to help you record your medication use, contextual factors, and any side effects you observe. It is intended solely as a self-management and personal logging aid."

2. **NOT MEDICAL ADVICE**: "This app does not provide medical advice, diagnosis, or treatment recommendations. Nothing in this app should be interpreted as professional medical advice or as a substitute for consultation with a qualified healthcare professional. Always consult your doctor, pharmacist, or other qualified healthcare provider before making any decisions about your medications."

3. **NOT A MEDICAL DEVICE**: "This app is not a registered therapeutic good and has not been evaluated or approved by the Therapeutic Goods Administration (TGA) or any other regulatory body. It does not perform clinical analysis or interpret your health data."

4. **EMERGENCY SITUATIONS**: "If you believe you are experiencing a medical emergency or a serious adverse drug reaction, call 000 (Australia) or your local emergency services immediately. Do not rely on this app in an emergency."

**Checkbox**: "I have read and understand this disclaimer" with checkmark

**Accept Button**: full-width, 48px, orange, pill-shaped, "I Understand & Accept" JetBrains Mono

---

### 11. Dark Mode - Home Dashboard
Same layout as Home Dashboard but with dark theme applied:
- Background: #111111
- Cards: dark card background
- Text: white foreground
- Status badges still use their respective colors
- Bottom nav: dark card bg
- Primary orange stays #FF8400
- An additional medication shown: "Melatonin 5mg" at 10:00 PM with "Upcoming" status

---

### 12. Settings - Appearance & Theme (`/settings/appearance`)
**Layout**: StatusBar > scrollable content > BottomNav (SETTINGS active)

**Nav**: chevron-left back + "Appearance" 18px semibold

**Mode Section**:
- Label: "MODE"
- Toggle row: moon icon + "Dark Mode" / "Easier on the eyes at night" + toggle switch

**Accent Color Section**:
- Label: "ACCENT COLOR"
- Grid of color swatches (2 rows x 5 columns, ~gap 12px):
  - Row 1: Orange (selected, with white checkmark overlay), Teal (#38BDF8), Purple (#A855F7), Green (#22C55E), Pink
  - Row 2: Grey, Red, Blue, Coral, Indigo
- Each swatch: ~48px circle, selected one has white check icon overlay

**Preview Section**:
- Label: "PREVIEW"
- White card with:
  - Orange circle (48px) + "Current: Orange" bold + "Applied to buttons, badges, active tabs & charts" 13px muted
  - 3 preview buttons: "Primary" (orange bg), "Secondary" (secondary bg), "Outline" (outlined)

---

## Data Model / State

Use React state (useState/useContext) for managing:

```typescript
interface Medication {
  id: string;
  name: string;           // e.g. "Adderall XR 20mg"
  dose: string;           // e.g. "20"
  unit: string;           // e.g. "mg"
  frequency: string;      // e.g. "Once daily"
  times: string[];        // e.g. ["8:00 AM"]
  indication?: string;    // e.g. "ADHD focus support"
  requirePhoto: boolean;
}

interface MedLog {
  id: string;
  medicationId: string;
  timestamp: Date;
  status: "taken" | "pending" | "missed" | "upcoming";
  photoUrl?: string;
  questions: { question: string; answer: boolean }[];
}

interface CheckinEntry {
  id: string;
  date: Date;
  ratings: { question: string; value: number }[];  // 1-10 scale
}

interface AppSettings {
  eveningCheckinEnabled: boolean;
  requirePhotoWhenLogging: boolean;
  loggingQuestionsEnabled: boolean;
  customQuestions: string[];
  eveningCheckinTime: string;   // e.g. "10:00 PM"
  accentColor: string;          // "orange" | "teal" | "purple" | "green" | etc.
  darkMode: boolean;
  disclaimerAccepted: boolean;
}
```

---

## Routes

```
/                         Home Dashboard
/reminder                 Medication Reminder (full-screen)
/log                      Log Medication
/add                      Add Medication
/insights                 Evening Check-in (default insights)
/insights/chart           Insights Chart Builder
/calendar                 Calendar View
/settings                 Settings
/settings/appearance      Appearance & Theme
/disclaimer               First Launch Disclaimer
```

---

## Key Implementation Details

1. **Mobile container**: The `#root` div is locked to 390px width, centered on desktop with dark outer bg
2. **All buttons** with actions use JetBrains Mono font, 14px medium weight
3. **All cards** use: white bg, rounded-16px, 1px border (#CBCCC9), subtle shadow
4. **Input fields**: height 40px, rounded-full (999px), muted background (#F2F3F0), 1px border
5. **Section labels** (in Settings): 11px, semibold, uppercase, letter-spacing 0.5px, muted color
6. **Scrollable areas**: use flex-1 with overflow-y-auto on the content area between StatusBar and BottomNav
7. **Icon sizes**: Generally 16-18px in nav/badges, 24px in action buttons, 32-40px in hero sections
8. **No external UI library** - all components are custom-built with Tailwind
9. **Bar charts** in Insights: built with div elements and flexbox, not a chart library
10. **Calendar grid**: CSS flexbox with flex-1 cells per day, no CSS grid
