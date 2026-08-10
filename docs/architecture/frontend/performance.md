---
title: Performance
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# Performance {#h_2199e94901}

## ⚡ SSR Performance Benefits {#h_a9a41c5811}

### Server-Side Rendering Optimizations {#h_c33b18c77c}

The application uses Angular Universal with AngularNodeAppEngine for optimal performance:

```typescript
// server.ts - Express SSR server
import { AngularNodeAppEngine, createNodeRequestHandler, isMainModule, writeResponseToNodeResponse } from '@angular/ssr/node';

const angularApp = new AngularNodeAppEngine();

export function app(): express.Express {
  const server = express();

  // SSR route handler
  server.get('**', (req, res, next) => {
    angularApp
      .handle(req)
      .then((response) => {
        if (response) {
          writeResponseToNodeResponse(response, res);
        } else {
          next();
        }
      })
      .catch(next);
  });

  return server;
}
```

### Performance Metrics {#h_d28685c91f}

- **Time to First Byte (TTFB)**: Reduced by pre-rendering on server
- **First Contentful Paint (FCP)**: Improved by ~40% vs client-only rendering
- **Largest Contentful Paint (LCP)**: Better initial page performance
- **Cumulative Layout Shift (CLS)**: Minimized by SSR content stability

## 🎯 Zoneless Change Detection {#h_07e3958d87}

### Performance Impact {#h_aab9ed380f}

```typescript
// Traditional Angular with Zone.js
// - Monkey patches global APIs
// - Triggers change detection on every async operation
// - Higher memory usage and slower startup

// Angular 20 Zoneless (stable)
export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    // Signals-based change detection
    // Manual triggering when needed
    // Better tree-shaking and smaller bundles
  ],
};
```

### Benefits {#h_60f8902540}

- **Bundle Size**: ~30KB reduction by removing Zone.js
- **Startup Time**: Faster application initialization
- **Memory Usage**: Lower runtime memory footprint
- **Change Detection**: More predictable and efficient

## 🔄 Signal-Based Reactivity {#h_90ba9df981}

### Performance Characteristics {#h_3db5636f46}

```typescript
// Efficient signal updates
@Injectable({ providedIn: 'root' })
export class PerformantService {
  private readonly dataSignal = signal<Data[]>([]);

  // Computed signals are memoized and only recalculate when dependencies change
  public readonly filteredData = computed(() => {
    const data = this.dataSignal();
    return data.filter((item) => item.isActive);
  });

  // Updates only trigger re-computation of dependent computed signals
  public updateData(newData: Data[]): void {
    this.dataSignal.set(newData); // Minimal update cycle
  }
}
```

### Signal Performance Benefits {#h_ef3181e809}

- **Selective Updates**: Only components using changed signals re-render
- **Memoization**: Computed signals cache results automatically
- **Minimal DOM Updates**: Precise change detection
- **No Over-Rendering**: Unlike RxJS streams that can trigger unnecessary updates

## 🏗 Build Optimizations {#h_9774c3be6f}

### Angular Build Pipeline {#h_15b6288019}

```json
// angular.json - Production optimizations
{
  "build": {
    "builder": "@angular-devkit/build-angular:browser",
    "options": {
      "optimization": true,
      "sourceMap": false,
      "extractCss": true,
      "namedChunks": false,
      "aot": true,
      "buildOptimizer": true
    }
  }
}
```

### Webpack Optimizations {#h_5f4b554b56}

- **Tree Shaking**: Removes unused code
- **Code Splitting**: Lazy loading for route-based chunks
- **Bundle Analysis**: `ng build --stats-json` for size monitoring
- **Source Map Generation**: Disabled in production for smaller bundles

### CSS Optimizations {#h_c5f5e6e4a4}

```scss
// CSS Layer optimization
@layer tailwind-base, primeng, tailwind-utilities;

// PurgeCSS integration
// Only used CSS classes are included in production builds
```

## 📦 Bundle Management {#h_2b5a53c3ea}

### Inspecting the Production Bundle {#h_43c0218400}

Bundle sizes depend on the set of features shipped in a given build — always measure the current footprint locally rather than trusting a hardcoded number:

```bash
yarn build                                   # emits the production bundle + stats
ls -lh apps/lfx-one/dist/lfx-one/browser/    # per-chunk sizes
```

Angular prints the per-chunk summary at the end of `yarn build`; use it to spot regressions on a feature branch vs. main.

### Optimization Strategies {#h_7af47a24d4}

1. **Dynamic Imports**: Route-based code splitting via `loadChildren` in `app.routes.ts`.
2. **Tree Shaking**: Direct imports of PrimeNG modules (never barrel exports) so unused components drop out.
3. **Font Optimization**: Google Fonts with `display=swap` and preconnect hints in `index.html`.
4. **Image Optimization**: WebP with fallbacks, plus Angular’s built-in `NgOptimizedImage` where images are in the critical path.

## 🚀 Runtime Performance {#h_54a3508956}

### Component Performance Patterns {#h_165c20eb7c}

```typescript
@Component({
  selector: 'lfx-optimized-list',
  template: `
    @for (item of items(); track trackByFn) {
      <lfx-project-card [title]="item.name" [description]="item.description"> </lfx-project-card>
    }
  `,
})
export class OptimizedListComponent {
  protected readonly items = inject(ProjectService).projects;

  // TrackBy function for efficient list updates
  protected readonly trackByFn = (index: number, item: Project): string => item.id;
}
```

### Virtual Scrolling {#h_5833ef12ae}

For large datasets, implement virtual scrolling:

```html
<lfx-table [value]="largeDataset()" [virtualScroll]="true" [virtualScrollItemSize]="48" [virtualScrollOptions]="{ lazy: true }"> </lfx-table>
```

## 🔧 Development Performance {#h_9ebf4aadde}

### Hot Module Replacement (HMR) {#h_7e0ef3b667}

Development server optimization:

```json
// angular.json - Development configuration
{
  "serve": {
    "builder": "@angular-devkit/build-angular:dev-server",
    "options": {
      "hmr": true,
      "liveReload": false
    }
  }
}
```

### TypeScript Compilation {#h_63ae177b20}

```json
// tsconfig.json - Performance optimizations
{
  "compilerOptions": {
    "incremental": true,
    "skipLibCheck": true,
    "strict": true
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictTemplates": true
  }
}
```

## 📈 Performance Best Practices {#h_49d3881467}

### Component Level {#h_15524d4503}

1. **Use Signals**: Replace RxJS with signals for simple state
2. **TrackBy Functions**: Always provide trackBy for @for loops
3. **Computed Signals**: Use for derived data instead of methods
4. **OnPush Strategy**: Not needed with signals and zoneless change detection

### Service Level {#h_e441e61435}

1. **Readonly Signals**: Expose readonly versions from services
2. **Async Operations**: Use async/await with try/catch
3. **Error Handling**: Implement proper error states
4. **Caching**: Implement appropriate data caching strategies

### Application Level {#h_6aba6b9c32}

1. **Lazy Loading**: Implement route-based code splitting
2. **Preloading**: Configure router preloading strategies
3. **Service Workers**: Cache static assets and API responses
4. **Image Optimization**: Use appropriate formats and lazy loading

## 🎯 Performance Testing {#h_76ede6950e}

### Lighthouse Metrics {#h_8be4d70cfe}

Target performance scores:

- **Performance**: 90+
- **Accessibility**: 95+
- **Best Practices**: 90+
- **SEO**: 95+

### Load Testing {#h_15c4ab89db}

```bash
# Performance testing commands
ng build --configuration=production
ng run lfx-one:serve:production

# Lighthouse CI for automated testing
npx @lhci/cli autorun
```

### Bundle Analysis {#h_b7ecefac87}

```bash
# Analyze bundle size
ng build --stats-json
npx webpack-bundle-analyzer dist/lfx-one/stats.json
```

This provides comprehensive performance optimization across the entire frontend stack, from build-time optimizations to runtime performance patterns.
