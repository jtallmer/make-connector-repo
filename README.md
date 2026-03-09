# make-connector-repo
A repository created for demoing the GitHub connector in Figma Make.

## Engineering Standards & Frontend Architecture

This application uses React with functional components and TypeScript. All UI components must follow a composable, reusable architecture and live inside the `/components` directory. Components should be structured with a single responsibility and accept props via well-typed interfaces.

We follow these conventions:
- All components use named exports.
- Styling is handled via CSS Modules scoped to each component.
- Accessibility is required: interactive elements must include ARIA attributes where appropriate.
- Business logic should not live inside presentational components. Shared logic belongs in `/utils` or `/hooks`.
- All new components must include a basic unit test inside `/__tests__`.
- Folder names use kebab-case. Component files use PascalCase.

Before merging, all code must pass ESLint, Prettier, and TypeScript strict mode checks.
