# Hide & Seek in the Sky (ซ่อนแอบบนฟ้า)

A scroll-along 3D lesson for kids on solar and lunar eclipses, in Thai and English.

The Sun, Earth and Moon play out each idea as you scroll:

- the three friends
- umbra and penumbra
- a solar eclipse from space and from the ground (partial, diamond ring, total, annular)
- how to watch the Sun safely
- a lunar eclipse and the blood moon
- why eclipses don't happen every month

It ends with a playground where you move the Moon yourself, a short quiz, and a link to NARIT for real eclipse dates.

## How it works

- **Shadows are worked out, not painted.** Each point on Earth and the Moon checks how much of the Sun's disc it can see past the other body ([shaders.ts](src/components/shaders.ts)). Umbra, penumbra, the moving spot on Earth and the red Moon all come from the geometry in [space.ts](src/lib/space.ts).
- **The view from the ground** is a full-screen shader: sky, corona, diamond ring, Earth's curved shadow on the Moon, and hills with a chedi.
- **The globe and Moon are painted at load time.** Continents come from Natural Earth via `world-atlas`, and craters and clouds are drawn with noise. There are no image files to download.
- **Scrolling blends between scene keys** ([keys.ts](src/lib/keys.ts)). Each lesson step names a key, and [ScrollDirector](src/components/ScrollDirector.tsx) maps scroll position to keys.

## Stack

- Next.js 16 (App Router, `/th` and `/en`)
- React 19
- three.js with React Three Fiber, drei and postprocessing
- Tailwind CSS 4
- Fonts: Mali and IBM Plex Sans Thai Looped

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000. It redirects to `/th` or `/en` to match the browser's language.

In development, add `?k=<key>` (for example `/th?k=skyTotal`) to freeze the stage on one scene key.

## Scripts

| Script                 | What it does                          |
| ---------------------- | ------------------------------------- |
| `npm run dev`          | Development server                    |
| `npm run build`        | Production build                      |
| `npm run lint`         | ESLint                                |
| `npm run format:check` | Prettier check (`format` to fix)      |
| `npm run typecheck`    | Generate route types, then type-check |

Husky runs ESLint and Prettier on staged files before each commit.

## Models from Hyper3D

The site has a slot for a model made with [Hyper3D Rodin](https://hyper3d.ai): a friendly mascot that floats beside Earth on the opening, quiz and closing views.

1. Generate the model on hyper3d.ai. For example: _a cute chibi baby owl astronomer wearing a small space helmet, big round eyes, soft pastel colours, full body_.
2. Download it as GLB and save it as `public/models/mascot.glb`.
3. Rebuild.

The site finds the file at build time, scales it to fit, and leaves the slot empty when there's no file. The slots are listed in [models.ts](src/lib/models.ts).

Keep the file small (a few MB). Decimating in Blender before saving helps phones.

## Project layout

```
src/
  app/[lang]/        page and layout for /th and /en
  components/
    Scene.tsx        the 3D stage: Sun, Earth, Moon, shadow cones, sky, labels
    shaders.ts       eclipse shadow, Sun surface, shadow cones, sky from the ground
    textures.ts      globe, clouds and Moon, painted at load time
    ScrollDirector   scroll position to scene keys and lesson steps
    StepPanel, Playground, Quiz, LangSwitch
  lib/
    content.ts       all lesson text, in Thai and English
    keys.ts          scene keys: camera, Moon position, shadows, sky
    space.ts         sizes, distances, eclipse geometry
    models.ts        Hyper3D model slots
```
