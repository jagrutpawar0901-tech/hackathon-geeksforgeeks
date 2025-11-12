# CampusFund Design Guidelines

## Design Approach
**Hybrid Reference-Based Approach**: Drawing from modern fintech leaders (Stripe, Robinhood, Revolut) with Linear's clean data presentation. This platform requires trust, clarity, and approachability for students managing finances.

### Core Design Principles
1. **Trust & Transparency**: Financial data must be immediately clear and trustworthy
2. **Approachable Professionalism**: Serious enough for money, friendly enough for students
3. **Information Hierarchy**: Complex financial data made scannable and digestible
4. **Progressive Disclosure**: Show essential info first, details on demand

---

## Typography System

**Font Families** (via Google Fonts CDN):
- Primary: `Inter` (UI, body text, data) - Weights: 400, 500, 600, 700
- Accent: `DM Sans` (headings, hero sections) - Weights: 500, 700

**Hierarchy**:
- Hero Headlines: 3xl-5xl, DM Sans Bold
- Section Headers: 2xl-3xl, DM Sans Bold
- Card Titles: lg-xl, Inter Semibold
- Body/Data: sm-base, Inter Regular
- Labels/Meta: xs-sm, Inter Medium
- Financial Numbers: lg-2xl, Inter Bold (tabular-nums)

---

## Layout System

**Spacing Scale**: Use Tailwind units of **2, 4, 6, 8, 12, 16, 24** for consistency
- Component padding: p-4 to p-6
- Section spacing: py-12 to py-24
- Card gaps: gap-4 to gap-8
- Tight data rows: space-y-2

**Grid Structure**:
- Dashboard: Sidebar (256px fixed) + Main content area
- Cards: Consistent border radius (rounded-lg to rounded-xl)
- Max content width: max-w-7xl for main areas
- Data tables: max-w-full with horizontal scroll on mobile

---

## Component Library

### Navigation & Layout
**Sidebar Navigation**:
- Fixed left sidebar with logo, main nav items, user profile at bottom
- Icons from Heroicons (solid for active, outline for inactive)
- Active state: subtle background highlight, semibold text
- Collapsible on mobile (hamburger menu)

**Top Bar**:
- Wallet balance display (prominent, always visible)
- Notification bell with badge count
- Quick actions dropdown
- User avatar with dropdown menu

### Data Display
**Loan Cards**:
- Prominent amount and interest rate
- Progress bars for funding status and repayment
- Category badge/tag (books, emergency, fees)
- Borrower/Lender avatar with trust score indicator
- Clear CTA button (Fund, Repay, View Details)

**Wallet Component**:
- Large balance display with CampusCoin icon
- Recent transactions list (compact rows)
- Quick action buttons: Top Up, Withdraw, Transfer
- Visual transaction type indicators (icons + subtle backgrounds)

**Trading Interface**:
- Price chart area (dominant)
- Order book with bid/ask spread visualization
- Portfolio summary cards with P&L indicators (green/red)
- Buy/Sell toggle buttons (prominent)

**Financial Data Tables**:
- Zebra striping for readability
- Monospaced numbers (tabular-nums)
- Sort indicators on column headers
- Sticky headers on scroll
- Status badges (Paid, Pending, Overdue)

### Forms & Input
**Loan Request Form**:
- Multi-step stepper indicator
- Large number inputs for amounts
- Slider for duration/interest with visual feedback
- Category selector (icon + label cards)
- File upload zone for attachments
- Summary panel (sticky on desktop)

**Standard Inputs**:
- Floating labels or top-aligned labels
- Clear validation states (green check, red error message)
- Helper text below inputs
- Icon prefixes for context (₹ for amounts, @ for email)

### Interactive Elements
**Buttons**:
- Primary: Solid, prominent for main actions (Fund, Borrow, Repay)
- Secondary: Outlined for alternative actions
- Ghost: Text-only for tertiary actions
- Size variants: sm, base, lg for hierarchy
- Icon + text combinations where helpful

**Cards & Containers**:
- Subtle border or shadow (not both)
- Hover: slight elevation increase
- Clickable cards: cursor pointer + subtle scale transform
- Information density: balanced, not cramped

**AI Chatbot (FinBuddy)**:
- Fixed bottom-right bubble trigger
- Expandable chat window (400px wide, 600px tall)
- Message bubbles: user (right-aligned), bot (left-aligned)
- Typing indicator animation
- Quick reply suggestion chips
- Crisis resources: prominent red alert card with hotline numbers

### Status & Feedback
**Trust Score Display**:
- Large number with circular progress ring
- Letter grade badge (A, B, C tiers)
- Breakdown factors in expandable section

**Badges & Tags**:
- Rounded pills for categories and statuses
- Icons for achievement badges
- Subtle backgrounds, semibold text
- Tooltips for badge meanings

**Progress Indicators**:
- Loan funding: horizontal bar with percentage
- Repayment: multi-segment bar (paid/pending/upcoming)
- Streak counters: flame icon + number

---

## Animations

**Use Sparingly**:
- Page transitions: fade-in on mount
- Card hover: subtle scale (1.02) + shadow increase
- Button clicks: quick scale feedback
- Loading states: skeleton screens, not spinners for data
- Success states: checkmark animation for completed actions
- **No**: parallax, continuous animations, distracting micro-interactions

---

## Images

**Hero Section** (Landing Page):
- Large split-screen hero: Left = headline + CTA, Right = illustration/mockup
- Image: Diverse group of students collaborating, modern campus setting
- Aspect ratio: 16:9, quality: high-res

**Dashboard/App**:
- User avatars: circular, 32px-64px depending on context
- Empty states: friendly illustrations (students with piggy banks, growth charts)
- Success/confirmation: Simple iconography, not full images

**Trading Section**:
- Stock/crypto icons: recognizable logos at 24px-32px
- Chart placeholders: gradient area charts

---

## Specific Page Layouts

**Landing Page**:
1. Hero with split layout
2. How It Works (3-column cards with step numbers)
3. Features Grid (2×3 cards: Lend, Borrow, Trade, Earn, AI Chat, Secure)
4. Trust Indicators (logos, stats in 4-column layout)
5. CTA Section (centered, prominent)

**Dashboard**:
- 3-column grid on desktop: Wallet card, Active Loans summary, Quick Actions
- Below: Recent Transactions table + Loan Opportunities carousel
- Sidebar persistent, main area scrollable

**Loan Details Page**:
- Two-column: Left = loan info, repayment schedule; Right = borrower profile, agreement, action buttons
- Sticky action panel on mobile

**Trading Simulator**:
- Full-width chart at top
- Below: 2-column (Order panel + Portfolio summary)
- Bottom: Open positions table

---

## Accessibility & Quality Standards

- All interactive elements: min 44×44px touch targets
- Form inputs: clear focus rings (2px offset)
- Sufficient contrast ratios (WCAG AA minimum)
- Error messages: icon + text, not color alone
- Screen reader labels for icon-only buttons
- Keyboard navigation: logical tab order, skip links

**Trust & Security Visual Cues**:
- Lock icons for security features
- Verified badges for confirmed users
- SSL/encryption mentions with shield icons
- Transaction confirmations: clear review step before action