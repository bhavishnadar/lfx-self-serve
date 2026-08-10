---
title: Troubleshooting Guide
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# Troubleshooting Guide {#h_d3d9af7213}

## 🚀 Quick Fixes {#h_c5976eb4cc}

### Development Server Issues {#h_98d5544815}

If the development server won’t start:

```bash
# Clear Angular cache
ng cache clean

# Reinstall dependencies
rm -rf node_modules yarn.lock
yarn install

# Start development server
yarn start
```

## 🔧 Common Issues {#h_c139cf96d5}

### Angular 20 Zoneless Issues {#h_e4d14924ce}

#### Component Not Updating {#h_0a2fc06c67}

```typescript
// Issue: Component not re-rendering with zoneless change detection
// Solution: Ensure you're using Angular Signals

// ❌ Wrong - RxJS Observable without proper change detection
export class Component {
  data$ = this.service.getData();
}

// ✅ Right - Angular Signals
export class Component {
  private readonly service = inject(DataService);
  protected readonly data = this.service.data; // Signal from service
}
```

#### Manual Change Detection {#h_1a3f531843}

```typescript
// If you need manual change detection
import { ChangeDetectorRef, inject } from '@angular/core';

export class Component {
  private readonly cdr = inject(ChangeDetectorRef);

  onThirdPartyCallback() {
    // Trigger change detection manually if needed
    this.cdr.markForCheck();
  }
}
```

### PrimeNG Integration Issues {#h_57e6e19dce}

#### CSS Layer Conflicts {#h_4fbe4d3def}

```scss
// Issue: Tailwind utilities not overriding PrimeNG styles
// Solution: Verify CSS layer order in styles.scss

@layer tailwind-base, primeng, tailwind-utilities;

@layer tailwind-base {
  @tailwind base;
}

@layer tailwind-utilities {
  @tailwind components;
  @tailwind utilities;
}
```

#### Theme Configuration Problems {#h_a01f2dde95}

```typescript
// Issue: PrimeNG components not using LFX theme
// Solution: Check app.config.ts theme configuration

providePrimeNG({
  theme: {
    preset: customPreset, // Ensure LFX preset is imported
    options: {
      prefix: 'p',
      darkModeSelector: '.dark-mode',
      cssLayer: {
        name: 'primeng',
        order: 'tailwind-base, primeng, tailwind-utilities',
      },
    },
  },
});
```

### SSR Server Issues {#h_06076d5b34}

#### Server Won’t Start {#h_5038f41166}

```bash
# Check build output exists
ls -la apps/lfx-one/dist/lfx-one/

# Verify server file exists
ls -la apps/lfx-one/dist/lfx-one/server/server.mjs

# Check for build errors
yarn build
```

#### Express Server Errors {#h_f1f21ebfc4}

```bash
# Check server logs
yarn start:server

# Test liveness endpoint (SSR server defaults to PORT 4000; override via $PORT)
curl http://localhost:4000/livez

# Check environment variables
echo $NODE_ENV
echo $PORT
```

### Authentication Issues {#h_7773c0ae83}

#### Auth0 Configuration Problems {#h_93e97834c7}

```bash
# Verify Auth0 environment variables
echo $PCC_AUTH0_CLIENT_ID
echo $PCC_AUTH0_CLIENT_SECRET
echo $PCC_AUTH0_ISSUER_BASE_URL
echo $PCC_AUTH0_AUDIENCE

# Test authentication endpoint
curl -I http://localhost:4200/login
```

#### Session Issues {#h_254955215b}

```bash
# Clear browser storage
# 1. Open DevTools (F12)
# 2. Application tab → Storage
# 3. Clear cookies and localStorage

# Check Auth0 session
# Visit: http://localhost:4200/api/auth/me
```

### Build Issues {#h_f250a39758}

#### TypeScript Errors {#h_7218d21028}

```bash
# Run TypeScript compiler directly
npx tsc --noEmit

# Check for missing types
yarn add -D @types/node

# Verify path mappings
cat tsconfig.json | grep -A 10 "paths"
```

#### Turborepo Cache Issues {#h_7952cd8d1f}

```bash
# Clear Turborepo cache
npx turbo clean

# Force rebuild without cache
yarn build --force

# Check turbo configuration
cat turbo.json
```

### Environment Issues {#h_34d65ea8b0}

#### Node.js Version Problems {#h_d64156c8e1}

```bash
# Check Node.js version (requires 22+)
node --version

# Use correct Node.js version with nvm
nvm use 22
```

#### Yarn Version Issues {#h_192a8cae18}

```bash
# Check Yarn version (requires 4.9.2+)
yarn --version

# Enable Corepack if needed
corepack enable

# Update Yarn if necessary
corepack prepare yarn@4.9.2 --activate
```

### Development Issues {#h_8a1ff784f0}

#### Hot Reload Not Working {#h_46ea3f57bc}

```bash
# Restart development server
yarn start

# Check file watchers (Linux/WSL)
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Clear Angular cache
ng cache clean
```

#### Import Path Issues {#h_8af9f7d72d}

```typescript
// Issue: Import paths not resolving
// Solution: Use configured path mappings

// ❌ Wrong - relative imports
import { Component } from '../../shared/components/component';

// ✅ Right - path mapping
import { Component } from '@lfx-one/shared/components';
```

### Testing Issues {#h_a531ced862}

#### Playwright Test Failures {#h_3c80ff58b2}

```bash
# Install browsers
npx playwright install

# Run tests in headed mode for debugging
yarn e2e --headed

# Run specific test file
yarn e2e homepage.spec.ts

# Generate test report
yarn e2e --reporter=html
```

#### Authentication in Tests {#h_d5c90ef7a0}

```bash
# Check test authentication setup
cat apps/lfx-one/e2e/helpers/global-setup.ts

# Verify test credentials
echo $TEST_USERNAME
echo $TEST_PASSWORD
```

### Production Issues {#h_022fa67beb}

#### PM2 Deployment Problems {#h_93abeae213}

```bash
# Check PM2 status
pm2 status

# View application logs
pm2 logs lfx-self-serve

# Restart application
pm2 restart lfx-self-serve

# Check ecosystem configuration
cat ecosystem.config.js
```

#### Memory Issues {#h_024c0226e1}

```bash
# Monitor memory usage
pm2 monit

# Check for memory leaks
pm2 show lfx-self-serve

# Restart if memory limit exceeded
pm2 restart lfx-self-serve
```

## 📊 Diagnostic Commands {#h_f0861e73bd}

### Health Checks {#h_043ea289ce}

```bash
# Application health (yarn start serves on 4200; production SSR server on 4000)
curl http://localhost:4200/livez

# Check Angular build
yarn build

# Verify dependencies
yarn install --check-files

# Test SSR rendering (SSR server defaults to PORT 4000; override via $PORT)
yarn start:server
curl http://localhost:4000/
```

### Performance Analysis {#h_d36eb8f639}

```bash
# Bundle analysis
yarn build --analyze

# Lighthouse audit
npx lighthouse http://localhost:4200 --chrome-flags="--headless"

# Memory profiling
node --inspect apps/lfx-one/dist/lfx-one/server/server.mjs
```

## 🔍 Debugging Strategies {#h_fe27df59b6}

### Angular Signals Debugging {#h_2de790a3c3}

```typescript
// Add effects to debug signal changes
import { effect } from '@angular/core';

export class Component {
  constructor() {
    effect(() => {
      console.log('Data changed:', this.data());
    });
  }
}
```

### Browser DevTools {#h_f62af3ebcb}

1. **Network Tab**: Check API calls and responses
2. **Console Tab**: Look for JavaScript errors
3. **Application Tab**: Inspect localStorage and cookies
4. **Sources Tab**: Set breakpoints in TypeScript code

### Server-Side Debugging {#h_4ca9dea46b}

```bash
# Enable debug mode
DEBUG=* yarn start:server

# Node.js inspector
node --inspect-brk apps/lfx-one/dist/lfx-one/server/server.mjs

# PM2 debug mode
pm2 start ecosystem.config.js --debug
```

## 📝 Log Analysis {#h_11f161678b}

### Client-Side Logs {#h_d9a2701763}

- **Browser Console**: Press F12, Console tab
- **Network Errors**: F12, Network tab, filter by errors
- **Service Worker**: F12, Application tab, Service Workers

### Server-Side Logs {#h_ceef2c4410}

```bash
# Development server logs
yarn start # Check terminal output

# Production PM2 logs
pm2 logs lfx-self-serve

# System logs (Linux)
journalctl -u nodejs-app

# Docker logs (if containerized)
docker logs container-name
```

## 🚨 Emergency Procedures {#h_c3e2f4e094}

### Complete Environment Reset {#h_75034bda5d}

```bash
# 1. Stop all processes
pm2 stop all

# 2. Clear all caches
ng cache clean
npx turbo clean
rm -rf node_modules yarn.lock

# 3. Reinstall dependencies
yarn install

# 4. Rebuild application
yarn build

# 5. Restart services
yarn start
```

### Database Connection Issues (if applicable) {#h_7209e2582a}

```bash
# Check microservice connectivity
curl -I $LFX_V2_SERVICE/livez

# Test NATS connection
# Check NATS_URL environment variable
echo $NATS_URL

# Verify network connectivity
ping your-microservice-host
```

## 📚 Getting Help {#h_2759f05d48}

### Documentation Links {#h_32aa6dd51b}

- **[Architecture Guide](./architecture.md)** - System overview
- **[Development Setup](../CLAUDE.md)** - Development environment
- **[E2E Testing Guide](./architecture/testing/e2e-testing.md)** - Testing procedures

### Support Channels {#h_e9c28045fa}

- **JIRA Project**: LFXV2 - Create tickets for bugs and issues
- **Architecture Questions**: Refer to architecture documentation
- **Environment Issues**: Check environment configuration guide

---

_This troubleshooting guide is specific to LFX One. For questions or additional issues, create a JIRA ticket using project key LFXV2._
