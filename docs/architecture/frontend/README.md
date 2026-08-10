---
title: Frontend Architecture
description: ''
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# Frontend Architecture {#h_03086b6dc9}

## 🎨 Overview {#h_72e454deef}

The LFX One frontend is built with Angular 20 using stable zoneless change detection, Angular Signals for state management, and a comprehensive design system based on PrimeNG and Tailwind CSS.

## 🏗 Architecture Components {#h_e658f3cf09}

### Core Framework {#h_5710ac6a49}

- **Angular 20** with stable zoneless change detection
- **Angular Signals** for reactive state management (preferred over RxJS)
- **Server-Side Rendering (SSR)** with AngularNodeAppEngine
- **Standalone Components** with explicit imports

### UI System {#h_4743e5f2e5}

- **PrimeNG 20** with custom LFX UI Core preset
- **Tailwind CSS v3** with PrimeUI plugin integration
- **CSS Layers** architecture for optimal style cascade
- **LFX Tools** web component for platform navigation

### State Management {#h_1bec77bd6b}

- **Angular Signals** for component and service state
- **Service-based patterns** with computed signals
- **Reactive data flow** without Zone.js dependency

## 📋 Documentation Sections {#h_567c4a30b5}

### Persona × Lens Content Matrix {#h_f69a671809}

See which sidebar links and pages each persona can access in each lens, plus route guard wiring.

### Angular Patterns {#h_e045e3dc45}

Learn about Angular 20 features, zoneless change detection, and SSR configuration.

### Component Architecture {#h_ca5f0b069a}

Understand PrimeNG wrapper components, layout patterns, and component hierarchy.

### Styling System {#h_5ca760e171}

Explore CSS layers, Tailwind configuration, and LFX UI Core integration.

### State Management {#h_4e32a64550}

Master Angular Signals patterns and service-based state management.

### Performance {#h_35d89d2f48}

Discover SSR benefits, build optimizations, and performance strategies.

## 🚀 Key Features {#h_bb63548c81}

- **Zoneless Change Detection**: Better performance without Zone.js
- **Signal-First Architecture**: Reactive programming with Angular Signals
- **Component Wrapper System**: Abstracted PrimeNG components for consistency
- **Design System Integration**: LFX UI Core with custom theming
- **Modern Development**: TypeScript strict mode, ESLint, Prettier

## 🔗 Quick Links {#h_1d9954a3d1}

- [Getting Started Guide](../../../CLAUDE.md#angular-19-development-patterns)
- [Component Development Checklist](./component-architecture.md#development-checklist)
- [Styling Guidelines](./styling-system.md#styling-guidelines)
