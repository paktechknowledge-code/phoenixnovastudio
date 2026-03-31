# Phoenix App

A modern Node.js application with TypeScript.

## Prerequisites

- Node.js 20+
- npm 10+

## Local Development Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Pre-commit Hooks

```bash
npm run prepare
```

This installs Husky hooks to run linting and formatting checks before each commit.

### 3. Run Development Server

```bash
npm run dev
```

### 4. Run Tests

```bash
npm test
```

### 5. Build for Production

```bash
npm run build
npm start
```

## Code Quality

### Linting

```bash
npm run lint        # Check for linting errors
npm run lint:fix   # Auto-fix linting errors
```

### Formatting

```bash
npm run format         # Format code
npm run format:check   # Check formatting
```

## CI/CD

### Workflows

- **CI**: Runs on every push and PR to `main` and `develop` branches
  - Linting (ESLint)
  - Formatting check (Prettier)
  - Tests (Jest)
  - Build

- **CD - Staging**: Deploys to staging on push to `develop` branch

- **CD - Production**: Deploys to production on push to `main` branch

### Environment Variables

Create a `.env` file in the root directory:

```env
NODE_ENV=development
PORT=3000
```

## Project Structure

```
├── src/
│   ├── __tests__/     # Test files
│   └── index.ts       # Entry point
├── .github/
│   └── workflows/      # GitHub Actions workflows
├── .husky/            # Git hooks (generated)
├── package.json
├── tsconfig.json
├── jest.config.js
├── .eslintrc.json
└── .prettierrc
```

## Scripts

| Command           | Description                              |
| ----------------- | ---------------------------------------- |
| `npm run dev`     | Start development server with hot reload |
| `npm run build`   | Build for production                     |
| `npm run start`   | Run production build                     |
| `npm test`        | Run tests                                |
| `npm run lint`    | Run ESLint                               |
| `npm run format`  | Format code with Prettier                |
| `npm run prepare` | Install Husky hooks                      |
