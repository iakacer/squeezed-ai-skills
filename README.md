# Squeezed AI Skills

A collection of agent skills I use or like, for Claude Code, Cursor, Codex and other agents, grouped by what they're for.

## How this repo is organised

- Each skill lives in exactly one folder, `<category>/<subcategory>/<name>/`, chosen by its main purpose.
- Other areas it touches are listed as tags.
- It is cross-listed under those subcategories as a "Related" line that links back to its folder. Skills are never duplicated.

To add a skill, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Design

### UI

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [unslop-ui](design/ui/unslop-ui) | 50 checks that find and fix what makes an interface look AI-generated | `ui` `colour` `icons` `typography` `copywriting` `accessibility` | [una/unslop-ui](https://github.com/una/unslop-ui), based on [@gkurttech](https://x.com/gkurttech)'s How to unslop your UI, parts 1–5 |
| [hallmark](design/ui/hallmark) | Designs websites and new pages from a brief, a catalog of themes and a set of checks that catch machine-made defaults | `ui` `colour` `typography` | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) |
| [taste-skill](design/ui/taste-skill) | Helps a coding agent design and build websites, portfolios and dashboards, then check the result in a browser | `ui` `typography` `colour` `copywriting` `frontend` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| [impeccable](design/ui/impeccable) | Gives a coding agent design vocabulary and review commands to critique, audit and polish an interface | `ui` `colour` `typography` `accessibility` `animation` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |

Related: [taste-copywriting](writing/copywriting/taste-copywriting), [frontend-slides](design/slides/frontend-slides), [expo-native-ui](dev/mobile/expo-native-ui), [expo-ui](dev/mobile/expo-ui)

### UX

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [ui-sdk](design/ux/ui-sdk) | Helps an agent build interfaces with UI SDK behaviours for keyboard, focus, selection, popups and ARIA | `ux` `accessibility` `frontend` | [vercel-labs/ui](https://github.com/vercel-labs/ui) |

### Design system

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [extract-design](design/design-system/extract-design) | Extracts a website's design language into tokens, themes and an accessibility score | `design-system` `colour` `typography` `accessibility` | [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) |

Related: [expo-design-system](dev/mobile/expo-design-system)

### Typography

Related: [unslop-ui](design/ui/unslop-ui), [hallmark](design/ui/hallmark), [taste-skill](design/ui/taste-skill), [impeccable](design/ui/impeccable), [extract-design](design/design-system/extract-design), [expo-design-system](dev/mobile/expo-design-system)

### Colour

Related: [unslop-ui](design/ui/unslop-ui), [hallmark](design/ui/hallmark), [taste-skill](design/ui/taste-skill), [impeccable](design/ui/impeccable), [extract-design](design/design-system/extract-design), [expo-design-system](dev/mobile/expo-design-system)

### Icons

Related: [unslop-ui](design/ui/unslop-ui)

### Branding

### Slides

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [frontend-slides](design/slides/frontend-slides) | Creates animation-rich HTML presentations from scratch or from a PowerPoint file, using visual style previews | `slides` `frontend` `ui` `animation` | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) |

## Dev

### Frontend

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [modern-web-guidance](dev/frontend/modern-web-guidance) | Gives a coding agent current web platform guidance so it uses modern HTML, CSS and browser APIs instead of older patterns | `frontend` `accessibility` `performance` `security` | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) |
| [chrome-extensions](dev/frontend/chrome-extensions) | Helps an agent build Chrome extensions with Manifest V3 and prepare them for the Chrome Web Store | `frontend` `security` | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) |

Related: [taste-skill](design/ui/taste-skill), [ui-sdk](design/ux/ui-sdk), [frontend-slides](design/slides/frontend-slides), [expo-dom](dev/mobile/expo-dom), [expo-web-to-native](dev/mobile/expo-web-to-native)

### Backend

### Mobile

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [expo-overview](dev/mobile/expo-overview) | Acts as the entry point for Expo and EAS tasks and routes the agent to the right Expo skill | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-project-structure](dev/mobile/expo-project-structure) | Sets the folder structure for a new Expo app | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-router](dev/mobile/expo-router) | Covers Expo Router navigation, including file-based routes, stacks, tabs, modals and sheets | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-animation](dev/mobile/expo-animation) | Helps build React Native animations and gestures with Reanimated and related Expo APIs | `mobile` `animation` | [expo/skills](https://github.com/expo/skills) |
| [expo-native-ui](dev/mobile/expo-native-ui) | Helps build native-feeling Expo screens with platform styling, controls, icons and media | `mobile` `ui` | [expo/skills](https://github.com/expo/skills) |
| [expo-design-system](dev/mobile/expo-design-system) | Creates or extends an Expo app's theme, design tokens and reusable component conventions | `mobile` `design-system` `colour` `typography` | [expo/skills](https://github.com/expo/skills) |
| [expo-ui](dev/mobile/expo-ui) | Helps build native UI with the @expo/ui package on iOS and Android | `mobile` `ui` | [expo/skills](https://github.com/expo/skills) |
| [expo-data-fetching](dev/mobile/expo-data-fetching) | Helps implement or debug data fetching, caching and offline support in Expo apps | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-dom](dev/mobile/expo-dom) | Helps use Expo DOM components to run web code in a native app | `mobile` `frontend` | [expo/skills](https://github.com/expo/skills) |
| [expo-web-to-native](dev/mobile/expo-web-to-native) | Helps migrate an existing web React app to a native iOS or Android app with Expo | `mobile` `frontend` | [expo/skills](https://github.com/expo/skills) |
| [expo-module](dev/mobile/expo-module) | Guides writing Expo native modules and views with Swift, Kotlin and TypeScript | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-brownfield](dev/mobile/expo-brownfield) | Helps add Expo or React Native to an existing iOS or Android app | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-dev-client](dev/mobile/expo-dev-client) | Helps build and distribute Expo development clients for internal testing | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-examples](dev/mobile/expo-examples) | Points an agent at Expo's official example projects when scaffolding or adapting an integration | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-app-clip](dev/mobile/expo-app-clip) | Helps add an iOS App Clip target to an Expo app | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-upgrade](dev/mobile/expo-upgrade) | Helps upgrade an Expo SDK and fix dependency issues | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [eas-app-stores](dev/mobile/eas-app-stores) | Helps build and submit iOS and Android apps with EAS to TestFlight, the App Store or Google Play | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [eas-hosting](dev/mobile/eas-hosting) | Helps deploy Expo websites and Expo Router API routes to EAS Hosting | `mobile` `devops` | [expo/skills](https://github.com/expo/skills) |
| [eas-workflows](dev/mobile/eas-workflows) | Helps write EAS workflow YAML files for Expo CI/CD | `mobile` `devops` | [expo/skills](https://github.com/expo/skills) |
| [eas-observe](dev/mobile/eas-observe) | Helps set up EAS Observe and read launch, route, event and version metrics | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [eas-update](dev/mobile/eas-update) | Helps configure and publish over-the-air updates with EAS Update | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [eas-update-insights](dev/mobile/eas-update-insights) | Helps check the health of a published EAS Update, including crashes, launches and payload size | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [eas-simulator](dev/mobile/eas-simulator) | Helps run and control an app on a remote iOS simulator or Android emulator with Expo Simulators | `mobile` | [expo/skills](https://github.com/expo/skills) |
| [expo-mascot](dev/mobile/expo-mascot) | Helps create a customisable 2D mascot with a concept sheet, a Rive rig and an idle loop | `mobile` `animation` | [expo/skills](https://github.com/expo/skills) |
| [expo-migrate-module](dev/mobile/expo-migrate-module) | Helps migrate an Expo module from the 1.0 definition DSL to Expo Modules API 2.0 | `mobile` | [expo/skills](https://github.com/expo/skills) |

### Testing

### Code review

Related: [archify-pr](productivity/diagrams/archify-pr)

### DevOps

Related: [eas-hosting](dev/mobile/eas-hosting), [eas-workflows](dev/mobile/eas-workflows)

### Performance

Related: [modern-web-guidance](dev/frontend/modern-web-guidance), [claude-seo](marketing/seo/claude-seo)

### Security

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [reverse-engineer-anything](dev/security/reverse-engineer-anything) | Helps an agent inspect a shipped app, package or recording and explain how a feature works from that evidence | `security` | [morluto/rea](https://github.com/morluto/rea) |

Related: [modern-web-guidance](dev/frontend/modern-web-guidance), [chrome-extensions](dev/frontend/chrome-extensions), [claude-seo](marketing/seo/claude-seo)

### Accessibility

Related: [unslop-ui](design/ui/unslop-ui), [impeccable](design/ui/impeccable), [extract-design](design/design-system/extract-design), [ui-sdk](design/ux/ui-sdk), [modern-web-guidance](dev/frontend/modern-web-guidance), [claude-seo](marketing/seo/claude-seo)

## Motion

### Animation

Related: [impeccable](design/ui/impeccable), [frontend-slides](design/slides/frontend-slides), [video-shotcraft](motion/remotion/video-shotcraft), [expo-animation](dev/mobile/expo-animation), [expo-mascot](dev/mobile/expo-mascot)

### 3D

### Image

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [ian-xiaohei-illustrations](motion/image/ian-xiaohei-illustrations) | Guides an agent to draw 16:9 hand-drawn illustrations for Chinese articles, using the Xiaohei character and a few coloured notes | `image` | [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) |

Related: [claude-seo](marketing/seo/claude-seo)

### Video

Related: [video-shotcraft](motion/remotion/video-shotcraft), [real-sound](audio/sfx/real-sound)

### Remotion

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [video-shotcraft](motion/remotion/video-shotcraft) | Makes editable product promo videos with Remotion from real page captures, shot recipes, beat sync and sound design | `remotion` `video` `sfx` `animation` | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) |

Related: [real-sound](audio/sfx/real-sound)

## Audio

### Music

### Voice

### Podcast

### SFX

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [earshot](audio/sfx/earshot) | Turns a plain-language request into a sound effect, and can describe a sound file the agent cannot hear | `sfx` | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) |
| [real-sound](audio/sfx/real-sound) | Builds a soundtrack for a code-made video from real licensed recordings, then mixes, checks and credits it | `sfx` `video` `remotion` | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) |

Related: [video-shotcraft](motion/remotion/video-shotcraft)

## Writing

### Copywriting

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [humanizer](writing/copywriting/humanizer) | Rewrites AI-sounding English prose so it reads like the person who wrote it, without changing what they meant | `copywriting` | [blader/humanizer](https://github.com/blader/humanizer) |
| [taste-copywriting](writing/copywriting/taste-copywriting) | Writes or edits website and interface copy in ordinary language, keeping facts precise | `copywriting` `ui` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |

Related: [unslop-ui](design/ui/unslop-ui), [taste-skill](design/ui/taste-skill), [claude-seo](marketing/seo/claude-seo)

### Docs

Related: [claude-seo](marketing/seo/claude-seo)

### Email

### Translation

### Storytelling

## Marketing

### SEO

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [claude-seo](marketing/seo/claude-seo) | A suite of about 30 SEO skills for audits, technical SEO, content, local search, schema and AI search | `seo` `copywriting` `content-strategy` `analytics` `accessibility` `performance` `security` `image` `docs` `planning` | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |

### Ads

### Social

### Content strategy

Related: [claude-seo](marketing/seo/claude-seo)

### Analytics

Related: [claude-seo](marketing/seo/claude-seo)

## Productivity

### Research

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [agent-reach](productivity/research/agent-reach) | Lets an agent search and read public posts, comments, subtitles and listings on sites such as Xiaohongshu, Bilibili, YouTube, Reddit and GitHub | `research` | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) |

### Planning

Related: [archify](productivity/diagrams/archify), [claude-seo](marketing/seo/claude-seo)

### Automation

### Agents

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [i-have-adhd](productivity/agents/i-have-adhd) | Makes a coding agent lead with the next action, number the steps and stop burying the answer | `agents` | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) |

### Data

### Diagrams

| Skill | What it does | Tags | Source |
| --- | --- | --- | --- |
| [archify](productivity/diagrams/archify) | Turns an idea, plan or codebase into an interactive HTML diagram, and can make a one-page explainer when asked | `diagrams` `planning` | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| [archify-pr](productivity/diagrams/archify-pr) | Explains a branch change or pull request with architecture, workflow, sequence or lifecycle diagrams | `diagrams` `code-review` | [tt-a1i/archify](https://github.com/tt-a1i/archify) |

## Collections and tools

These are collections or tools, not single skills, so they are linked here rather than vendored.

| Name | What it is | Licence |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | A collection of small engineering and productivity skills for coding agents | MIT |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | A collection of skills for web design, knowledge retrieval, image generation and related work | MIT |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | A large catalogue of installable agent skills, with local discovery tools | MIT |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | An agent harness with skills, memory, security checks and research-first development workflows | MIT |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | A collection of specialised agent personalities, each with its own process and deliverables | MIT |
| [runkids/skillshare](https://github.com/runkids/skillshare) | A tool that syncs skills, agents and related setup across AI CLI tools | MIT |

## Install one skill

Copy `<category>/<subcategory>/<name>/SKILL.md` to `~/.claude/skills/<name>/SKILL.md` (or your agent's skills folder).

## Credits

Each skill keeps its original author and licence in its own folder.
