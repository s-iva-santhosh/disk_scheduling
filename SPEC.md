# Disk Scheduling Algorithms Simulator - Specification

## 1. Project Overview

**Project Name:** Disk Scheduling Algorithm Visualizer  
**Type:** Single-page Web Application  
**Core Functionality:** Interactive simulation of disk scheduling algorithms with animated head movement visualization  
**Target Users:** Students, educators, and anyone learning operating system concepts

---

## 2. UI/UX Specification

### Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│                        HEADER                                │
│              "Disk Scheduling Simulator"                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────┐    ┌─────────────────────────────┐ │
│  │    INPUT PANEL      │    │      ALGORITHM BUTTONS      │ │
│  │                     │    │  [FCFS][SSTF][SCAN][C-SCAN] │ │
│  │  - Request Count    │    │         [LOOK][C-LOOK]     │ │
│  │  - Request Sequence │    │                             │ │
│  │  - Head Position   │    ├─────────────────────────────┤ │
│  │  - Direction       │    │                             │ │
│  │  - Disk Size       │    │      VISUALIZATION AREA      │ │
│  │                     │    │    (Horizontal Track)      │ │
│  │  [Generate] [Clear] │    │    (Animated Head)         │ │
│  └─────────────────────┘    │                             │ │
│                              │    ┌─────────────────────┐  │ │
│                              │    │   RESULTS PANEL    │  │ │
│                              │    │  - Service Order   │  │ │
│                              │    │  - Total Movement  │  │ │
│                              │    └─────────────────────┘  │ │
│                              └─────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Responsive Breakpoints
- **Desktop:** > 1024px - Two-column layout
- **Tablet:** 768px - 1024px - Stacked layout with side-by-side algorithms
- **Mobile:** < 768px - Single column, full width

### Visual Design

#### Color Palette
- **Background:** `#0d1117` (deep dark blue-black)
- **Surface:** `#161b22` (card backgrounds)
- **Surface Elevated:** `#21262d` (hover states)
- **Primary Accent:** `#58a6ff` (bright blue - buttons, highlights)
- **Secondary Accent:** `#f78166` (coral orange - head position)
- **Success:** `#3fb950` (green - completed requests)
- **Text Primary:** `#e6edf3` (off-white)
- **Text Secondary:** `#8b949e` (muted gray)
- **Border:** `#30363d` (subtle borders)
- **Track:** `#30363d` (disk track)
- **Request Markers:** `#7ee787` (light green dots)

#### Typography
- **Font Family:** `'JetBrains Mono', 'Fira Code', monospace` for data, `'Segoe UI', system-ui` for UI
- **Header:** 28px, weight 700
- **Subheader:** 18px, weight 600
- **Body:** 14px, weight 400
- **Data/Code:** 13px, monospace

#### Spacing System
- **Base unit:** 8px
- **Container padding:** 24px
- **Card padding:** 20px
- **Element gap:** 16px
- **Tight gap:** 8px

#### Visual Effects
- **Card shadows:** `0 4px 12px rgba(0, 0, 0, 0.4)`
- **Glow effect on head:** `0 0 20px rgba(247, 129, 102, 0.6)`
- **Button hover:** scale(1.02) with brightness increase
- **Transitions:** 200ms ease-out for UI, 500ms for animations

### Components

#### Input Panel
- **Number of Requests:** Number input (1-100), default 5
- **Request Sequence:** Text input with comma-separated values, placeholder "e.g., 50, 100, 150, 70, 90"
- **Initial Head Position:** Number input (0-disk size), default 50
- **Direction:** Dropdown (Left/Right), default Right
- **Disk Size:** Number input (10-1000), default 200
- **Generate Button:** Primary style, generates random requests
- **Clear Button:** Secondary/ghost style

#### Algorithm Buttons
- 6 buttons in a flex row/grid
- Each button shows algorithm name
- Active state: highlighted border, glow effect
- Disabled when no valid input

#### Visualization Area
- **Track:** Horizontal line representing disk (0 to disk size)
- **Markers:** Small vertical ticks at request positions
- **Head:** Animated triangle/arrow that moves along track
- **Current position indicator:** Glowing dot with number label
- **Progress indicator:** Shows current request being serviced

#### Results Panel
- **Service Order:** Comma-separated list showing sequence
- **Total Head Movement:** Sum of all movements
- **Animation Status:** Current step / total steps

---

## 3. Functionality Specification

### Core Features

#### Input Validation
- Request sequence must be valid comma-separated numbers
- All values must be within disk size range
- Head position must be within disk size
- Minimum 1 request required

#### Algorithms Implementation

**1. FCFS (First Come First Served)**
- Service requests in order of arrival
- No optimization

**2. SSTF (Shortest Seek Time First)**
- Always pick nearest request to current head
- May cause starvation

**3. SCAN (Elevator Algorithm)**
- Head moves in one direction, servicing all requests
- Reaches end, reverses direction
- Includes endpoints

**4. C-SCAN (Circular SCAN)**
- Head moves in one direction, services all
- Returns to beginning without servicing
- Provides uniform wait time

**5. LOOK**
- Like SCAN but doesn't go to endpoints
- Only services requests in range

**6. C-LOOK**
- Like C-SCAN but doesn't go to endpoints
- Circular return to lowest request

#### Animation System
- Step-by-step movement visualization
- Configurable delay (default 500ms per step)
- Pause/Resume capability
- Speed control (slow/normal/fast)
- Head smoothly animates between positions

#### Data Display
- Real-time update of current position
- Highlight visited positions
- Show seek distance for each step
- Running total of movement

### User Interactions
1. Enter/select input values
2. Click "Generate" for random requests
3. Click algorithm button to run simulation
4. Watch animation progress
5. View results after completion
6. Clear and try different inputs

### Edge Cases
- Empty request sequence: Show error message
- Single request: Handle gracefully
- All requests on same position: Show 0 movement
- Head at boundary: Handle direction reversal

---

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Dark theme with proper contrast
- [ ] All 6 algorithm buttons visible and clickable
- [ ] Input fields properly labeled and functional
- [ ] Track visualization shows request positions
- [ ] Head animation is smooth and visible
- [ ] Results panel updates in real-time

### Functional Checkpoints
- [ ] Generate button creates valid random requests
- [ ] Each algorithm produces correct service order
- [ ] Total movement calculation is accurate
- [ ] Animation shows step-by-step movement
- [ ] Clear button resets all fields
- [ ] Input validation prevents invalid data

### Algorithm Accuracy
- [ ] FCFS: Order matches input sequence
- [ ] SSTF: Each step picks closest request
- [ ] SCAN: Reaches end, reverses, services all
- [ ] C-SCAN: Services in one direction, wraps around
- [ ] LOOK: Like SCAN but stops at extremes
- [ ] C-LOOK: Like C-SCAN but stops at extremes