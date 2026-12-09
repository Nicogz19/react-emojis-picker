# Third-Party Notices

The project's original code is covered by the [MIT License](LICENSE).
Reused materials and npm dependencies retain their own licenses.

## Source and assets included in this repository

### Create React App and React assets

Source: [Create React App v4.0.3 template](https://github.com/facebook/create-react-app/tree/v4.0.3/packages/cra-template/template).

The retained MIT-licensed scaffold includes the starter screen and styles,
original test, entry-point conventions, test setup, performance-reporting helper,
HTML template, and manifest. The HTML and test setup have been adapted for Vite
and Vitest, and JSX source files now use the `.jsx` extension.
React logo assets remain in `public/favicon.ico`,
`public/logo192.png`, `public/logo512.png`, and `src/logo.svg`.
The entry point was adapted to render the picker demo.

The Facebook copyright notices and full MIT terms are preserved below.
This attribution does not grant rights to upstream names or trademarks.

### MUI TabPanel example

Source: [BasicTabs.js, MUI v5.0.2](https://github.com/mui/material-ui/blob/v5.0.2/docs/src/pages/components/tabs/BasicTabs.js).

The `TabPanel` helper in `src/components/ShowEmojis/Index.jsx` is reused from
this MIT-licensed example. Its surrounding content and styling were adapted
for emoji category tabs. The Call-Em-All copyright notice is preserved below.

### Retained MIT license and copyright notices

The following notices apply to the CRA/React materials and MUI example
identified above. Their identical MIT permission and disclaimer text is
reproduced once in full.

```text
MIT License

Copyright (c) 2013-present, Facebook, Inc.
Copyright (c) Facebook, Inc. and its affiliates.
Copyright (c) 2014 Call-Em-All

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Emoji arrays

The emoji arrays contain Unicode characters rendered using system or browser fonts. No third-party emoji images or fonts are bundled with this project.

## Dependencies installed through npm

Dependencies are declared in [package.json](package.json) and resolved in
[package-lock.json](package-lock.json). Their implementation files are installed
through npm in `node_modules/`, which is excluded from this source distribution.
Their license texts and copyright notices remain in the installed packages.

React, Material UI/MUI, Emotion, Testing Library, Vite, its React plugin,
Vitest, and Happy DOM use MIT licenses, while web-vitals uses Apache-2.0.
The `EmojiEmotions` and `Close`
icons are imported from `@mui/icons-material`: the wrappers use MIT, and the
underlying [Google Material Icons](https://developers.google.com/fonts/docs/material_icons#licensing)
use [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).
These dependency implementations and icon paths are not separately vendored
in the repository, so their full license texts are not duplicated here.

The testing-only dependency `lz-string` 1.5.0 declares MIT in its package
metadata and `LICENSE`. Its [official changelog](https://github.com/pieroxy/lz-string/blob/master/CHANGELOG.md)
records the change to MIT in version 1.4.5. However, `libs/lz-string.js` still
contains a WTFPL header, which appears to predate that change. This upstream
inconsistency should be considered before redistributing its implementation;
those files are not copied into this source repository.

## Future distributions

Before publishing an npm library or distributing a compiled application or
dependency archive, review the files and dependencies actually included.
Preserve their applicable license texts, copyright notices, upstream NOTICE
files, and any required source or attribution information. This includes
bundled or copied transitive dependencies. The notices for the current source
repository do not replace that distribution-specific review.
