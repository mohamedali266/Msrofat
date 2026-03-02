# Expense Tracker - Project Specification

## 1. Project Overview
- **Project Name**: مصروفاتي (My Expenses)
- **Type**: Single Page Web Application
- **Core Functionality**: Track expenses (مصروفات), income (قبض), and obligations (الالتزامات) with persistent local storage
- **Target Users**: Individuals who want a simple, elegant way to track their daily finances

## 2. UI/UX Specification

### Layout Structure
- **Header**: App title with logo/icon
- **Summary Cards**: Three cards showing total income, expenses, and balance
- **Transaction Form**: Input section for adding new transactions
- **Transaction List**: Scrollable list of all transactions with filters
- **Footer**: Simple copyright

### Responsive Breakpoints
- Mobile: < 768px (single column)
- Tablet: 768px - 1024px (two columns)
- Desktop: > 1024px (three columns for summary cards)

### Visual Design

#### Color Palette
- **Primary**: `#1a1a2e` (Deep navy - main background)
- **Secondary**: `#16213e` (Dark blue - card backgrounds)
- **Accent Green**: `#00d9a5` (Income/قبض)
- **Accent Red**: `#ff6b6b` (Expenses/مصروفات)
- **Accent Orange**: `#ffa502` (Obligations/الالتزامات)
- **Text Primary**: `#ffffff`
- **Text Secondary**: `#a0a0a0`
- **Border**: `#2d3748`

#### Typography
- **Font Family**: 'Cairo', sans-serif (Arabic-friendly)
- **Headings**: Bold, 24px-32px
- **Body**: Regular, 16px
- **Small Text**: 14px

#### Spacing System
- Container padding: 24px
- Card padding: 20px
- Element gap: 16px
- Border radius: 12px (cards), 8px (inputs/buttons)

#### Visual Effects
- Card shadows: `0 4px 20px rgba(0, 0, 0, 0.3)`
- Hover transitions: 0.3s ease
- Gradient accents on cards
- Subtle animations on add/remove transactions

### Components

#### Summary Cards
- Income card (green accent)
- Expense card (red accent)
- Balance card (blue accent)
- Each shows icon, label, and amount

#### Transaction Form
- Type selector (radio buttons): قبض / مصروف /التزام
- Amount input (number)
- Description input (text)
- Date input (defaults to today)
- Add button with loading state

#### Transaction List
- Filter tabs: الكل / قبض / مصروف / التزام
- Each transaction shows:
  - Type indicator (colored dot)
  - Description
  - Amount (colored by type)
  - Date
  - Delete button (trash icon)

## 3. Functionality Specification

### Core Features
1. **Add Transaction can add income, expense**: User, or obligation
2. **View Transactions**: Display all transactions in a list
3. **Filter Transactions**: Filter by type (all/income/expense/obligation)
4. **Delete Transaction**: Remove individual transactions
5. **Persistent Storage**: Save all data to localStorage
6. **Real-time Summary**: Auto-update totals when transactions change

### Data Structure
```javascript
{
  id: string,
  type: 'income' | 'expense' | 'obligation',
  amount: number,
  description: string,
  date: string (ISO format),
  createdAt: timestamp
}
```

### User Interactions
- Click type buttons to select transaction type
- Enter amount and description
- Click "إضافة" to save
- Click filter tabs to filter list
- Click delete icon to remove transaction

### Edge Cases
- Empty amount validation
- Empty description defaults to type name
- Handle localStorage unavailable
- Format numbers with Arabic numeral system

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Dark theme with navy background loads correctly
- [ ] Three summary cards display in a row on desktop
- [ ] Cards have proper colored accents (green/red/orange)
- [ ] Arabic text displays correctly with Cairo font
- [ ] Form inputs are styled consistently
- [ ] Transaction list is scrollable

### Functional Checkpoints
- [ ] Can add a new income transaction
- [ ] Can add a new expense transaction
- [ ] Can add a new obligation transaction
- [ ] Totals update immediately after adding
- [ ] Can delete a transaction
- [ ] Can filter transactions by type
- [ ] Data persists after page refresh
- [ ] Form validates required fields

### Technical Requirements
- [ ] Single HTML file with embedded CSS and JS
- [ ] No external dependencies except Google Fonts
- [ ] Works offline after first load
- [ ] GitHub Pages ready (index.html at root)
