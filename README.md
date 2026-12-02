# Vue JS Froala WYSIWYG Editor

[![npm](https://img.shields.io/npm/v/vue-froala-wysiwyg.svg)](https://www.npmjs.com/package/vue-froala-wysiwyg)
[![npm](https://img.shields.io/npm/dm/vue-froala-wysiwyg.svg)](https://www.npmjs.com/package/vue-froala-wysiwyg)
[![npm](https://img.shields.io/npm/l/vue-froala-wysiwyg.svg)](https://www.npmjs.com/package/vue-froala-wysiwyg)

> vue-froala-wysiwyg provides Vue 3 bindings to the Froala WYSIWYG editor.

## Table of contents
1. [Installation](#installation)
2. [Update editor version](#update-editor-version)
3. [Integration](#integration)
4. [Usage](#usage)
5. [Manual Instantiation](#manual-instantiation)
6. [Displaying HTML](#displaying-html)
7. [Nuxt and server-side rendering](#nuxt-and-server-side-rendering)
8. [License](#license)
   - [License key](#license-key)
9. [Development environment setup](#development-environment-setup)

## Installation

Install `vue-froala-wysiwyg` from `npm`:

```bash
npm install vue-froala-wysiwyg
```

This also installs the matching version of `froala-editor`, which `vue-froala-wysiwyg` depends on. The wrapper needs Vue 3.2 or later.

## Update editor version

`vue-froala-wysiwyg` pins the exact `froala-editor` version it was built and tested against — an exact version, not a range. So `froala-editor` isn't meant to be updated on its own. Update the wrapper to get a newer editor:

```bash
npm install vue-froala-wysiwyg@latest
```

## Integration

#### 1. Register the plugin in your entry file (`src/main.js`, or `src/main.ts` in a TypeScript project).

<!-- readme-test: vite src/main.js -->
```javascript
// Import all Froala Editor plugins.
import 'froala-editor/js/plugins.pkgd.min.js';

// Import third-party plugins if you need them, with their stylesheets.
// import 'froala-editor/js/third_party/embedly.min.js';
// import 'froala-editor/css/third_party/embedly.min.css';
// import 'froala-editor/js/third_party/font_awesome.min.js';
// import 'froala-editor/css/third_party/font_awesome.min.css';
// font_awesome also needs Font Awesome itself (npm install font-awesome@4.7.0):
// import 'font-awesome/css/font-awesome.min.css';
// spell_checker loads WebSpellChecker from its CDN and needs a WProofreader subscription;
// pass your customer ID as the scaytCustomerId option.
// import 'froala-editor/js/third_party/spell_checker.min.js';
// import 'froala-editor/css/third_party/spell_checker.min.css';
// image_tui also needs TUI Image Editor, loaded on window.tui or passed as the tui option.
// import 'froala-editor/js/third_party/image_tui.min.js';
// import 'froala-editor/css/third_party/image_tui.min.css';

// Import Froala Editor css files.
import 'froala-editor/css/froala_editor.pkgd.min.css';
import 'froala-editor/css/froala_style.min.css';

import App from './App.vue';
import { createApp } from 'vue';
import VueFroala from 'vue-froala-wysiwyg';

const app = createApp(App);

app.use(VueFroala);
app.mount('#app');
```

This registers two global components, `Froala` (the editor) and `FroalaView` (for [displaying HTML](#displaying-html)). Use them in templates as `<froala>` and `<froalaView>`, or `<froala-view>` in in-DOM templates.

To register them yourself, or only in one component, import them by name: `import { Froala, FroalaView } from 'vue-froala-wysiwyg';`.

Bundlers (Vite, webpack, Rollup) read the package's `module` build, which has the plugin and both components. Tools that read `main` instead, such as Jest, and the `<script>` build on unpkg get `dist/vue-froala.js`, which has `Froala` and `FroalaView` but no default plugin, so there is nothing to pass to `app.use()`. That build needs a browser or jsdom: a plain Node `require()` fails with `window is not defined`. Register the components with `app.component('Froala', Froala)` and `app.component('FroalaView', FroalaView)` there.

#### 2. Use the editor in a component, for example `src/App.vue`.

<!-- readme-test: vite src/App.vue -->
```vue
<template>
  <froala id="edit" :tag="'textarea'" :config="config" v-model:value="model"></froala>
</template>

<script setup>
import { ref } from 'vue';

const config = {
  events: {
    initialized: function () {
      console.log('initialized');
    }
  }
};

const model = ref('Edit Your Content Here!');
</script>
```

#### Upgrading from 5.5.0 or earlier

Up to 5.5.0, a plain default import rendered a blank page in a Vite 8 project with `"type": "module"` (the `npm create vue` default), and the package had no type declarations. If you added either workaround, you can remove it now:

- Replace `import * as VueFroalaModule from 'vue-froala-wysiwyg'` and the `VueFroalaModule.default?.default ?? VueFroalaModule.default` line with `import VueFroala from 'vue-froala-wysiwyg';`.
- Delete `declare module 'vue-froala-wysiwyg';` from your declaration file. While it's there, it hides the package's own types and every prop is `any`.

#### TypeScript

The package ships its own type declarations. Importing the package also types the global components, so `vue-tsc` checks the props you pass to `<froala>` and `<froalaView>`. `config` is typed as the editor's options plus the wrapper's own `immediateVueModelUpdate` and `vueIgnoreAttrs`.

The declarations assume `"moduleResolution": "bundler"`, which is what `npm create vue` and Nuxt set up. With `node16` or `nodenext`, TypeScript reads them as CommonJS and `app.use(VueFroala)` fails to type-check (TS2345).

The examples in this README use plain JavaScript in `<script setup>`. In a TypeScript project, use `<script setup lang="ts">` instead (and `<script lang="ts">` for the plain block in [Custom Buttons](#custom-buttons), since both blocks must use the same language), otherwise `vue-tsc` can't read the component (`TS7016: Could not find a declaration file for module './App.vue'`). With TypeScript, also type `this` in event callbacks:

```typescript
import FroalaEditor from 'froala-editor';

const config = {
  events: {
    focus: function (this: FroalaEditor) {
      console.log(this.selection.get());
    }
  }
};
```

Type the controls in [Manual Instantiation](#manual-instantiation) with the package's `FroalaManualControls`:

```typescript
import type { FroalaManualControls } from 'vue-froala-wysiwyg';

const initControls = shallowRef<FroalaManualControls | null>(null);

function initialize(controls: FroalaManualControls) {
  initControls.value = controls;
}
```

## Usage

### Initialize

```vue
<!-- If model is initialized, 'Init text' text child will be overwritten. -->
<froala :tag="'textarea'" :config="config" v-model:value="model">Init text</froala>
```

`tag` sets the element the editor is created on (default: `div`).

There are special tags: **a**, **button**, **img**, **input**. See [Special tags](#special-tags).

### Options

You can pass editor options as a component attribute (optional).

`:config="config"`

You can pass any existing Froala option. Consult the [Froala documentation](https://froala.com/wysiwyg-editor/docs/options/) to view the list of all the available options:

```javascript
const config = {
  key: 'YOUR_FROALA_LICENSE_KEY',
  placeholderText: 'Edit Your Content Here!',
  charCounterCount: false
};
```

`key` is your Froala license key. The wrapper adds one option of its own:
* **immediateVueModelUpdate**: (default: false) This option updates the Vue model as soon as a key is released in the editor. Note that it may affect performance.

`config` is read once, when the editor is created. To apply new options, re-create the component, for example by changing the Vue `:key` attribute on `<froala>` (not the `key` license option).

### Events and Methods

Pass events in the `events` option, keyed by event name, with the callback as the value. Inside the callback, `this` is the editor instance, so use a regular `function` rather than an arrow function:

```javascript
const config = {
  placeholderText: 'Edit Me',
  events: {
    focus: function () {
      console.log(this.selection.get());
    }
  }
};
```

Using the editor instance you can call editor methods as described in the [method docs](https://froala.com/wysiwyg-editor/docs/methods/).

Froala events are described in the [events docs](https://froala.com/wysiwyg-editor/docs/events/).

### Model

The WYSIWYG HTML editor content model. Two way binding is supported through the `value` prop:

`v-model:value="model"`

Use `v-model:value`, not plain `v-model`: the editor doesn't read or update `modelValue`.

Use the content in other places:

```vue
<input v-model="model"/>
```

### Special tags

You can also use the editor on **img**, **button**, **input** and **a** tags. Pass the tag name as a string:

```vue
<froala :tag="'img'" v-model:value="imgModel"></froala>
```

The model must be an object containing the attributes for your special tags. Example:

```javascript
import { ref } from 'vue';
import imageUrl from './image.jpg';

const imgModel = ref({
  src: imageUrl
});
```

The model will change as the attributes change during usage.

* The model can contain a special attribute named **innerHTML** which inserts innerHTML in the element: If you are using 'button' tag, you can specify the button text like this:

```javascript
const buttonModel = ref({
  innerHTML: 'Click Me'
});
```

As the button text is modified by the editor, the **innerHTML** attribute of the button's model will be modified too.

#### Specific option for special tags

* **vueIgnoreAttrs**: (default: null) This option is an array of attributes that you want to ignore when the editor updates the model:

```javascript
const config = {
  vueIgnoreAttrs: ['class', 'id']
};
```

### Custom Buttons

You can define custom buttons before the editor is created. Register them once: in a plain `<script>` block, which runs once per module rather than every time the component is created, or in your entry file:

```vue
<template>
  <froala :tag="'textarea'" :config="config" v-model:value="model"></froala>
</template>

<script>
import FroalaEditor from 'froala-editor';

FroalaEditor.DefineIcon('alert', {NAME: 'info', SVG_KEY: 'help'});
FroalaEditor.RegisterCommand('alert', {
  title: 'Hello',
  focus: false,
  undo: false,
  refreshAfterCallback: false,
  callback: function () {
    alert('Hello!');
  }
});

FroalaEditor.DefineIcon('clear', {NAME: 'remove', SVG_KEY: 'remove'});
FroalaEditor.RegisterCommand('clear', {
  title: 'Clear HTML',
  focus: false,
  undo: true,
  refreshAfterCallback: true,
  callback: function () {
    this.html.set('');
    this.events.focus();
  }
});

FroalaEditor.DefineIcon('insert', {NAME: 'plus', SVG_KEY: 'add'});
FroalaEditor.RegisterCommand('insert', {
  title: 'Insert HTML',
  focus: true,
  undo: true,
  refreshAfterCallback: true,
  callback: function () {
    this.html.insert('My New HTML');
  }
});
</script>

<script setup>
import { ref } from 'vue';

const config = {
  toolbarButtons: [['undo', 'redo', 'bold'], ['alert', 'clear', 'insert']]
};

const model = ref('');
</script>
```

## Manual Instantiation

Gives you control over when the editor is created and destroyed, and access to the editor instance. Use it if you want to initialize the editor manually.

`:onManualControllerReady="initialize"`

```vue
<template>
  <froala :onManualControllerReady="initialize">Manual</froala>
  <button @click="initControls.initialize()">Initialize</button>
  <button @click="deleteAll">Delete all</button>
</template>

<script setup>
import { shallowRef } from 'vue';

const initControls = shallowRef(null);

function initialize(controls) {
  initControls.value = controls;
}

function deleteAll() {
  const editor = initControls.value?.getEditor();
  if (!editor) return;
  editor.html.set('');
  editor.undo.reset();
  editor.undo.saveStep();
}
</script>
```

The object received by the function will contain the following methods:

- **initialize**: Call this method to initialize the Froala Editor
- **destroy**: Call this method to destroy the Froala Editor
- **getEditor**: Call this method to retrieve the editor that was created. Returns `null` until `initialize` has been called

## Displaying HTML

To display content created with the Froala Editor, use the `froalaView` component.

```vue
<froala v-model:value="content"></froala>

<froalaView :value="content"></froalaView>
```

## Nuxt and server-side rendering

The editor needs a browser, so register it in the browser only and render it on the client.

In Nuxt, register the plugin in a client-only plugin — `app/plugins/froala.client.ts` on Nuxt 4, or `plugins/froala.client.ts` on Nuxt 3:

<!-- readme-test: nuxt app/plugins/froala.client.ts -->
```typescript
// Import all Froala Editor plugins.
import 'froala-editor/js/plugins.pkgd.min.js';

// Import Froala Editor css files.
import 'froala-editor/css/froala_editor.pkgd.min.css';
import 'froala-editor/css/froala_style.min.css';

import VueFroala from 'vue-froala-wysiwyg';

export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.vueApp.use(VueFroala);
});
```

Then wrap the components in `<ClientOnly>`. Both `froala` and `froalaView` are only registered in the browser, so leaving either outside `<ClientOnly>` makes SSR fail to resolve it (`[Vue warn]: Failed to resolve component: froalaView`) and then produces a hydration mismatch:

<!-- readme-test: nuxt app/pages/index.vue -->
```vue
<template>
  <ClientOnly>
    <froala :tag="'textarea'" :config="config" v-model:value="model"></froala>
    <froalaView :value="model"></froalaView>
    <template #fallback>
      <p>Loading editor…</p>
    </template>
  </ClientOnly>
</template>

<script setup lang="ts">
const config = {
  placeholderText: 'Edit Your Content Here!'
};

const model = ref('<p>Hello from Nuxt</p>');
</script>
```

Register custom buttons, icons and languages in the same client-only plugin, so they only run in the browser. The package's type declarations work in Nuxt too, so no declaration file of your own is needed.

## License

The `vue-froala-wysiwyg` project is under the MIT license. Froala Editor itself is a commercial component with a 30-day free trial: see the [pricing page](https://cart.froala.com) and the [license terms](https://www.ideracorp.com/legal/Froala#tabs-2).

### License key

Froala requires a key, passed in the `key` option. Start with the trial key if you're just trying the product or comparing it with other solutions.

```javascript
const config = {
  key: 'TRIAL-LICENSE-KEY-FOR-FROALA-NOT-FOR-PRODUCTION-USE' // 30-day trial key or your commercial key
};
```

```html
<froala :tag="'textarea'" :config="config" v-model:value="model"></froala>
```

Before you go live, replace the trial key with your commercial key.

Without a valid key the editor shows a notice in the bar at the bottom, under "Powered by Froala", and writes the same text to the browser console once. The text says whether the key is missing, a trial, invalid or expired.

On a local host (`localhost`, `127.x.x.x`, `0.0.0.0`) you get the same notice as on a public site if there is no key, the key is a trial key, or the key has expired. A key that is still valid gives a clean editor there, so licensed developers are not affected.

## Development environment setup

If you want to contribute to vue-froala-wysiwyg, you will first need to install the required tools to get the project going.

#### Prerequisites

* [Node.js](https://nodejs.org/) — tested on 22.x and 24.x
* [Git](https://git-scm.com/)

The `build` script calls Yarn 1, which is installed locally as a dev dependency, so you don't need it globally.

#### Install dependencies

```bash
npm install --ignore-scripts
```

> Plain `npm install` fails: its `prepublish` script runs the webpack 4 build, which errors with `ERR_OSSL_EVP_UNSUPPORTED` on Node 17 and later.

#### Build

```bash
npx cross-env NODE_OPTIONS=--openssl-legacy-provider npm run build
```

#### Run Demo

```bash
npx cross-env NODE_OPTIONS=--openssl-legacy-provider npm run dev
```

`cross-env` is one of the project's dev dependencies, so these commands work the same in Bash, PowerShell and cmd.

The demo is served at http://localhost:8080.
