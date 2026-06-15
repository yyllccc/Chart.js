# Custom plugins

This guide walks through the Chart.js plugin system from the ground up. If you are looking for the reference on built-in plugin registration and configuration, see [Plugins](./plugins.md). Here we focus on writing your own plugins: the lifecycle hooks, the arguments each hook receives, and a series of progressively more advanced examples.

## Plugin lifecycle hooks

Every hook is called with three arguments: `(chart, args, options)`.

- **`chart`** — the `Chart` instance.
- **`args`** — a plain object carrying hook-specific data (documented below).
- **`options`** — the plugin options resolved from `options.plugins.{pluginId}`.

Hooks marked *cancelable* will abort the current pipeline when any plugin returns `false`.

### Installation and teardown

These hooks bracket the entire lifetime of a chart instance. They are called even for **disabled** plugins (where `options === false`), which makes them suitable for one-time setup that should always run.

| Hook | Args | Description |
|------|------|-------------|
| `install` | `{}` | Plugin is being installed on a chart instance. |
| `start` | `{}` | Plugin is starting (chart created or plugin re-enabled). |
| `stop` | `{}` | Plugin is stopping (chart destroyed or plugin disabled). |
| `uninstall` | `{}` | Plugin is being uninstalled after chart destruction. |

### Initialization

| Hook | Args | Description |
|------|------|-------------|
| `beforeInit` | `{}` | Before chart initialization. |
| `afterInit` | `{}` | After initialization, before the first update. |

### Update cycle

The update cycle runs whenever `chart.update()` is called (including the initial render). Hooks are fired in the order shown.

| Hook | Cancelable | Args | Description |
|------|:----------:|------|-------------|
| `beforeUpdate` | Yes | `{mode}` | Before update. Return `false` to skip this update entirely. |
| `reset` | | `{}` | During `chart.reset()`. |
| `beforeElementsUpdate` | | `{}` | Before elements are created. Used for data decimation. |
| `beforeDatasetsUpdate` | Yes | `{mode}` | Before datasets are updated. |
| `beforeDatasetUpdate` | Yes | `{index, meta, mode}` | Before a single dataset is updated. |
| `afterDatasetUpdate` | | `{index, meta, mode}` | After a single dataset is updated. |
| `afterDatasetsUpdate` | | `{mode}` | After all datasets are updated. |
| `afterUpdate` | | `{mode}` | After chart update, before rendering begins. |

### Layout

| Hook | Cancelable | Args | Description |
|------|:----------:|------|-------------|
| `beforeLayout` | Yes | `{}` | Before layout calculation. |
| `afterLayout` | | `{}` | After layout is complete. |

### Scale updates

These hooks fire once **per scale**. Access the scale via `args.scale`.

| Hook | Args | Description |
|------|------|-------------|
| `beforeDataLimits` | `{scale}` | Before the scale computes its data limits. |
| `afterDataLimits` | `{scale}` | After data limits are computed. |
| `beforeBuildTicks` | `{scale}` | Before the scale generates ticks. |
| `afterBuildTicks` | `{scale}` | After ticks are generated. |

### Rendering

The rendering pipeline runs on every animation frame. Use these hooks to draw custom content on the canvas.

| Hook | Cancelable | Args | Description |
|------|:----------:|------|-------------|
| `beforeRender` | Yes | `{}` | Before rendering starts. |
| `beforeDraw` | Yes | `{}` | Before drawing each frame. This is the most commonly used hook for custom drawing. |
| `beforeDatasetsDraw` | Yes | `{}` | Before datasets are drawn. |
| `beforeDatasetDraw` | Yes | `{index, meta}` | Before a single dataset is drawn. |
| `afterDatasetDraw` | | `{index, meta}` | After a single dataset is drawn. |
| `afterDatasetsDraw` | | `{}` | After all datasets are drawn. |
| `afterDraw` | | `{}` | After the chart is fully drawn. |
| `afterRender` | | `{}` | After rendering and animation are complete. |

:::tip
Use `beforeDraw` to draw **behind** datasets, and `afterDraw` or `afterDatasetsDraw` to draw **on top of** datasets.
:::

### Event handling

Events flow through plugins before and after the built-in interaction handlers (tooltip, hover, etc.) process them.

| Hook | Cancelable | Args | Description |
|------|:----------:|------|-------------|
| `beforeEvent` | Yes | `{event, replay, inChartArea, changed}` | Before the event is consumed. Return `false` to discard the event. |
| `afterEvent` | | `{event, replay, inChartArea, changed}` | After the event is consumed. Set `args.changed = true` to request a re-render. |

The `events` property on the plugin object controls which browser events are forwarded. The default is `['mousemove', 'mouseout', 'click', 'touchstart', 'touchmove']`.

### Miscellaneous

| Hook | Args | Description |
|------|------|-------------|
| `resize` | `{size}` | After the chart is resized. |
| `beforeDestroy` | `{}` | Before the chart is destroyed. |
| `afterDestroy` | `{}` | After the chart is destroyed. |

## Example 1 — debug watermark

The simplest possible plugin: draw text in the corner of the canvas on every frame. This is a good starting point to verify your plugin is wired up correctly.

```javascript
const debugWatermark = {
  id: 'debugWatermark',

  afterDraw(chart, args, options) {
    const {ctx} = chart;
    ctx.save();
    ctx.font = '12px monospace';
    ctx.fillStyle = options.color || 'rgba(0, 0, 0, 0.3)';
    ctx.textAlign = 'right';
    ctx.fillText(options.text || 'Chart.js', chart.width - 8, chart.height - 8);
    ctx.restore();
  },

  defaults: {
    color: 'rgba(0, 0, 0, 0.3)',
    text: 'Chart.js'
  }
};
```

Usage:

```javascript
const chart = new Chart(ctx, {
  type: 'bar',
  data: data,
  options: {
    plugins: {
      debugWatermark: {
        text: 'DRAFT',
        color: 'rgba(255, 0, 0, 0.15)'
      }
    }
  },
  plugins: [debugWatermark]
});
```

Two things to note:

1. Always wrap canvas state changes in `ctx.save()` / `ctx.restore()` to avoid leaking styles to other drawing operations.
2. The `defaults` object provides fallback values. Users override them through `options.plugins.debugWatermark`.

## Example 2 — highlight clicked bar

This example demonstrates how to combine **event handling** with **custom drawing**. When the user clicks a bar, it gets a colored overlay. Clicking elsewhere clears the selection.

The key concepts:

- `afterEvent` captures click events and determines which bar was hit using `chart.getElementsAtEventForMode()`.
- `afterDatasetsDraw` draws the highlight on top of the datasets.
- `args.changed = true` triggers a re-render so the highlight appears immediately.

```javascript
const barHighlight = {
  id: 'barHighlight',

  afterEvent(chart, args, options) {
    const event = args.event;

    if (event.type !== 'click') {
      return;
    }

    // Find which element was clicked
    const elements = chart.getElementsAtEventForMode(
      event,
      'nearest',
      {intersect: true},
      false
    );

    if (elements.length > 0) {
      const {datasetIndex, index} = elements[0];
      // Store selection on the plugin state (attached to the chart)
      chart._barHighlight = {datasetIndex, index};
    } else {
      // Click outside any bar — clear selection
      chart._barHighlight = null;
    }

    // Request a re-render
    args.changed = true;
  },

  afterDatasetsDraw(chart, args, options) {
    const selection = chart._barHighlight;
    if (!selection) {
      return;
    }

    const meta = chart.getDatasetMeta(selection.datasetIndex);
    const bar = meta.data[selection.index];
    if (!bar) {
      return;
    }

    const {ctx} = chart;
    ctx.save();
    ctx.fillStyle = options.highlightColor || 'rgba(255, 200, 0, 0.4)';
    ctx.strokeStyle = options.highlightBorderColor || 'rgba(255, 160, 0, 1)';
    ctx.lineWidth = options.highlightBorderWidth || 2;
    // bar.x, bar.y, bar.width, bar.base are the bar geometry properties
    const {x, y, width, base} = bar;
    const halfWidth = width / 2;
    ctx.fillRect(x - halfWidth, y, width, base - y);
    ctx.strokeRect(x - halfWidth, y, width, base - y);
    ctx.restore();
  },

  defaults: {
    highlightColor: 'rgba(255, 200, 0, 0.4)',
    highlightBorderColor: 'rgba(255, 160, 0, 1)',
    highlightBorderWidth: 2
  }
};
```

:::warning
Storing state directly on `chart` (e.g. `chart._barHighlight`) is a quick approach for simple plugins. For production plugins, see [Managing state](#managing-state) below for a cleaner pattern.
:::

## Example 3 — custom hover detail card

The built-in tooltip is rendered on the canvas and has limited HTML customization. For a fully custom popup (DOM-based card with rich content), use a plugin that creates and positions an HTML element on hover.

This plugin creates a `<div>` element, positions it next to the hovered data point, and removes it on mouse-out.

```javascript
const detailCard = {
  id: 'detailCard',
  _card: null,

  install(chart, args, options) {
    // Create the DOM element once
    const card = document.createElement('div');
    card.style.cssText = `
      position: absolute;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.15s ease;
      background: #fff;
      border: 1px solid #ddd;
      border-radius: 6px;
      padding: 8px 12px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
      font-size: 13px;
      line-height: 1.5;
      z-index: 100;
    `;
    chart.canvas.parentNode.appendChild(card);
    this._card = card;
  },

  uninstall(chart) {
    if (this._card && this._card.parentNode) {
      this._card.parentNode.removeChild(this._card);
    }
    this._card = null;
  },

  afterEvent(chart, args, options) {
    const event = args.event;
    const card = this._card;

    if (event.type === 'mouseout') {
      card.style.opacity = '0';
      return;
    }

    const elements = chart.getElementsAtEventForMode(
      event,
      'nearest',
      {intersect: true},
      false
    );

    if (elements.length === 0) {
      card.style.opacity = '0';
      return;
    }

    const {datasetIndex, index} = elements[0];
    const meta = chart.getDatasetMeta(datasetIndex);
    const element = meta.data[index];
    const dataset = chart.data.datasets[datasetIndex];
    const label = chart.data.labels[index];
    const value = dataset.data[index];

    // Use the callback from options if provided, otherwise render default content
    if (typeof options.render === 'function') {
      card.innerHTML = options.render({label, value, dataset, datasetIndex, index});
    } else {
      card.innerHTML = `<strong>${label}</strong><br/>${dataset.label}: ${value}`;
    }

    // Position the card relative to the chart container
    const canvasRect = chart.canvas.getBoundingClientRect();
    const containerRect = chart.canvas.parentNode.getBoundingClientRect();
    const offsetX = canvasRect.left - containerRect.left;
    const offsetY = canvasRect.top - containerRect.top;

    card.style.left = (offsetX + element.x + 10) + 'px';
    card.style.top = (offsetY + element.y - 20) + 'px';
    card.style.opacity = '1';

    args.changed = true;
  },

  defaults: {
    render: null
  }
};
```

Usage with a custom render callback:

```javascript
const chart = new Chart(ctx, {
  type: 'bar',
  data: data,
  options: {
    plugins: {
      detailCard: {
        render: ({label, value, dataset}) => `
          <div style="color: ${dataset.backgroundColor}">
            <strong>${label}</strong>
          </div>
          <div>Sales: <b>${value.toLocaleString()}</b> units</div>
          <div style="color: #999; font-size: 11px">Click for details</div>
        `
      }
    }
  },
  plugins: [detailCard]
});
```

:::warning
The chart canvas container (`chart.canvas.parentNode`) must have `position: relative` (or `absolute` / `fixed`) for the absolute positioning to work correctly.
:::

## Example 4 — chart area background zones

This example draws colored background zones behind the datasets based on the Y-axis value ranges. It is useful for dashboards that need to visually indicate threshold ranges (e.g. green = normal, yellow = warning, red = critical).

The plugin uses `beforeDatasetsDraw` so the zones are painted **behind** the data.

```javascript
const backgroundZones = {
  id: 'backgroundZones',

  beforeDatasetsDraw(chart, args, options) {
    const {ctx, chartArea: {left, top, right, bottom}, scales} = chart;
    const yScale = scales[options.scale] || scales.y || Object.values(scales).find(s => s.axis === 'y');

    if (!yScale) {
      return;
    }

    const zones = options.zones || [];
    ctx.save();

    for (const zone of zones) {
      const yTop = yScale.getPixelForValue(zone.from);
      const yBottom = yScale.getPixelForValue(zone.to);
      const clampedTop = Math.max(top, Math.min(yTop, bottom));
      const clampedBottom = Math.max(top, Math.min(yBottom, bottom));

      ctx.fillStyle = zone.color;
      ctx.fillRect(left, clampedTop, right - left, clampedBottom - clampedTop);

      // Optional label
      if (zone.label) {
        ctx.fillStyle = zone.labelColor || '#333';
        ctx.font = zone.labelFont || '12px sans-serif';
        ctx.textAlign = 'left';
        ctx.textBaseline = 'top';
        ctx.fillText(zone.label, left + 6, clampedTop + 4);
      }
    }

    ctx.restore();
  },

  defaults: {
    scale: 'y',
    zones: []
  }
};
```

Usage:

```javascript
const chart = new Chart(ctx, {
  type: 'line',
  data: data,
  options: {
    plugins: {
      backgroundZones: {
        zones: [
          {from: 0, to: 30, color: 'rgba(255, 0, 0, 0.08)', label: 'Critical', labelColor: '#c00'},
          {from: 30, to: 70, color: 'rgba(255, 200, 0, 0.08)', label: 'Warning', labelColor: '#b80'},
          {from: 70, to: 100, color: 'rgba(0, 180, 0, 0.08)', label: 'Normal', labelColor: '#080'}
        ]
      }
    }
  },
  plugins: [backgroundZones]
});
```

## Managing state

For production-quality plugins, avoid attaching ad-hoc properties to the chart object. Chart.js provides a built-in mechanism for plugin state via `chart.$plugins`, but a more portable pattern is to use a `Map` keyed by chart instance.

```javascript
const pluginState = new WeakMap();

const myPlugin = {
  id: 'myPlugin',

  start(chart, args, options) {
    pluginState.set(chart, {
      selectedIndex: null,
      hoverIndex: null
    });
  },

  stop(chart) {
    pluginState.delete(chart);
  },

  afterEvent(chart, args, options) {
    const state = pluginState.get(chart);
    if (!state) {
      return;
    }
    // Use state.selectedIndex, etc.
  }
};
```

Using a `WeakMap` ensures the state is garbage-collected when the chart instance is destroyed, even if `stop` is not called.

## Cancelling hooks

Hooks marked as *cancelable* in the [reference table](#plugin-lifecycle-hooks) will stop the pipeline when any plugin returns `false`. This is useful for conditionally preventing updates or renders.

```javascript
const throttleRender = {
  id: 'throttleRender',

  beforeRender(chart) {
    // Skip rendering if the chart is not visible
    if (chart.canvas.offsetParent === null) {
      return false;
    }
  }
};
```

:::warning
Only `before*` hooks are cancelable. Returning `false` from an `after*` hook has no effect.
:::

## Plugin options and defaults

Plugin options live under `options.plugins.{pluginId}` in the chart config. Default values are declared on the plugin object itself:

```javascript
const myPlugin = {
  id: 'myPlugin',

  beforeDraw(chart, args, options) {
    // `options` is the resolved object, merged from defaults + user config
    const color = options.color; // 'red' unless overridden
  },

  defaults: {
    color: 'red',
    enabled: true
  }
};
```

Users override defaults per chart:

```javascript
new Chart(ctx, {
  options: {
    plugins: {
      myPlugin: {
        color: 'blue'     // overrides the default 'red'
      }
    }
  },
  plugins: [myPlugin]
});
```

To **disable** a plugin for a specific chart, set its options to `false`:

```javascript
new Chart(ctx, {
  options: {
    plugins: {
      myPlugin: false     // disabled for this instance only
    }
  }
});
```

## TypeScript

If your plugin is written in TypeScript or ships type definitions, augment `PluginOptionsByType` so that options are type-checked:

```typescript
import {ChartType, Plugin} from 'chart.js';

declare module 'chart.js' {
  interface PluginOptionsByType<TType extends ChartType> {
    barHighlight?: {
      highlightColor?: string;
      highlightBorderColor?: string;
      highlightBorderWidth?: number;
    }
  }
}
```

## Performance tips

- **Prefer `afterDraw` over `afterDatasetsDraw`** when you only need to draw once per frame, not once per dataset.
- **Avoid DOM manipulation in render hooks.** `beforeDraw` and `afterDraw` fire on every animation frame. Creating or updating DOM elements in these hooks will cause layout thrashing. Use event hooks (`afterEvent`) for DOM-based interactions.
- **Use `ctx.save()` / `ctx.restore()`** to isolate canvas state. Forgetting to restore is the most common source of visual bugs.
- **Throttle expensive computations.** If your plugin does heavy work in `afterEvent`, consider debouncing or only processing when `args.inChartArea` is `true`.
- **Set `args.changed = true` sparingly.** Every time you set this flag, Chart.js schedules a full re-render. Only set it when the visual output actually needs to change.

## Further reading

- [Plugins](./plugins.md) — registration, configuration, and the core API reference
- [Publishing an extension](./publishing.md) — packaging and distributing your plugin
- [Plugin samples](../../samples/plugins/chart-area-border.md) — interactive examples in the samples gallery
- [TypeDoc: Plugin interface](../api/interfaces/Plugin) — full API reference for all hooks
