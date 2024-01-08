### Creating a Local Demo

The environment must have Node.js and either Yarn or npm. In this example, we will use Yarn.
Create a package.json in "./vite-translate-demo-local":
```js
{
  "name": "vite-translate-demo-local",
  "private": true,
  "version": "1.0.902",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint . --ext js,jsx --report-unused-disable-directives --max-warnings 0",
    "preview": "vite preview"
  },
  "dependencies": {
    "@sepoina/vitetranslate-components": "^1.0.902",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@sepoina/vitetranslate-rollup": "^1.0.902",
    "@types/react": "^18.2.43",
    "@types/react-dom": "^18.2.17",
    "@vitejs/plugin-react": "^4.2.1",
    "eslint": "^8.55.0",
    "eslint-plugin-react": "^7.33.2",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.5",
    "vite": "^5.0.8"
  }
}
```
### Installation

```bash
 yarn install
```

### Vite Environment
Create vite.config.js [see demo here](https://stackblitz.com/edit/vitejs-vite-reqsax?file=vite.config.js)
The default language in this example is 'it.json':
```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { rollupTranslate, babelTranslate } from '@sepoina/vitetranslate-rollup';
//
//
export default defineConfig({
  plugins: [
    // Write table translation
    rollupTranslate({
      // predefined file usual 'xx.json' where xx iso 639-1 -> is https://en.wikipedia.org/wiki/ISO_639-1
      PredefinedLanguage: 'it.json',
      // workspace dir, contain src, public and dist folder
      baseDir: __dirname,
      // source public file before rollup usual {workspace}/public/locale/PredefinedLanguage.json
      publicTableDir: ['public', 'locale'],
      // distribution file after rollup usual {workspace}/dist/locale/PredefinedLanguage.json
      distTableDir: ['dist', 'locale'],
    }),
    react({
      babel: {
        plugins: [
          // Create table translation and inject in jsx <Translate> and _%_string_%_ costant
          [babelTranslate, { legacy: true }],
        ],
      },
    }),
    // ... other
  ],
});
```

### Create index.html
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ViteTranslate simpleDemo</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### Create src/main.jsx
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import {
  TranslateContainer,
  Translate,
} from '@sepoina/vitetranslate-components';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <TranslateContainer predefined="it">
      <h1>
        <Translate>Esempio</Translate>
      </h1>
    </TranslateContainer>
  </React.StrictMode>
);
```
### Create public/locale
```bash
mkdir public
mkdir public/locale  
```

### Project Structure
Ensure your project structure resembles the one shown in [this image](https://github.com/sepoina/vitetranslate-rollup/blob/main/src/dev/Screenshot_20240108_002556.png).<br/>
![](https://github.com/sepoina/vitetranslate-rollup/blob/main/src/dev/Screenshot_20240108_002556.png)

### Run build process 
```bash
yarn run build
```

### Result
```term
yarn run v1.22.21
$ vite build
vite v5.0.11 building for production...
✓ 30 modules transformed.
| Vite-Translate ---------------------------------------------
| Load base translation table from  public/locale/it.json
| The file public/locale/it.json not exist, i make new one.
| Create new file.
| Correct writing operation public/locale/it.json
| Correct copy to dist/locale/it.json
| ------------------------------------------------------------
dist/index.html                  0.34 kB │ gzip:  0.24 kB
dist/assets/index-qXieG08j.js  143.97 kB │ gzip: 46.43 kB
✓ built in 1.15s
Done in 1.56s.
```

### Translation File
A file it.json will be created in public/locale/
it contain all static text in your app

```json
{
  "__lngVersion__": 1704670473651,
  "main_1dufh05": "Esempio"
}
```


### Development Server
```bash
yarn run dev
```

### Result
```term
yarn run v1.22.21
$ vite

::: Vite-Translate: Start translate service in development mode, not update translation table file, make a new build for this


  VITE v5.0.11  ready in 249 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

### Visit http://localhost:5173/. You should see the text "Esempio."



### Create en.json
Create a file en.json in public/locale/:
```json
{
  "__lngVersion__": 1704670473651,
  "main_1dufh05": "Example"
}
```

### Modify src/main.jsx
Change the line:
```jsx
<TranslateContainer predefined="it">
```
to:
```jsx
<TranslateContainer predefined="en">
```

Now, the page should display "Example."<br/>

Modify src/main.jsx to add a language switch button:

### Adding Language Switch Button
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { useContext, useState } from 'react';
import {
  TranslateContainer,
  TranslateContext,
  Translate,
} from '@sepoina/vitetranslate-components';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <TranslateContainer predefined="it">
      <h1>
        <Translate>Esempio</Translate>
      </h1>
      <SwitchLanguageButton newLang='it'/>
      <SwitchLanguageButton newLang='en'/>
    </TranslateContainer>
  </React.StrictMode>
);

function SwitchLanguageButton({newLang}) {
  const lang = useContext(TranslateContext);
  return (
      <button onClick={() => lang.proposeNewLanguage({lang: newLang})}>
      {newLang}
      </button>
  );
}
```

### See this Simple Example on StackBlitz
[https://stackblitz.com/edit/vitejs-vite-ygyyax?file=src%2Fmain.jsx](https://stackblitz.com/edit/vitejs-vite-ygyyax?file=src%2Fmain.jsx)
