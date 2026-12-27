# Cranny

<img src="src/renderer/assets/cranny-mark.svg" alt="Cranny logo" width="72" />

**A local-first browser for macOS that remembers why your tabs are open.**

Cranny is my weekend project. Give a tab a purpose, close it to free up memory, then find it later by what you were trying to do.

![Cranny organizing tabs, reclaiming memory and recovering a closed tab](docs/assets/cranny-demo.gif)

[Watch the MP4 demo](docs/assets/cranny-demo.mp4) · [Product roadmap](docs/PRODUCT.md) · [Architecture](docs/ARCHITECTURE.md)

## Run locally

You’ll need macOS, Node.js 22 or newer and npm. The development build runs in Electron.

```sh
git clone https://github.com/y12uc231/cranny.git
cd cranny
npm ci
npm start
```

Optionally, run `npm link` from the project directory to make the `cranny` command available in your shell.

## Try it without an API key

Open a few pages with **⌘T** and use **⌘L** to focus the address bar. Press **⌘K** to open the agent. Try these commands one at a time.

| Command | What happens |
| --- | --- |
| `Set this tab intent to compare agent browsers` | Saves the purpose of the current tab. |
| `Organize my tabs` | Groups tabs by intent and subject. |
| `What tabs do I have open?` | Lists open tabs and their saved intent. |
| `Save memory` | Hibernates eligible background tabs. Pinned tabs stay active. |

Close the tagged tab with **⌘W**. Ask `Find agent browsers in my journal` to look it up again. The journal keeps a searchable trail of page titles, URLs, timestamps, intent and optional excerpts.

## Local storage and model access

Cranny stores browser state in `cranny.json` under Electron’s user data directory. The AI provider defaults to off. Built-in commands run locally.

For page summaries and cross-tab reasoning, choose Claude, OpenAI, an OpenAI-compatible endpoint or Ollama in Settings. When a request needs the configured model, Cranny can send it open-tab URLs and titles, saved intents, up to 12 recent journal entries, and text and controls from the active page. Switching off saved page excerpts affects journal storage. The active page can still be included in a model request.

The agent has a fixed set of browser actions, including navigation and interactions with visible controls. **This is a development build.** Avoid sensitive transactions and unattended use while confirmation controls are incomplete. Read the [security model](docs/SECURITY.md) before enabling a provider.

## Development

Run the unit tests and JavaScript syntax checks from the project root.

```sh
npm test
npm run check
```

See the [architecture](docs/ARCHITECTURE.md), [prior art](docs/PRIOR_ART.md) and [roadmap](docs/PRODUCT.md) for the design behind Cranny.

## Licensing

The source is available under the [PolyForm Shield License 1.0.0](LICENSE). For a competing product, see the [commercial licensing terms](COMMERCIAL-LICENSING.md).
