# RegimenIQ - Copilot Instructions

## Project Overview
Regimen-IQ is a Next.js application for patients and caregivers. Preserve existing medical disclaimers and clinician consultation guidance. See [CLAUDE.md](../CLAUDE.md) for project conventions.

## Architecture

### Core Structure
- **Framework**: Next.js 15 (App Router) with React 19
- **Backend**: Appwrite Cloud (project: `regimen-iq`, endpoint: `https://sfo.cloud.appwrite.io/v1`)
- **Styling**: Tailwind CSS v4 with custom checker-pattern background
- **Icons**: `@appwrite.io/pink-icons` package

### Key Files
- [src/lib/appwrite.js](../src/lib/appwrite.js): Centralized Appwrite client configuration (Client, Account, Databases exports)
- [src/app/page.js](../src/app/page.js): Checks the current user and routes to /dashboard or /login. DemoPage is legacy reference code
- [src/app/layout.js](../src/app/layout.js): Root layout with Google Fonts (Inter, Poppins, Fira Code)

## Development Workflow

### Setup & Run
```bash
npm install              # Install dependencies
npm run dev             # Start dev server (http://localhost:3000)
npm run build           # Production build
npm start               # Production server
npm run lint            # Run ESLint
```

### Environment Configuration
Follow the environment guidance in [CLAUDE.md](../CLAUDE.md). Keep credentials and private keys out of client code and public environment variables.

## Code Conventions

### Component Patterns
- **Client Components**: Use `"use client"` directive for all interactive components (required for hooks)
- Follow the active route and adjacent components for state and layout patterns.

### Styling Approach
- **Tailwind Classes**: Use arbitrary values `w-[40em]`, `text-[#56565C]` for precise design matching
- **Responsive**: Mobile-first with `lg:` breakpoint utilities
- **Animations**: CSS transitions with state-based opacity/visibility toggling
- **Custom CSS**: Global styles in [app.css](../src/app/app.css) for complex backgrounds (checker pattern) and summary marker hiding

### Error Handling
Always catch Appwrite exceptions specifically:
```javascript
try {
  const result = await client.ping();
} catch (err) {
  const status = err instanceof AppwriteException ? err.code : 500;
  const message = err instanceof AppwriteException ? err.message : "Something went wrong";
}
```

### Logging Pattern
The legacy ping log belongs to the demo. Keep patient information, credentials and response bodies out of logs.

## Integration Points

### Appwrite Setup
- [Client configuration](../src/lib/appwrite.js) reads public endpoint and project settings with fallback values.
- Check [authentication](../src/lib/auth.js) and [data operations](../src/lib/data.js) before changing account or database behavior.
- Keep existing access boundaries. Use synthetic test data.

### Asset Management
- Static SVGs in [src/static/](../src/static/) - imported directly as components via Next.js Image
- Public assets (favicon) in [public/](../public/)

## Formatting
Prettier configured with Tailwind plugin - sorts classes automatically. Run formatting before commits.
