# react-emojis-picker

## Overview

A personal project started in October 2021 to build a reusable, customizable emoji picker for React applications. The goal is to make emoji selection easy to integrate while allowing applications to control its appearance and behavior.

This repository currently contains a demo application where the component is being developed.

## Project Status

**In development.** The project has not been published as an npm library and does not yet provide a stable public API. The package remains marked `private: true` to prevent accidental publication.

The demo starts in dialog mode; an inline presentation is also implemented.

## Features

- Editable multiline message field with a toggle to open the emoji picker.
- Five emoji categories: faces, animals and nature, sports, food and drink, and travel and places.
- Emoji insertion into the message using the last recorded cursor position.
- Inline and dialog presentations, with a close button, backdrop dismissal, and Escape support for the dialog.

Insertion and interaction behavior still have limitations described below.

## Tech Stack

- React with JavaScript and JSX.
- Material UI / MUI for components and icons.
- JSS, Emotion, and CSS for styling.
- Vite and its React plugin for development and production builds.
- Vitest, React Testing Library, jest-dom, and Happy DOM for testing.

The project keeps React 17 and combines Material UI v4 with MUI v5. This tooling migration preserves the existing components and styles.

## Getting Started

You need Git, Node.js, npm, and a modern browser. The project declares Node.js 24.11 or later within Node 24, and npm 11.6.1 or later within npm 11. **Node.js 24.11.0 and npm 11.6.1 on Windows** are the validation environment; other versions and operating systems have not been verified.

```sh
git clone https://github.com/Nicogz19/react-emojis-picker.git
cd react-emojis-picker
npm ci
npm start
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000). Type a message, open the smile icon, choose a category, and select an emoji. No backend service or application credentials are required.

Run `npm run build` to create `dist/`, then `npm run preview` to inspect the production build at [http://127.0.0.1:4173](http://127.0.0.1:4173).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` / `npm run dev` | Start the local Vite development server. |
| `npm run build` | Build the demo application into `dist/`. |
| `npm run preview` | Serve the production build locally. |
| `npm test` | Run Vitest interactively, with watch mode outside CI. |
| `npm run test:run` | Run the existing test suite once. |

The original test checks the retained Create React App "Learn React" screen, not the picker. A passing result does not validate emoji insertion or dialog interactions. There is no library packaging script.

## Project Structure

```text
react-emojis-picker/
├── public/                       # Starter assets, manifest, and icons
├── src/
│   ├── components/
│   │   ├── EmojisPickerContainer/ # Message state and picker visibility
│   │   ├── EmojiPicker/           # Input and presentation selection
│   │   ├── ShowEmojis/            # Category tabs and emoji buttons
│   │   └── ShowEmojisModal/       # Dialog wrapper and close button
│   ├── index.jsx                  # Demo entry point
│   ├── App.jsx                    # Original starter screen
│   └── App.test.jsx               # Original starter test
├── index.html                    # Vite HTML entry point
├── vite.config.mjs               # Build, dev server, and test configuration
├── package.json
├── LICENSE
└── THIRD_PARTY_NOTICES.md
```

Component styling lives alongside the corresponding components in `Style.js` files. The demo entry point renders `EmojiPickerContainer` directly; the starter `App` remains separate.

## Known Limitations

- Cursor movement without editing is not tracked. Consecutive emoji selections can appear in reverse order; replacing selected text and restoring focus need improvement.
- Changing the `modal` prop after mounting does not update the presentation. There is no stable controlled-value or change-callback API.
- Accessibility, keyboard interactions, responsive layouts, and styling need further work. Some dialog styles depend on generated class names.
- Emoji lists are hardcoded and contain duplicate or incomplete entries. Appearance depends on the system emoji font; search, history, favorites, and skin-tone selection are not implemented.
- React 17 and the mixed Material UI generations are intentionally retained. Modernizing them is separate work. The picker still has no dedicated regression test suite; the starter test only checks the original screen.
- Vite uses modern browser targets by default and does not consume the former Browserslist configuration. A cross-browser compatibility matrix has not been validated. Builds do not run ESLint; there is no standalone lint configuration yet.

## Roadmap

- [ ] Migrate to TypeScript.
- [ ] Modernize components and state management with hooks.
- [ ] Improve emoji insertion, cursor tracking, selection, and focus.
- [ ] Add emoji search.
- [ ] Track recently used emojis.
- [ ] Support favorite emojis.
- [ ] Add skin-tone selection.
- [ ] Support style and theme customization.
- [ ] Improve accessibility.
- [ ] Complete responsive layouts.
- [ ] Add unit and integration tests for the picker.
- [ ] Define a reusable public API.
- [x] Migrate development and build tooling to Vite and Vitest.
- [ ] Continue reviewing dependencies and modernizing the remaining stack.
- [ ] Package and publish the component as an npm library.

## License

Original project code is licensed under the [MIT License](LICENSE). Reused code, assets, and dependencies retain their own licenses; see [Third-Party Notices](THIRD_PARTY_NOTICES.md) for attributions and license texts.

## Acknowledgments

Thanks to Create React App for the scaffold and starter assets, MUI for the adapted `TabPanel` example, and the maintainers of React, Material UI, Emotion, Testing Library, and web-vitals. Material icon designs originate from Google. Sources and applicable notices are recorded in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
