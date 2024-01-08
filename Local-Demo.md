### Creare una demo locale

l'ambiente deve avere node.js e yarn o npm. In questo esempio vedremo yarn <br/>
crea un package.json su "./vite-translate-demo-local"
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
### Installazione

```bash
 yarn install
```

### Ambiente Vite
Crea vite.config.js [vedi quello della demo complessa online](https://stackblitz.com/edit/vitejs-vite-reqsax?file=vite.config.js)
la lingua predefinita in questo esempio è 'it.json'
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

### Crea index.html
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

### Crea src/main.jsx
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
### Crea public/locale
```bash
mkdir public
mkdir public/locale  
```

### Dovresti avere una struttura di questo tipo:
![](https://github.com/sepoina/vitetranslate-rollup/blob/main/src/dev/Screenshot_20240108_002556.png)

### Esegui una build
```bash
yarn run build
```

### Otterrai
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

### Nella cartella public/locale/ verrà creato un file it.json che conterrà
```json
{
  "__lngVersion__": 1704670473651,
  "main_1dufh05": "Esempio"
}
```
si tratta del file che conterrà tutte le traduzioni dei testi statici della tua react-app

### Lancia un server di development
```bash
yarn run dev
```

### Otterrai
```term
yarn run v1.22.21
$ vite

::: Vite-Translate: Start translate service in development mode, not update translation table file, make a new build for this


  VITE v5.0.11  ready in 249 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

### Apri ora  http://localhost:5173/ sul browser
Dovresti trovare solo la scritta esempio


### Crea in public/locale/ un file chiamato en.json 
```json
{
  "__lngVersion__": 1704670473651,
  "main_1dufh05": "Example"
}
```

### Modifica in src/main.jsx
la riga 
```jsx
<TranslateContainer predefined="it">
```
in 
```jsx
<TranslateContainer predefined="en">
```

La pagina http://localhost:5173/ ora dovrebbe contenere Example<br/>

Non ti resta che implementare un pulsante di cambio lingua. Ecco una versione semplificata di src/main.jsx con il pulsante:

### Modifica src/main.jsx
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

### Vedi su StackBlitz l'esempio
[https://stackblitz.com/edit/vitejs-vite-ygyyax?file=src%2Fmain.jsx](https://stackblitz.com/edit/vitejs-vite-ygyyax?file=src%2Fmain.jsx)
