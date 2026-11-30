# sharp-pillar

![CI](https://img.shields.io/github/actions/workflow/status/mandylenssenklb/sharp-pillar/ci.yml?branch=main&label=CI) ![React](https://img.shields.io/badge/react-18+-61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6) ![License](https://img.shields.io/github/license/mandylenssenklb/sharp-pillar?color=blue)

sharp-pillar provides minimal, composable React hooks and components: a Button with variant/size props, a Card with optional title, and a useToggle state hook. All components support forwardRef, className passthrough, and full keyboard navigation. Built with tsup for CJS+ESM dual output.

## Features

- Tested with @testing-library/react and Vitest
- useToggle hook for boolean state management with useCallback
- Tree-shakeable ES modules -- import only Button, Card, or useToggle
- Card component with optional title prop and className passthrough
- All components support forwardRef for ref forwarding
- Button component with primary/secondary/ghost variants and sm/md/lg sizes
- Full TypeScript types with generic component props

## Prerequisites

- React 18 or higher (peer dependency)
- Node.js 16 or higher for development

## Installation

```bash
npm install sharp-pillar
# or
yarn add sharp-pillar
# or
pnpm add sharp-pillar
```

## Usage

```tsx
import { Button, Card } from 'sharp-pillar';
import { useToggle } from 'sharp-pillar';

function App() {
  const [open, toggle] = useToggle(false);

  return (
    <Card title="Demo Component">
      <Button variant="primary" size="md" onClick={toggle}>
        {open ? 'Close' : 'Open'}
      </Button>
      {open && <p>Content is now visible!</p>}
    </Card>
  );
}
```

## Project Structure

```
sharp-pillar/
├── src/
│   ├── Button.tsx
│   ├── Card.tsx
│   ├── useToggle.ts
│   └── index.ts
├── tests/
│   └── Button.test.tsx
├── package.json  tsconfig.json  tsup.config.ts
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
npm test
# watch mode
npm test -- --watch
```

## FAQ

**Is this production-ready?**
Yes, sharp-pillar includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, sharp-pillar is licensed under the GPL-3.0. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/mandylenssenklb/sharp-pillar/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/mandylenssenklb/sharp-pillar/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 maria kim.
