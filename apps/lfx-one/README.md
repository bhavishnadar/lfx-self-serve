---
title: LFX One Application
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# LFX One Application {#h_9a4c2478e3}

This is the main Angular 20 application for the LFX One project, built with stable zoneless change detection and direct PrimeNG integration.

## Key Features {#h_bb6e324659}

- **Angular 20** with stable zoneless change detection
- **Angular Signals** for reactive state management
- **PrimeNG 20** UI components with custom LFX theming
- **Tailwind CSS v3** with PrimeUI plugin integration
- **LFX UI Core** design system
- **Server-Side Rendering (SSR)** for better performance
- **Standalone components** with explicit imports

## Development server {#h_f612a1b69f}

To start a local development server, run:

```bash
# From the root directory
yarn start

# Or from this directory
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Architecture {#h_289e6783ef}

### Component Structure {#h_e903a865a5}

- **Standalone Components**: All components use Angular’s standalone architecture
- **LFX Prefix**: Components use the `lfx-` prefix (enforced by ESLint)
- **Direct PrimeNG Integration**: Components import PrimeNG modules directly

### State Management {#h_545d8c90cf}

- **Angular Signals**: Preferred for reactive state management
- **Zoneless Change Detection**: Stable feature for improved performance
- **RxJS**: Used only when necessary for complex async operations

### Styling {#h_ef7dcae603}

- **CSS Layers**: Organized system (`tailwind-base, primeng, tailwind-utilities`)
- **Custom Fonts**: Inter (primary) and Roboto Slab (display)
- **LFX Theme**: Custom PrimeNG preset using LFX UI Core

## Using PrimeNG Components {#h_b3c6ea4808}

### Basic Usage {#h_53d6d50a23}

```typescript
import { ButtonModule } from 'primeng/button';
import { CardModule } from 'primeng/card';

@Component({
  selector: 'lfx-example',
  imports: [ButtonModule, CardModule],
  templateUrl: './example.component.html',
  styleUrl: './example.component.scss',
})
export class ExampleComponent {}
```

```html
<!-- example.component.html -->
<p-card header="Example Card" [shadow]="true">
  <p>Content goes here</p>
  <p-button label="Click me" severity="primary"></p-button>
</p-card>
```

### Available Components {#h_6d5b8f3c14}

The application has access to all PrimeNG components:

- **Button**: Full-featured button with variants, sizes, and icons
- **Card**: Flexible container with header, footer, and template support
- **And many more**: See [PrimeNG Documentation](https://primeng.org/)

### Template Support {#h_9248027ef9}

PrimeNG components support custom templates:

```typescript
@Component({
  selector: 'lfx-custom-button',
  templateUrl: './custom-button.component.html',
  styleUrl: './custom-button.component.scss',
})
export class CustomButtonComponent {}
```

```html
<!-- custom-button.component.html -->
<p-button label="Custom Icon" severity="success">
  <ng-template pTemplate="icon">
    <i class="fas fa-rocket text-amber-400"></i>
  </ng-template>
</p-button>
```

## Code scaffolding {#h_30971201e6}

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
# Generate a standalone component (recommended)
ng generate component component-name --standalone

# Generate a service
ng generate service service-name

# Generate a guard
ng generate guard guard-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building {#h_8a591d1384}

To build the project run:

```bash
# From the root directory
yarn build

# Or from this directory
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

### SSR Build {#h_5fa0039755}

For server-side rendering builds:

```bash
# Build for SSR
ng build --configuration=production

# Run the SSR server locally (PM2 runtime)
yarn start:server
```

## Testing {#h_71ba0264b5}

### Unit Tests {#h_b50e8eaa87}

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
# From the root directory
yarn test

# Or from this directory
ng test
```

### End-to-End Tests {#h_7cc62d00b4}

End-to-end tests run via Playwright. From the repo root or this directory:

```bash
yarn e2e          # headless, all browsers
yarn e2e:ui       # Playwright UI mode
yarn e2e:headed   # visible browser
```

See [E2E Testing](../../docs/architecture/testing/e2e-testing.md) for the dual-architecture spec layout and `data-testid` conventions.

## Code Quality {#h_4e2362fc38}

### Linting {#h_0bde4ce027}

```bash
# From the root directory
yarn lint

# Or from this directory
ng lint
```

### Formatting {#h_d323e9c778}

```bash
# From the root directory
yarn format

# Format check only
yarn format:check
```

## Configuration {#h_ce2ad17316}

### Path Mappings {#h_d3224bf728}

The application uses TypeScript path mappings for cleaner imports:

```typescript
// Instead of relative imports
import { ColorConfig } from '../../../config/styles/colors';

// Use path mappings
import { ColorConfig } from '@config/styles/colors';
import { MyService } from '@app/services/my-service';
```

### Environment Configuration {#h_ebb658dd3c}

- **Development**: `ng serve` with hot module replacement
- **Production**: Optimized builds with SSR support
- **Testing**: Angular testing environment with Karma

## Deployment {#h_7bcb23eed3}

The Self Serve app is packaged as a Docker image and deployed to Kubernetes:

1. **Docker**: Multi-stage builds for optimized containers
2. **Node.js with PM2** inside the container (`ecosystem.config.js`)
3. **Helm + ArgoCD**: chart in `../../charts/lfx-self-serve/`; environment values  
and rollouts in the `lfx-v2-argocd` repo

See `../../charts/lfx-self-serve/README.md` for chart specifics, and the  
`lfx-v2-argocd` repo for environment values, image tags, and ApplicationSets.

## Development Guidelines {#h_9628f64f2f}

### Before Committing {#h_72d05f4436}

Always run these commands:

```bash
yarn lint           # Fix linting issues
yarn format         # Format code consistently
yarn test           # Ensure all tests pass
yarn build          # Verify build succeeds
```

### Component Development {#h_9a7ebaa22f}

- Use standalone components with explicit imports
- Follow the `lfx-` prefix convention
- Prefer Angular Signals over RxJS for simple state
- Use PrimeNG components directly with LFX theming

### Styling Guidelines {#h_f7ca1249d3}

- Use Tailwind CSS utility classes
- Follow the CSS layers architecture
- Leverage PrimeNG’s template system for customization
- Use LFX UI Core design tokens

## Additional Resources {#h_0b5e90b814}

- **[Angular CLI Documentation](https://angular.dev/tools/cli)** - Command reference
- **[PrimeNG Components](https://primeng.org/)** - UI component library
- **[LFX UI Core](https://github.com/linuxfoundation/lfx-ui-core)** - Design system
- **[Tailwind CSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[Angular Signals](https://angular.io/guide/signals)** - Reactive programming
