# Writing Custom Plugins

[Plugins](./plugins.md) are the recommended way to add custom behaviour to a chart: drawing extra layers, reacting to interactions, or wiring the chart up to the rest of your dashboard. That page covers how to *register*, *configure*, and *disable* plugins. This guide is the companion to it and focuses on **how to build one**: the lifecycle hooks you can tap into, and a set of worked examples that grow from a few lines to a fully interactive widget.

If you have not registered a plugin before, read [Plugins](./plugins.md) first. Everything below assumes you know how a plugin is attached to a chart and how its options are scoped under `options.plugins.<id>`.

## Anatomy of a plugin

A plugin is a plain object. The only required field is a unique `id`; every other field is an optional lifecycle hook or a `defaults` block.

```javascript
const myPlugin = {
  // Unique id, used to scope options under options.plugins.myPlugin
  id: 'myPlugin',

  // Default options, merged with whatever the user passes
  defaults: {
    color: 'red',
  },

  // A lifecycle hook (see the table below for the full list)
  afterDraw(chart, args, options) {
    // chart   -> the Chart instance
    // args    -> hook-specific arguments (may be empty)
    // options -> resolved options for this plugin (defaults + user values)
  },
};
```

Every hook receives the same three arguments:

| Argument  | Description                                                                                 |
| --------- | ------------------------------------------------------------------------------------------- |
| `chart`   | The chart instance the hook is firing for.                                                  |
| `args`    | An object with hook-specific data (for example `{ event }` or `{ scale }`). Empty for many. |
| `options` | The plugin's resolved options: `defaults` merged with `options.plugins.<id>`.               |

:::tip
A single plugin object is shared across every chart it is attached to. **Never store per-chart state on the plugin object itself** — keep it on the chart instance (for example `chart.$myPlugin = {}` in `afterInit`) and clean it up in `afterDestroy`. Example 2 below relies on this.
:::

## The plugin lifecycle

Hooks fire in a fixed order across the chart's life: it is **installed**, **initialized**, then repeatedly **updated** / **laid out** / **rendered**, **events** are dispatched, and finally it is **destroyed**. The flowcharts on the [Plugins](./plugins.md#plugin-core-api) page show each phase visually; the tables below list every hook, when it fires, what `args` it gets, and whether it is cancelable.

A hook marked **cancelable** can return `false` to abort the rest of that phase. In general the `before*` hooks are cancelable and the matching `after*` hook is then skipped. Returning `false` from a non-cancelable hook has no effect.

### Install and teardown

These bookend the chart's life. `install` and `uninstall` fire **even for disabled plugins** (`options === false`), which makes them the right place to set up things that must exist regardless of configuration.

| Hook        | Fires                                                                | `args` | Cancelable |
| ----------- | -------------------------------------------------------------------- | ------ | ---------- |
| `install`   | When the plugin is installed for the chart (also when disabled).     | —      | No         |
| `start`     | When the plugin starts: chart created, or plugin re-enabled.         | —      | No         |
| `stop`      | When the plugin stops: chart destroyed, or plugin disabled.          | —      | No         |
| `uninstall` | After the chart is destroyed, on every installed plugin (incl. off). | —      | No         |

### Initialization

| Hook         | Fires                                                       | `args` | Cancelable |
| ------------ | ----------------------------------------------------------- | ------ | ---------- |
| `beforeInit` | Before the chart is initialized.                            | —      | No         |
| `afterInit`  | After the chart is initialized, before the first update.    | —      | No         |

`afterInit` runs exactly once and is the canonical place to allocate per-chart state.

### Update

| Hook                   | Fires                                                                 | `args`                          | Cancelable |
| ---------------------- | --------------------------------------------------------------------- | ------------------------------- | ---------- |
| `beforeUpdate`         | Before the chart updates.                                             | `{ mode }`                      | Yes        |
| `beforeElementsUpdate` | During update, before any elements are created (used for decimation). | —                               | No         |
| `reset`                | When the chart is reset (e.g. before an animated update).             | —                               | No         |
| `beforeDatasetsUpdate` | Before all datasets are updated.                                      | `{ mode }`                      | Yes        |
| `beforeDatasetUpdate`  | Before each dataset is updated.                                       | `{ index, meta, mode }`         | Yes        |
| `afterDatasetUpdate`   | After each dataset is updated.                                        | `{ index, meta, mode }`         | No         |
| `afterDatasetsUpdate`  | After all datasets are updated.                                       | `{ mode }`                      | No         |
| `afterUpdate`          | After the chart updates, before rendering.                            | `{ mode }`                      | No         |

### Layout

| Hook           | Fires                          | `args` | Cancelable |
| -------------- | ------------------------------ | ------ | ---------- |
| `beforeLayout` | Before the chart is laid out.  | —      | Yes        |
| `afterLayout`  | After the chart is laid out.   | —      | No         |

### Scale

These run **once per scale** during the update, so read `args.scale` to know which one.

| Hook               | Fires                                  | `args`        | Cancelable |
| ------------------ | -------------------------------------- | ------------- | ---------- |
| `beforeDataLimits` | Before a scale's data limits are set.  | `{ scale }`   | No         |
| `afterDataLimits`  | After a scale's data limits are set.   | `{ scale }`   | No         |
| `beforeBuildTicks` | Before a scale builds its ticks.       | `{ scale }`   | No         |
| `afterBuildTicks`  | After a scale builds its ticks.        | `{ scale }`   | No         |

### Render

This is where most visual plugins do their work. Draw **behind** the data in a `before*` hook and **on top** of it in an `after*` hook.

| Hook                 | Fires                                                       | `args`           | Cancelable |
| -------------------- | ----------------------------------------------------------- | ---------------- | ---------- |
| `beforeRender`       | Before the chart is rendered.                               | —                | Yes        |
| `beforeDraw`         | Before drawing, on every animation frame.                   | —                | Yes        |
| `beforeDatasetsDraw` | Before any dataset is drawn.                                | —                | Yes        |
| `beforeDatasetDraw`  | Before each dataset is drawn (datasets draw in reverse).    | `{ index, meta }`| Yes        |
| `afterDatasetDraw`   | After each dataset is drawn.                                | `{ index, meta }`| No         |
| `afterDatasetsDraw`  | After all datasets are drawn.                               | —                | No         |
| `afterDraw`          | After the whole chart is drawn.                             | —                | No         |
| `afterRender`        | After the chart is rendered and the animation completes.    | —                | No         |

### Events

| Hook          | Fires                                | `args`                                                | Cancelable                      |
| ------------- | ------------------------------------ | ----------------------------------------------------- | ------------------------------- |
| `beforeEvent` | Before an event is handled.          | `{ event, replay, inChartArea, changed }`             | Yes (return `false` to discard) |
| `afterEvent`  | After an event has been handled.     | `{ event, replay, inChartArea, changed }`             | No                              |

By default a plugin only receives `['mousemove', 'mouseout', 'click', 'touchstart', 'touchmove']`. To listen for more (for example `mouseenter`/`mouseleave`), declare them on the plugin:

```javascript
const myPlugin = {
  id: 'myPlugin',
  events: ['mousemove', 'mouseout', 'click', 'mouseenter', 'mouseleave'],
  afterEvent(chart, args) { /* ... */ },
};
```

If your event handler changes something that needs a redraw, set `args.changed = true` rather than calling `chart.render()` yourself. The built-in tooltip uses exactly this mechanism. Example 2 relies on it.

### Resize and destroy

| Hook            | Fires                                       | `args`                       | Cancelable |
| --------------- | ------------------------------------------- | ---------------------------- | ---------- |
| `resize`        | After the chart is resized.                 | `{ size: { width, height } }`| No         |
| `beforeDestroy` | Before the chart is destroyed.              | —                            | No         |
| `afterDestroy`  | After the chart is destroyed.               | —                            | No         |

:::warning
The old `destroy` hook is deprecated as of version 3.7.0. Use `afterDestroy` to release anything you allocated in `afterInit`.
:::

### Choosing the right hook

| Goal                                            | Hook to use                              |
| ----------------------------------------------- | ---------------------------------------- |
| Draw a background behind the data               | `beforeDraw` / `beforeDatasetsDraw`      |
| Draw an overlay on top of the data              | `afterDatasetsDraw` / `afterDraw`        |
| React to clicks, hovers, taps                   | `afterEvent`                             |
| Allocate per-chart state                        | `afterInit`                              |
| Release per-chart state / DOM nodes             | `afterDestroy`                           |
| Transform data before elements are built        | `beforeElementsUpdate`                   |

## Example 1: a threshold line

The simplest useful plugin draws something using the chart's scales. This one draws a horizontal target line across the plot area — handy on a dashboard for marking a goal or limit. It introduces `defaults`, reading `options`, and drawing with the canvas context and a scale.

We draw in `afterDatasetsDraw` so the line sits *on top* of the bars.

```javascript
const thresholdLine = {
  id: 'thresholdLine',
  defaults: {
    value: 0,
    color: 'rgba(255, 99, 132, 0.8)',
    width: 2,
    dash: [6, 6],
  },
  afterDatasetsDraw(chart, args, options) {
    const {ctx, chartArea: {left, right}, scales: {y}} = chart;
    if (!y) {
      return;
    }
    const yPixel = y.getPixelForValue(options.value);

    ctx.save();
    ctx.beginPath();
    ctx.lineWidth = options.width;
    ctx.strokeStyle = options.color;
    ctx.setLineDash(options.dash);
    ctx.moveTo(left, yPixel);
    ctx.lineTo(right, yPixel);
    ctx.stroke();
    ctx.restore();
  },
};
```

Attach it and set the threshold through the scoped options:

```javascript
const chart = new Chart(ctx, {
  type: 'bar',
  data,
  options: {
    plugins: {
      thresholdLine: {
        value: 80,
      },
    },
  },
  plugins: [thresholdLine],
});
```

:::tip
Always wrap canvas mutations in `ctx.save()` / `ctx.restore()`. Otherwise the line dash, stroke style, etc. leak into whatever Chart.js draws next. The [Chart Area Border](../samples/plugins/chart-area-border.md) and [Quadrants](../samples/plugins/quadrants.md) samples follow the same pattern.
:::

## Example 2: click a bar to highlight it and show details

Now the first interaction from the brief: clicking a bar segment highlights it and shows its details in a side panel. This pulls together several pieces of the lifecycle:

- `afterInit` / `afterDestroy` to hold the current selection on the chart instance.
- `afterEvent` to detect the click and resolve which bar was hit, via [`getElementsAtEventForMode`](../api/classes/Chart.md#getelementsateventformode).
- `afterDatasetsDraw` to draw the highlight overlay.
- `args.changed = true` to ask Chart.js to redraw after the click.

```javascript
const clickHighlight = {
  id: 'clickHighlight',
  defaults: {
    // id of an external element where the selected segment's details are rendered
    detailsContainerId: null,
    ringColor: 'rgba(0, 0, 0, 0.85)',
    ringWidth: 2,
  },

  // A plugin object is shared between charts, so the selection lives on the
  // chart instance, not on the plugin.
  afterInit(chart) {
    chart.$clickHighlight = {datasetIndex: null, index: null};
  },

  afterEvent(chart, args, options) {
    if (args.event.type !== 'click') {
      return;
    }
    const native = args.event.native;
    if (!native) {
      return;
    }

    // 'nearest' + intersect:true returns the single bar under the pointer,
    // which is what we want for an individual (stacked) segment.
    const items = chart.getElementsAtEventForMode(native, 'nearest', {intersect: true}, true);
    const state = chart.$clickHighlight;

    if (items.length) {
      state.datasetIndex = items[0].datasetIndex;
      state.index = items[0].index;
    } else {
      // Clicked on empty space: clear the selection.
      state.datasetIndex = null;
      state.index = null;
    }

    renderDetails(chart, state, options);

    // Ask Chart.js for a redraw so the overlay is updated.
    args.changed = true;
  },

  afterDatasetsDraw(chart, args, options) {
    const state = chart.$clickHighlight;
    if (state.index === null) {
      return;
    }
    const meta = chart.getDatasetMeta(state.datasetIndex);
    const bar = meta.data[state.index];
    if (!bar) {
      return;
    }
    const {left, top, right, bottom} = barBounds(bar);

    const {ctx} = chart;
    ctx.save();
    ctx.lineWidth = options.ringWidth;
    ctx.strokeStyle = options.ringColor;
    ctx.strokeRect(left, top, right - left, bottom - top);
    ctx.restore();
  },

  afterDestroy(chart) {
    delete chart.$clickHighlight;
  },
};

// Resolve a bar's bounding box regardless of orientation. Mirrors how
// Chart.js computes bar bounds internally.
function barBounds(bar) {
  const {x, y, base, width, height} = bar.getProps(['x', 'y', 'base', 'width', 'height'], true);
  if (bar.horizontal) {
    const half = height / 2;
    return {left: Math.min(x, base), right: Math.max(x, base), top: y - half, bottom: y + half};
  }
  const half = width / 2;
  return {left: x - half, right: x + half, top: Math.min(y, base), bottom: Math.max(y, base)};
}

function renderDetails(chart, state, options) {
  if (!options.detailsContainerId) {
    return;
  }
  const container = document.getElementById(options.detailsContainerId);
  if (!container) {
    return;
  }
  if (state.index === null) {
    container.textContent = '';
    return;
  }
  const dataset = chart.data.datasets[state.datasetIndex];
  const label = chart.data.labels[state.index];
  const value = dataset.data[state.index];
  container.textContent = `${dataset.label} — ${label}: ${value}`;
}
```

Add an empty element for the details and point the plugin at it:

```html
<div id="bar-details"></div>
```

```javascript
const chart = new Chart(ctx, {
  type: 'bar',
  data,
  options: {
    plugins: {
      clickHighlight: {
        detailsContainerId: 'bar-details',
      },
    },
  },
  plugins: [clickHighlight],
});
```

:::tip
If you would rather reuse the built-in active styling (`hoverBackgroundColor`, `hoverBorderColor`, …) than draw your own overlay, replace the `afterDatasetsDraw` hook with a call to [`chart.setActiveElements([{datasetIndex, index}])`](../samples/advanced/programmatic-events.md) in `afterEvent`. To also fade the unselected bars, iterate the other elements in `afterDatasetsDraw` and paint a semi-transparent rectangle over each.
:::

## Example 3: a custom HTML tooltip on hover

The second interaction from the brief: a custom popup that follows the cursor on hover. We build it as an HTML element (so its content can be arbitrary markup) and drive it from `afterEvent`. `mousemove` and `mouseout` are in the default event set, so no `events` override is needed.

:::tip
For most tooltip customization the supported entry point is the tooltip plugin's external handler — `options.plugins.tooltip.external` — documented under [Tooltip](../configuration/tooltip.md) with a runnable [HTML tooltip sample](../samples/tooltip/html.md). The plugin below achieves the same result through the event hooks and doubles as an `afterEvent` example; pick whichever fits your codebase.
:::

```javascript
const htmlTooltip = {
  id: 'htmlTooltip',
  defaults: {
    className: 'chartjs-html-tooltip',
  },

  afterEvent(chart, args, options) {
    const {type, native} = args.event;
    const popup = getOrCreatePopup(chart, options);

    if (type === 'mouseout' || !native) {
      popup.style.opacity = '0';
      return;
    }

    // 'index' + intersect:false gives every dataset at the hovered position,
    // even when the pointer is not exactly over a bar.
    const items = chart.getElementsAtEventForMode(native, 'index', {intersect: false}, true);
    if (!items.length) {
      popup.style.opacity = '0';
      return;
    }

    const index = items[0].index;
    const title = chart.data.labels[index];
    const rows = chart.data.datasets
      .map(dataset => `<div>${dataset.label}: <b>${dataset.data[index]}</b></div>`)
      .join('');
    popup.innerHTML = `<div class="title">${title}</div>${rows}`;

    // The popup is position:fixed, so use the pointer's viewport coordinates.
    popup.style.left = native.clientX + 'px';
    popup.style.top = native.clientY + 'px';
    popup.style.opacity = '1';
  },

  afterDestroy(chart) {
    const popup = chart.$htmlTooltip;
    if (popup) {
      popup.remove();
      delete chart.$htmlTooltip;
    }
  },
};

function getOrCreatePopup(chart, options) {
  if (chart.$htmlTooltip) {
    return chart.$htmlTooltip;
  }
  const popup = document.createElement('div');
  popup.className = options.className;
  Object.assign(popup.style, {
    position: 'fixed',
    pointerEvents: 'none',
    transform: 'translate(12px, 12px)',
    background: 'rgba(0, 0, 0, 0.8)',
    color: '#fff',
    padding: '6px 8px',
    borderRadius: '4px',
    font: '12px sans-serif',
    opacity: '0',
    transition: 'opacity 0.15s ease',
    zIndex: '10',
  });
  document.body.appendChild(popup);
  chart.$htmlTooltip = popup;
  return popup;
}
```

Disable the built-in tooltip so the two do not overlap, then attach the plugin:

```javascript
const chart = new Chart(ctx, {
  type: 'bar',
  data,
  options: {
    plugins: {
      tooltip: {enabled: false},
      htmlTooltip: {},
    },
  },
  plugins: [htmlTooltip],
});
```

## TypeScript typings

To make your plugin's options statically typed, augment `PluginOptionsByType` through declaration merging (see the [TypeScript section](./plugins.md#typescript-typings) of the Plugins page for the full explanation). For the threshold line from Example 1:

```ts
import {ChartType, Plugin} from 'chart.js';

declare module 'chart.js' {
  interface PluginOptionsByType<TType extends ChartType> {
    thresholdLine?: {
      value?: number;
      color?: string;
      width?: number;
      dash?: number[];
    };
  }
}
```

With this in place, `options.plugins.thresholdLine` is type-checked everywhere the chart is configured.

## Best practices

- **Always pair `ctx.save()` with `ctx.restore()`** in drawing hooks, or your styles leak into the rest of the chart.
- **Keep per-chart state on the chart instance**, never on the shared plugin object. Allocate it in `afterInit` and free it (along with any DOM nodes) in `afterDestroy`.
- **Return `false` only from cancelable hooks.** Elsewhere it does nothing.
- **From event hooks, set `args.changed = true`** to request a redraw instead of calling `chart.render()` yourself.
- **Pass the native event** (`args.event.native`) to `getElementsAtEventForMode`, and guard against it being `null`.
- **Do as little as possible in `beforeDraw`**, which runs on every animation frame. Prefer `afterDatasetsDraw` for overlays.
- **Namespace your options under your plugin `id`** and provide sensible `defaults`.

## See also

- [Plugins](./plugins.md) — registering, configuring, and disabling plugins.
- [Plugin Core API](../api/interfaces/Plugin.md) — the generated reference for every hook.
- [Interactions](../configuration/interactions.md) — interaction modes used by `getElementsAtEventForMode`.
- [Tooltip](../configuration/tooltip.md) — the built-in tooltip and its `external` handler.
- Samples: [Chart Area Border](../samples/plugins/chart-area-border.md), [Quadrants](../samples/plugins/quadrants.md), [HTML Legend](../samples/legend/html.md), [Programmatic Events](../samples/advanced/programmatic-events.md).
