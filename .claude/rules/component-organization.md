---
title: Component Organization Pattern
description: Angular component organization pattern — signal initialization, structure
  order, model signals, DELETE → CREATE rule
published: true
audience: everyone
service_agent: disabled
copilot: disabled
sales_agent: disabled
---
# Component Organization Pattern {#h_85d9fb82bf}

When creating Angular components with signals and computed values, follow this structure:

## 1. WritableSignals - Initialize directly for simple values {#h_1851a4cf9c}

Simple WritableSignals with basic initial values should be initialized inline:

```typescript
export class MyComponent {
  // Simple WritableSignals - initialize directly
  public loading = signal(false);
  public count = signal(0);
  public name = signal('');
  public items = signal<string[]>([]);
}
```

## 2. Model Signals - Use for two-way binding {#h_4f61b63e71}

For properties that require two-way binding (e.g., dialog visibility, form values), use `model()` instead of `signal()`:

```typescript
import { model } from '@angular/core';

export class MyComponent {
  // Two-way binding properties - use model()
  public visible = model(false);
  public selectedValue = model<string>('');
}
```

In templates, model signals can use the `[(ngModel)]`-style two-way binding syntax:

```html
<!-- Two-way binding with model() - cleaner syntax -->
<p-dialog [(visible)]="visible">...</p-dialog>

<!-- Regular signals would require split binding -->
<p-dialog [visible]="visible()" (visibleChange)="visible.set($event)">...</p-dialog>
```

## 3. Computed/toSignal - Use private init functions for complex logic {#h_c487c02123}

Computed signals and toSignal conversions with complex logic should use private initializer functions:

```typescript
export class MyComponent {
  // Simple WritableSignals - direct initialization
  public loading = signal(false);
  public searchTerm = signal('');

  // Complex computed/toSignal - use private init functions
  public filteredItems: Signal<Item[]> = this.initFilteredItems();
  public dataFromServer: Signal<Data[]> = this.initDataFromServer();

  // Private initializer functions at the bottom of the class
  private initFilteredItems(): Signal<Item[]> {
    return computed(() => {
      const term = this.searchTerm().toLowerCase();
      return this.items().filter((item) => item.name.toLowerCase().includes(term));
    });
  }

  private initDataFromServer(): Signal<Data[]> {
    return toSignal(
      toObservable(this.event).pipe(
        filter((event) => !!event?.id),
        switchMap((event) => this.service.getData(event.id)),
        catchError(() => of([] as Data[]))
      ),
      { initialValue: [] as Data[] }
    );
  }
}
```

## 4. Component structure order {#h_baca7ba889}

1. Private injections (with `readonly`)
2. Public fields from inputs/dialog data (with `readonly`)
3. Forms
4. Model signals for two-way binding (`model()`)
5. Simple WritableSignals (direct initialization)
6. Complex computed/toSignal signals (via private init functions)
7. Constructor
8. Public methods
9. Protected methods
10. Private initializer functions (grouped together)
11. Other private helper methods

## 5. Interfaces belong in the shared package {#h_a2d8b40017}

All interfaces, even component-specific ones, should be defined in `@lfx-one/shared/interfaces`. This ensures:

- Consistent type definitions across the codebase
- Reusability if the interface is needed elsewhere later
- Clear separation of type definitions from implementation

```typescript
// Don't define interfaces locally in components
interface RelativeDateInfo {
  text: string;
  color: string;
}

// Import from shared package
import { RelativeDateInfo } from '@lfx-one/shared/interfaces';
```

## 6. Do NOT flag these as issues {#h_6ba1d773e0}

- **`ChangeDetectionStrategy.OnPush`** is NOT required. With zoneless change detection and signals, OnPush is unnecessary. Do not flag its absence.
- **`standalone: true`** is NOT required on components, directives, or pipes. Angular defaults components, directives, and pipes to standalone. Do not flag its absence.

## 7. DELETE → CREATE for full component replacement {#h_0147c33a66}

When _fully replacing_ a component (architectural rewrite, breaking API change, or change in core responsibilities), delete the old file and create the new one. The intent change is clearer in review than a sprawling in-place rewrite.

Does **not** apply to:

- Small tweaks, bug fixes, or cosmetic changes — edit in place
- Refactors that preserve the public API — edit in place
- Renames or moves — use `git mv` (preserves blame continuity), then edit

For borderline cases, prefer in-place edits — they keep `git blame` and review history more useful.
