# Design Document: SecureReveal UI Upgrade

## Overview

This design document outlines the comprehensive UI upgrade for the SecureReveal encrypted survey application. The upgrade transforms the current inline-styled React components into a modern, professional interface using Tailwind CSS and shadcn/ui components, following the design patterns established in the private-impact-chain reference project.

The upgrade maintains all existing functionality while introducing:
- A cohesive design system with CSS variables
- Reusable UI components from shadcn/ui
- Consistent typography, spacing, and color schemes
- Improved user experience with animations and transitions
- Professional visual hierarchy and layout

## Architecture

### Current Architecture
```
frontend/
├── src/
│   ├── components/
│   │   ├── Header.tsx (inline styles)
│   │   ├── SurveyApp.tsx (inline styles)
│   │   └── survey/
│   │       ├── CreateSurvey.tsx (inline styles)
│   │       ├── SurveyList.tsx (inline styles)
│   │       ├── SubmitResponse.tsx (inline styles)
│   │       └── ViewResponses.tsx (inline styles)
│   ├── App.tsx
│   ├── App.css
│   └── index.css
```

### Target Architecture
```
frontend/
├── src/
│   ├── components/
│   │   ├── ui/                    # shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── input.tsx
│   │   │   ├── label.tsx
│   │   │   ├── textarea.tsx
│   │   │   ├── alert.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── toaster.tsx
│   │   │   └── tooltip.tsx
│   │   ├── Header.tsx             # Upgraded with Tailwind
│   │   ├── Footer.tsx             # New component
│   │   ├── Hero.tsx               # New component
│   │   ├── FeatureCards.tsx       # New component
│   │   ├── WalletStatus.tsx       # New component
│   │   ├── SurveyApp.tsx          # Upgraded with Tailwind
│   │   └── survey/
│   │       ├── CreateSurvey.tsx   # Upgraded with Tailwind
│   │       ├── SurveyList.tsx     # Upgraded with Tailwind
│   │       ├── SurveyCard.tsx     # Extracted component
│   │       ├── SubmitResponse.tsx # Upgraded with Tailwind
│   │       └── ViewResponses.tsx  # Upgraded with Tailwind
│   ├── lib/
│   │   └── utils.ts               # cn() utility function
│   ├── pages/
│   │   └── Index.tsx              # Landing page
│   ├── App.tsx
│   └── index.css                  # Tailwind + CSS variables
├── tailwind.config.ts
├── postcss.config.js
└── components.json                # shadcn/ui config
```

## Components and Interfaces

### Design System Components

#### 1. Button Component
```typescript
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'default' | 'destructive' | 'outline' | 'secondary' | 'ghost' | 'link' | 'campaign' | 'privacy';
  size?: 'default' | 'sm' | 'lg' | 'icon';
  asChild?: boolean;
}
```

#### 2. Card Component
```typescript
interface CardProps extends React.HTMLAttributes<HTMLDivElement> {}
interface CardHeaderProps extends React.HTMLAttributes<HTMLDivElement> {}
interface CardTitleProps extends React.HTMLAttributes<HTMLHeadingElement> {}
interface CardDescriptionProps extends React.HTMLAttributes<HTMLParagraphElement> {}
interface CardContentProps extends React.HTMLAttributes<HTMLDivElement> {}
interface CardFooterProps extends React.HTMLAttributes<HTMLDivElement> {}
```

#### 3. Badge Component
```typescript
interface BadgeProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: 'default' | 'secondary' | 'destructive' | 'outline' | 'success' | 'warning';
}
```

#### 4. Input Component
```typescript
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {}
```

#### 5. Alert Component
```typescript
interface AlertProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: 'default' | 'destructive' | 'success';
}
```

### Application Components

#### Header Component
```typescript
interface HeaderProps {
  showNav?: boolean;
}
```
- Displays logo, application name, and wallet connection
- Fixed position with backdrop blur
- Responsive layout

#### Footer Component
```typescript
interface FooterProps {}
```
- Dark themed footer
- Application branding and technology badges
- Links section

#### Hero Component
```typescript
interface HeroProps {
  onGetStarted?: () => void;
}
```
- Gradient background
- Main headline and description
- Call-to-action buttons
- Feature highlights

#### FeatureCards Component
```typescript
interface FeatureCardsProps {}
```
- Grid layout of feature cards
- Icons from Lucide React
- Descriptions of FHE capabilities

#### SurveyCard Component
```typescript
interface SurveyCardProps {
  survey: Survey;
  onSelect: () => void;
}

interface Survey {
  id: number;
  title: string;
  creator: string;
  startTime: bigint;
  endTime: bigint;
  responseCount: bigint;
  questionCount: number;
}
```

## Data Models

### CSS Variables (Design Tokens)
```css
:root {
  /* Base Colors */
  --background: 218 100% 97%;
  --foreground: 222 84% 4.9%;
  
  /* Card */
  --card: 0 0% 100%;
  --card-foreground: 222 84% 4.9%;
  
  /* Primary - Deep blue for trust */
  --primary: 221 83% 53%;
  --primary-foreground: 0 0% 98%;
  
  /* Secondary - Purple accent */
  --secondary: 262 83% 58%;
  --secondary-foreground: 0 0% 98%;
  
  /* Accent - Teal for encryption theme */
  --accent: 172 66% 50%;
  --accent-foreground: 0 0% 98%;
  
  /* Privacy - Gold for security */
  --privacy: 45 93% 47%;
  --privacy-foreground: 222 84% 4.9%;
  
  /* Muted */
  --muted: 210 40% 96.1%;
  --muted-foreground: 215.4 16.3% 46.9%;
  
  /* Destructive */
  --destructive: 0 84.2% 60.2%;
  --destructive-foreground: 210 40% 98%;
  
  /* Border & Input */
  --border: 214.3 31.8% 91.4%;
  --input: 214.3 31.8% 91.4%;
  --ring: 221 83% 53%;
  
  /* Radius */
  --radius: 0.75rem;
  
  /* Gradients */
  --gradient-hero: linear-gradient(135deg, hsl(221 83% 53%), hsl(262 83% 58%));
  --gradient-privacy: linear-gradient(90deg, hsl(172 66% 50%), hsl(45 93% 47%));
  --gradient-encrypted: linear-gradient(45deg, hsl(221 83% 53%) 0%, hsl(172 66% 50%) 50%, hsl(262 83% 58%) 100%);
  
  /* Shadows */
  --shadow-campaign: 0 10px 40px -10px hsl(221 83% 53% / 0.3);
  --shadow-encrypted: 0 0 30px hsl(172 66% 50% / 0.2);
}
```

### Survey Status Mapping
```typescript
type SurveyStatus = 'active' | 'pending' | 'ended';

const statusToBadgeVariant: Record<SurveyStatus, BadgeVariant> = {
  active: 'success',
  pending: 'secondary',
  ended: 'destructive'
};
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis, the following testable properties have been identified:

### Property 1: Survey Status Badge Variant Consistency
*For any* survey with a given status (active, pending, ended), the rendered Badge component SHALL have the corresponding variant class (success for active, secondary for pending, destructive for ended).
**Validates: Requirements 5.3**

### Property 2: Event Handler Preservation
*For any* UI component that is upgraded, all existing event handlers (onClick, onChange, onSubmit) SHALL continue to be invoked with the same parameters when triggered.
**Validates: Requirements 8.1**

### Property 3: Contract Interaction Preservation
*For any* user action that triggers a contract interaction (createSurvey, submitResponse, revealResults), the contract call SHALL execute with the same parameters as before the UI upgrade.
**Validates: Requirements 8.2**

### Property 4: Wallet and FHE Feature Preservation
*For any* wallet connection or FHE encryption operation, the functionality SHALL produce the same results as before the UI upgrade.
**Validates: Requirements 8.4**

## Error Handling

### Form Validation Errors
- Display inline error messages below form fields
- Use destructive variant Alert component for form-level errors
- Highlight invalid fields with red border color

### Transaction Errors
- Display error Alert with transaction details
- Provide retry action when applicable
- Log errors to console for debugging

### Loading States
- Show loading spinner or skeleton during data fetching
- Disable form submission buttons during pending transactions
- Display progress indicators for multi-step operations

### Empty States
- Show friendly empty state messages with icons
- Provide call-to-action to create first survey
- Use muted colors for empty state text

## Testing Strategy

### Dual Testing Approach

This project uses both unit tests and property-based tests to ensure comprehensive coverage:

#### Unit Tests
Unit tests verify specific examples and edge cases:
- Component rendering tests
- User interaction tests
- Error state tests
- Loading state tests

#### Property-Based Tests
Property-based tests verify universal properties across all inputs using **fast-check** library:
- Survey status to badge variant mapping
- Event handler preservation
- Contract interaction preservation

### Testing Framework
- **Vitest** for test runner
- **React Testing Library** for component testing
- **fast-check** for property-based testing

### Test File Structure
```
frontend/
├── src/
│   └── __tests__/
│       ├── components/
│       │   ├── SurveyCard.test.tsx
│       │   ├── Header.test.tsx
│       │   └── ui/
│       │       └── badge.test.tsx
│       └── properties/
│           ├── statusBadge.property.test.ts
│           ├── eventHandlers.property.test.ts
│           └── contractInteraction.property.test.ts
```

### Property Test Requirements
- Each property-based test MUST run a minimum of 100 iterations
- Each property-based test MUST be tagged with the correctness property it implements
- Format: `**Feature: ui-upgrade, Property {number}: {property_text}**`

## Mermaid Diagrams

### Component Hierarchy
```mermaid
graph TD
    App[App.tsx] --> WalletProvider
    WalletProvider --> QueryClientProvider
    QueryClientProvider --> RainbowKitProvider
    RainbowKitProvider --> TooltipProvider
    TooltipProvider --> Toaster
    TooltipProvider --> Router
    
    Router --> Index[Index Page]
    Router --> SurveyApp[Survey App]
    
    Index --> Header
    Index --> Hero
    Index --> FeatureCards
    Index --> Footer
    
    SurveyApp --> Header
    SurveyApp --> Tabs
    Tabs --> SurveyList
    Tabs --> CreateSurvey
    Tabs --> SubmitResponse
    Tabs --> ViewResponses
    SurveyApp --> Footer
    
    SurveyList --> SurveyCard
    SurveyCard --> Card
    SurveyCard --> Badge
    
    CreateSurvey --> Card
    CreateSurvey --> Input
    CreateSurvey --> Button
    CreateSurvey --> Alert
```

### User Flow
```mermaid
sequenceDiagram
    participant U as User
    participant H as Header
    participant W as Wallet
    participant S as SurveyApp
    participant C as Contract
    
    U->>H: Visit Application
    H->>U: Display Landing Page
    U->>W: Connect Wallet
    W->>U: Wallet Connected
    U->>S: Navigate to Surveys
    S->>C: Fetch Survey List
    C->>S: Return Surveys
    S->>U: Display Survey Cards
    U->>S: Select Survey
    S->>U: Show Survey Details
```
