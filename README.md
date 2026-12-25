# nodh-sandbox

**2025. One counter, wired by hand, to test a hunch: give each component a shadow root, load its render lazily, and let one setting swap its stylesheet.**

> [!WARNING]
> Archived, for archaeological purposes only. This is an old experiment, kept public as a record of how an idea grew. It is not maintained and not meant for use. The idea lives on in [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts), and it runs in [Stockroom](https://fernandocamargo.github.io/framework-demo/).

## The idea

Every attempt before this one gave a component its style as a class name. This one asks the browser for real isolation.

`src/components/counter/index.tsx` does it in one file, with no macro and no plugin of its own:

1. It loads three things in parallel, the render included: the error fallback, the render and the default skin.
2. It puts the skin in a constructable stylesheet.
3. It defines a custom element, and the element's shadow root adopts that stylesheet.
4. It renders the component into the shadow root, through a portal.
5. It listens to the store. When the `skin` setting changes, it loads the other skin and replaces the content of the stylesheet. The elements stay the same.

```ts
const SKINS = {
  default: () => import('./style'),
  dark: () => import('./styles/dark'),
} as const
```

## Where to look

- `src/components/counter/index.tsx`: all of the above.
- `render.tsx`, `error.tsx`, `placeholder.tsx`, `style.ts` and `styles/dark/` in the same folder: the layers.
- `src/store/slices/theming/`: the one setting.

## Where it was going

It is one component, written by hand, to see if the browser's own isolation could replace the class name.

The hunch held. Two months later it was a library, [flesh-cage](https://github.com/everything-dies/flesh-cage), with the same parts: a custom element, a shadow root, and skins that load on demand.

## The road

One idea, tried again and again: a component is a folder, each concern is a file, and the wiring is not the developer's job.

| Year | Attempt | What it tried |
|---|---|---|
| 2018 | [architecture](https://github.com/fernandocamargo/architecture) | The folder, wired by hand |
| 2020 | [titd](https://github.com/fernandocamargo/titd) | The first macro: translations named after their folder |
| 2021 | [butws](https://github.com/fernandocamargo/butws) | One macro and one core for the whole component |
| 2021 | [uniform](https://github.com/fernandocamargo/uniform) | A macro that writes a form field's props |
| 2021 | [heatug](https://github.com/fernandocamargo/heatug) | The app's root as a macro |
| 2022 | [Lab](https://gist.github.com/fernandocamargo/044f133b2152e30dc37c2a608535bbb0), a gist | Seven files, one lazy component |
| 2023 | [sankara](https://github.com/fernandocamargo/sankara) | State from folders. Two stubs |
| 2023 | [swc.ts](https://gist.github.com/fernandocamargo/93a351e50c6733b607b76508a17e858d) and [🧠.ts](https://gist.github.com/fernandocamargo/d0114fdd16b3f192c8490aad8119c674), two gists | The folder names the component. 31 lines that assemble one |
| **2025** | **[nodh-sandbox](https://github.com/fernandocamargo/nodh-sandbox)** | **A shadow root, a lazy render, a skin chosen by a setting. You are here** |
| 2025 | [flesh-cage](https://github.com/everything-dies/flesh-cage) | That hunch as a styling library |
| 2026 | [no-joy](https://github.com/everything-dies/no-joy) | A Vite plugin, and a TypeScript server plugin that types what it injects |
| 2026 | [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts) | The framework. Try it in [Stockroom](https://fernandocamargo.github.io/framework-demo/) |
