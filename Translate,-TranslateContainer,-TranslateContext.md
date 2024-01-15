### Considera questo esempio semplice
```jsx
import { TranslateContainer,  Translate, TranslateContext } from '@sepoina/vitetranslate-components';
export default functin App() { 
  return (
     <TranslateContainer predefined="it">
        <h1>
          <Translate>Esempio</Translate>
        </h1>
     </TranslateContainer>
  );
}
```

I due componenti indispensabili sono **TranslateContainer **e **Translate**. Il primo segna il context e probabilmente sarà alla radice della tua app. E' disponibile inoltre un oggetto **TranslateContext **che serve per cambiare la lingua corrente.

### TranslateContainer
Proprietà:
* predefined="it" lingua nel formato iso 

### Translate
Implementazioni:

Standard
```jsx
Translate>Esempio</Translate>
```
Forma sintetica
```jsx
<Translate t="Di nostra vita" />
```

Con testo derivante da costante iniettata da babel
```jsx
// costante in linea
<Translate c={'_%_Mi ritrovai in una selva oscura_%_'} />
// oppure
const extra = '_%_Stringa inserita in una costante testuale_%_';
return <Translate c={extra} />
```

Con testo e parametri
```jsx
<Translate a={['Virgilio', 'Dante']}>
   Questo tizio si chiama %s ed è amico di %s
</Translate>
// oppure singolo parametro
<Translate
   t="Esco dal programma se vuoi tra %s secondi."
   a={60 - currentNumber}
/>
// o array di valori
<Translate
   t="Vigorovea ha %s abitanti e %s capre"
   a={[20219 + currentNumber, 943 - currentNumber]}
/>
```

### TranslateContext
Metodo per conoscere la lingua corrente o cambiare lingua. Va usato all'interno di un TranslateContainer.

Lettura della lingua corrente:
```jsx
  // prendi la ligua corrente
  const lang = useContext(TranslateContext);
  console.log(lang.id);
```

Cambio della lingua corrente:
```jsx
  // prendi la ligua corrente
  const lang = useContext(TranslateContext);
  lang.proposeNewLanguage({
      lang: 'en',
      onStart: () => { console.log("start"); }, // a inizio caricamento
      onDone: (isOk) => { isOk && console.log("cambio lingua effettuato";) }, // a fine caricamento isOk - true o false
      onError: (error) => { console.log("lingua en non trovata"); }, // in caso di errore, struttura error
    });
```

Esempio di implementazione di un pulsante di rotazione delle lingue:
```jsx
/* eslint-disable react/prop-types */
import { useContext, useState } from 'react';
import { TranslateContext, Translate } from '@sepoina/vitetranslate-components';

export default function TranslateButton() {
  // stato del bottone e allarmi
  const [state, setState] = useState({ btt: 'enabled', err: false });
  // prendi la ligua corrente
  const lang = useContext(TranslateContext);
  // proponi la prossima lingua
  const nextLanguageId = WhatNext(lang?.id);
  // setta nuova lingua
  const proposeNewLanguage = (id) => {
    lang.proposeNewLanguage({
      lang: id,
      onStart: () => {
        setState({ btt: 'disabled', err: false });
      }, // a inizio caricamento
      onDone: (isOk) => {
        isOk && setState({ btt: 'enabled', err: false });
      }, // a fine caricamento isOk - true o false
      onError: (error) => {
        setState({ btt: 'enabled', err: error });
      }, // in caso di errore, struttura error
    });
  };
  return (
    <>
      <button
        className={
          state.btt === 'enabled' ? 'button-enabled' : 'button-disabled'
        }
        onClick={() => proposeNewLanguage(nextLanguageId)}
      >
        <Translate>Passa alla lingua</Translate> -&gt; {nextLanguageId}
      </button>
      <br />
      <br />
      <button
        className={
          state.btt === 'enabled' ? 'button-enabled' : 'button-disabled'
        }
        onClick={() => proposeNewLanguage('bl')}
      >
        <Translate>Passa alla lingua</Translate> (inexistant) -&gt; bl
      </button>
      <br />
      <br />
      <StatusError errState={state} />
    </>
  );
}

function WhatNext(l) {
  const nextLanguageId = {
    it: 'en',
    en: 'cn',
    cn: 'fr',
    fr: 'ko',
    ko: 'de',
    de: 'it',
  };
  if (l && nextLanguageId[l]) return nextLanguageId[l];
  return 'it';
}

function StatusError({ errState }) {
  return (
    <>
      {errState.err ? (
        <h4 style={{ color: 'red' }}>
          <Translate
            t={'_%_errore: la lingua %s non ha un file json corretto_%_'}
            a={errState.err.inexistID}
          />
        </h4>
      ) : (
        <h4 style={{ color: 'green' }}>
          <Translate>nessun errore</Translate>
        </h4>
      )}
    </>
  );
}
```