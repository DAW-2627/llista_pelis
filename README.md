# Mini projecte guiat: la llista de pel·lícules

## La situació

Ets l'única persona que programa en un grup petit. T'han demanat una pàgina per apuntar les pel·lícules i sèries que voleu veure. Cada cert temps, algú que la fa servir et demana una cosa nova, ja que et volen evitar l'avorriment. La feina sempre és la mateixa: afegir una peça a la pàgina que ja tens.

Al final tindràs una aplicació que:

- guarda els títols i no els perd quan tanques el navegador,
- es pot filtrar per plataforma i l'enllaç recorda el filtre,
- té un botó per copiar l'enllaç i enviar-lo,
- s'adapta al mode fosc del sistema,
- compta el temps de sessió.

## Abans de començar

Necessites un editor de text i un navegador. Crea una carpeta, `llista-pelis`, i a dins un fitxer `index.html`.

Obre la pàgina amb `http://`, no amb doble clic. Algunes funcions (guardar dades, copiar) no funcionen amb `file://`. El més fàcil: obre una terminal a la carpeta i escriu `python3 -m http.server 8000`, després ves a `http://localhost:8000`. Al VS Code pots fer servir l'extensió Live Server (és broma, no la teniu instal.lada).

Obre també la consola del navegador: F12, pestanya Console. Allà pots escriure codi i veure què passa.

Aquest fitxer ja el tens fet. Enganxa'l sencer i no el toquis més, excepte quan et digui que hi afegeixis codi:

```html
<!DOCTYPE html>
<html lang="ca">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>La llista de pel·lícules</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 640px; margin: 0 auto; padding: 24px; }
    .item { padding: 8px; border-bottom: 1px solid #ddd; }
    .fosc { background: #16181d; color: #e8e8e8; }
    .fosc .item { border-color: #333; }
    #missatge { min-height: 24px; font-weight: bold; }
  </style>
</head>
<body>
  <header>
    <h1>La llista de pel·lícules</h1>
    <p id="rellotge">0 s</p>
  </header>

  <nav id="filtres">
    <a class="filtre" href="?filtre=totes">Totes</a>
    <a class="filtre" href="?filtre=netflix">Netflix</a>
    <a class="filtre" href="?filtre=filmin">Filmin</a>
    <a class="filtre" href="?filtre=altra">Altres</a>
  </nav>

  <form id="formulari">
    <input id="camp-titol" type="text" placeholder="Títol" required>
    <select id="camp-plataforma">
      <option value="netflix">Netflix</option>
      <option value="filmin">Filmin</option>
      <option value="altra">Altra</option>
    </select>
    <button type="submit">Afegir</button>
  </form>

  <p id="missatge"></p>

  <ul id="llista"></ul>

  <footer>
    <button id="copiar">Copiar enllaç</button>
    <button id="esborrar">Esborrar-ho tot</button>
  </footer>

  <script>
    // Tot el JavaScript va aquí.
  </script>
</body>
</html>
```

Treballem sempre dins l'etiqueta `<script>`. El codi es va afegint de dalt a baix, en ordre. Si t'encalles, al final del document hi ha una llista de comprovacions.

---

## Fase 1. "Vull veure alguna cosa a la pàgina"

La primera petició és la més simple: que la pàgina ensenyi tres títols per començar.

### Trobar els elements

El navegador llegeix el teu HTML i en fa un arbre d'elements. Aquest arbre té un nom, el DOM, i l'objecte `document` n'és l'entrada. Per canviar el que veu l'usuari, primer has de trobar l'element.

Tens quatre maneres de buscar:

- `document.getElementById('llista')`: busca per `id`. Torna **un** element, perquè un `id` només pot existir una vegada.
- `document.getElementsByClassName('item')`: busca per classe. Torna una **HTMLCollection**.
- `document.querySelector('#llista')`: busca amb la mateixa sintaxi que el CSS. Torna el **primer** element que coincideix.
- `document.querySelectorAll('.filtre')`: busca amb sintaxi CSS. Torna una **NodeList**, una llista fixa que sí que té `forEach`.

La diferència entre HTMLCollection i NodeList la veuràs a la fase 3, quan importi de veritat.

### Variables

Una variable és una capsa amb un nom. Hi guardes un valor i el llegeixes pel nom. N'hi ha de tres tipus:

- `const`: el valor no canviarà. És la que faràs servir més.
- `let`: el valor pot canviar.
- `var`: la manera antiga. No respecta els blocs de codi i et farà perdre temps. No la facis servir.

### El codi d'aquesta fase

```js
// Elements de la pàgina que farem servir.
const llista = document.getElementById('llista');
const missatge = document.getElementById('missatge');
const rellotge = document.getElementById('rellotge');
const formulari = document.getElementById('formulari');

// Cada títol és un text amb aquesta forma: "Títol | plataforma".
const pelis = [
  'Dune | netflix',
  'Perfect Days | filmin',
  'The Bear | altra',
];

// Pinta la llista a la pàgina.
const pintar = () => {
  llista.innerHTML = '';

  for (const linia of pelis) {
    const li = document.createElement('li');
    li.className = 'item';
    li.textContent = linia;
    llista.appendChild(li);
  }
};

pintar();
```

`for...of` recorre la llista element per element. Dins del bucle, `linia` és un títol.

**COMPROVA**: recarrega la pàgina. Surten tres títols. A la consola, escriu `llista.children.length` i surt `3`.

**Si no surt res**: obre la consola i mira l'error. Les causes habituals són un `id` mal escrit al JavaScript o haver posat el codi abans de l'HTML.

---

## Fase 2. "Vull afegir títols jo mateix"

Ara la petició és que es puguin afegir títols des del formulari.

### Funcions

Una funció és una recepta amb nom. L'escrius una vegada i la fas servir quan vols.

```js
function saluda(nom) {
  return 'Hola, ' + nom;
}
```

Una **arrow function** és el mateix, escrit més curt. És la forma que veuràs a tot arreu:

```js
const saluda = (nom) => 'Hola, ' + nom;
```

Si la funció té una sola línia, no cal `return` ni claus. Si en té més, escrius les claus i el `return`.

### Esdeveniments

Un esdeveniment és una cosa que passa a la pàgina: un clic, un enviament de formulari, una tecla. `addEventListener` diu: quan passi això, executa aquesta funció.

### Closures

Una **closure** és una funció que recorda les variables del lloc on va néixer, encara que aquell lloc ja s'hagi acabat. Serveix per guardar un comptador que ningú de fora pot tocar.

```js
const crearComptador = () => {
  let n = 0;
  return () => {
    n = n + 1;
    return n;
  };
};

const comptarAfegides = crearComptador();
```

`comptarAfegides()` torna 1, després 2, després 3. La variable `n` viu dins la funció i sobreviu entre crides.

### El codi d'aquesta fase

Afegeix-ho al final del `<script>`, abans de `pintar();`. Canvia `const pelis` per `let pelis`, perquè ara la llista canviarà.

```js
const crearComptador = () => {
  let n = 0;
  return () => {
    n = n + 1;
    return n;
  };
};

const comptarAfegides = crearComptador();

formulari.addEventListener('submit', (esdeveniment) => {
  esdeveniment.preventDefault();

  const titol = document.getElementById('camp-titol').value.trim();
  const plataforma = document.getElementById('camp-plataforma').value;

  if (titol === '') {
    return;
  }

  pelis.push(titol + ' | ' + plataforma);
  formulari.reset();
  pintar();

  const total = comptarAfegides();
  missatge.textContent = 'Afegida: ' + titol + ' (' + total + ' en aquesta sessió)';
});
```

`preventDefault()` atura el comportament normal del formulari, que seria recarregar la pàgina i perdre-ho tot.

**COMPROVA**: afegeix tres títols. Surten a la llista i el missatge compta 1, 2, 3.

**REPTE**: canvia el text del missatge perquè no ensenyi el títol, només el total.

---

## Fase 3. "Ho perdem tot quan tanquem"

Aquesta és la petició que fa canviar el projecte de nivell. Les dades han de quedar-se.

### localStorage

`localStorage` és un armari del navegador per a cada web. Hi guardes **text**. Quan tanques el navegador, les dades continuen allà.

```js
localStorage.setItem('clau', 'valor');
localStorage.getItem('clau');
localStorage.removeItem('clau');
```

La clau és un nom que tries tu. El valor és sempre text, mai una llista ni un número.

Nosaltres guardarem la llista sencera com un sol text, amb un salt de línia entre cada títol. `join('\n')` uneix una llista en un text. `split('\n')` fa el contrari: parteix un text i en torna una llista.

### El codi d'aquesta fase

```js
const desar = () => {
  localStorage.setItem('pelis', pelis.join('\n'));
};

const carregar = () => {
  const desat = localStorage.getItem('pelis');

  if (desat === null) {
    return;
  }

  pelis = desat.split('\n');
};

carregar();
```

I crida `desar()` dins del `submit`, just després de `pelis.push(...)` i abans de `pintar()`.

**COMPROVA**: afegeix un títol, prem F5. Ha de continuar allà.

### L'HTMLCollection viva

Ara ve la part que et pot confondre. Escriu això a la consola:

```js
const items = document.getElementsByClassName('item');
items.length;
```

Afegeix un títol des del formulari i torna a escriure `items.length` **sense tornar a buscar**. El número ha canviat.

Una HTMLCollection està **viva**: mira la pàgina en aquell moment, no en el moment en què la vas crear. Una NodeList, la que surt de `querySelectorAll`, és una **fotografia**: es queda com estava.

Per això, si vols comptar o recórrer elements i els estàs canviant al mateix temps, fes servir `querySelectorAll`. I si vols una dada que no canviï sola, guarda el número en una variable.

**REPTE**: amb `document.querySelectorAll('.item').length`, escriu a la consola quants títols es veuen després de filtrar. Compara-ho amb `pelis.length`.

---

## Fase 4. "Vull enviar la llista filtrada"

Petició: que l'enllaç porti el filtre a dins. Així, quan l'envies a algú, veu exactament el que veus tu.

### L'adreça té parts

```text
http://localhost:8000/index.html?filtre=netflix
                                  \-------------/
                                    la consulta
```

Tota la part que ve després del `?` és la **consulta**. Cada dada té un nom i un valor. Si n'hi ha més d'una, es separen amb `&`: `?filtre=netflix&cerca=dune`.

- `window.location` és l'adreça actual. `window.location.search` és només la consulta.
- `URLSearchParams` llegeix i escriu la consulta: `get('nom')` per llegir, `has('nom')` per preguntar si existeix, `set('nom', 'valor')` per canviar, `toString()` per convertir-ho en text.
- `history` és la llista de pàgines que has visitat. `history.pushState(null, '', '?filtre=netflix')` canvia l'adreça **sense recarregar la pàgina** i deixa el pas enrere disponible. `history.replaceState` fa el mateix, però no el deixa.

### El codi d'aquesta fase

Primer, el filtre actual:

```js
const filtreActual = () => {
  const params = new URLSearchParams(window.location.search);
  return params.get('filtre') || 'totes';
};
```

El `||` vol dir: si el valor és buit, fes servir això altre.

Ara canvia la funció `pintar` per aquesta:

```js
const pintar = () => {
  llista.innerHTML = '';
  const filtre = filtreActual();

  for (const linia of pelis) {
    if (filtre !== 'totes' && !linia.toLowerCase().includes(filtre)) {
      continue;
    }

    const li = document.createElement('li');
    li.className = 'item';
    li.textContent = linia;
    llista.appendChild(li);
  }
};
```

`continue` salta a la següent volta del bucle. `includes` mira si un text conté un altre text. `toLowerCase` ho passa tot a minúscules per comparar igual.

I ara els enllaços del menú. Volem que canviïn l'adreça sense recarregar:

```js
const filtres = document.querySelectorAll('.filtre');

filtres.forEach((enllac) => {
  enllac.addEventListener('click', (esdeveniment) => {
    esdeveniment.preventDefault();

    const params = new URLSearchParams(enllac.href);
    const nom = params.get('filtre');

    history.pushState(null, '', '?filtre=' + nom);
    pintar();
  });
});
```

`enllac.href` és l'adreça completa d'aquell enllaç. La llegim com una consulta i en traiem el nom del filtre.

**COMPROVA**, per aquest ordre:

1. Fes clic a `Netflix`. L'adreça passa a `?filtre=netflix` i la llista s'aprima, sense parpelleig.
2. Prem F5. El filtre es manté. Viu a l'adreça, no al codi.
3. Prem el botó enrere. Torna al filtre anterior.

**REPTE**: afegir una segona dada, `cerca=`, des d'un camp de text. El filtre i la cerca han de funcionar al mateix temps.

---

## Fase 5. "Vull enviar-ho amb un clic"

Petició: un botó per copiar l'enllaç al porta-retalls. Ja existeix a la pàgina, però no fa res.

El navegador copia amb `navigator.clipboard.writeText(text)`.

Copiar no és instantani: el navegador ha de demanar permís i l'usuari pot tardar o dir que no. Per això no torna el resultat directament. Li donem una funció per quan acabi bé, amb `.then`, i una altra per si falla, amb `.catch`.

Llegeix-ho així: "copia això; quan ho hagis fet, fes allò; si no has pogut, fes això altre".

```js
const botoCopiar = document.getElementById('copiar');

botoCopiar.addEventListener('click', () => {
  navigator.clipboard.writeText(window.location.href)
    .then(() => {
      missatge.textContent = 'Enllaç copiat.';
    })
    .catch(() => {
      missatge.textContent = 'El navegador no ha deixat copiar.';
    });
});
```

**COMPROVA**: tria un filtre, prem el botó, enganxa amb Ctrl+V en un altre lloc. L'enllaç porta el filtre a dins.

**Si no funciona**: comprova que l'adreça comença per `http://localhost` i no per `file://`.

---

## Fase 6. "De nit em fa mal als ulls"

Última petició gran: que la pàgina segueixi el tema del sistema i que mostri el temps de sessió.

### matchMedia

`window.matchMedia('(prefers-color-scheme: dark)')` fa una pregunta de CSS des de JavaScript i torna dues coses útils:

- `matches`: `true` si la condició es compleix ara.
- `addEventListener('change', funcio)`: executa la funció quan la condició canvia.

```js
const temaFosc = window.matchMedia('(prefers-color-scheme: dark)');

const aplicarTema = (consulta) => {
  document.body.classList.toggle('fosc', consulta.matches);
};

aplicarTema(temaFosc);
temaFosc.addEventListener('change', aplicarTema);
```

`classList.toggle('fosc', condicio)` posa la classe si la condició és certa i la treu si és falsa.

**COMPROVA**: canvia el tema del sistema operatiu. La pàgina canvia sola, sense recarregar.

### Moure la pàgina on toca

`window.scrollTo` mou la finestra. Se li dona un objecte amb `top` i `behavior`.

`offsetTop` és la distància en píxels entre un element i la part de dalt de la pàgina.

Afegeix-ho dins del `submit`, al final:

```js
window.scrollTo({ top: llista.offsetTop - 16, behavior: 'smooth' });
```

Amb `'smooth'` el moviment és suau. Sense, és un salt.

### El temps

Dues funcions per executar codi més tard:

- `setTimeout(funcio, mil·lisegons)`: executa la funció **una vegada**, passat aquest temps. 1000 mil·lisegons és 1 segon.
- `setInterval(funcio, mil·lisegons)`: executa la funció **cada vegada** que passa aquest temps. Per aturar-lo cal `clearInterval(identificador)`.

Torna el missatge a desaparèixer sol. Canvia la línia `missatge.textContent = ...` del `submit` per això:

```js
missatge.textContent = 'Afegida: ' + titol + ' (' + comptarAfegides() + ' en aquesta sessió)';

setTimeout(() => {
  missatge.textContent = '';
}, 3000);
```

I un rellotge de sessió:

```js
let segons = 0;

setInterval(() => {
  segons = segons + 1;
  rellotge.textContent = segons + ' s';
}, 1000);
```

**COMPROVA**: el comptador del capdamunt puja cada segon i el missatge desapareix sol al cap de tres segons.

**REPTE**: un compte enrere de 10 segons que s'aturi amb `clearInterval` quan arribi a zero.

---

## Fase 7. "Fes-ho teu"

Tria un d'aquests tres. Tots fan servir el que ja tens escrit.

**A. Comptador de visibles.** Sota la llista, un text que digui `3 de 7`. Ha de canviar en filtrar i en afegir.

Pistes: `document.querySelectorAll('.item').length` per comptar el que es veu, `pelis.length` per al total, i `pintar` és el lloc on s'actualitza.

**B. Mode marató.** Un botó que arrenqui 25 minuts. El rellotge mostra el que queda. Quan arriba a zero, surt un missatge, la pàgina baixa fins al missatge i el temporitzador s'atura.

Pistes: `setInterval` restant de segon en segon, una variable per a l'identificador, `clearInterval` quan arriba a `0`.

**C. Enllaç complet.** El filtre ha de conservar la cerca i la cerca el filtre. L'adreça ha de portar les dues dades sempre.

Pistes: `URLSearchParams` amb `get` per llegir, `set` per canviar, `toString()` per fer l'adreça nova.

---

## Lliurament

Comprova això abans de donar-ho per acabat:

- Afegeixo un títol i continua després de F5.
- El filtre viu a l'adreça i es manté en recarregar.
- El botó enrere desfà el canvi de filtre.
- El botó de copiar posa l'adreça al porta-retalls.
- La pàgina canvia de tema quan canvio el sistema.
- La pàgina baixa fins a la llista en afegir.
- El rellotge compta i el missatge desapareix sol.
- La consola no mostra cap error en vermell.

## Què has fet servir i on

| Concepte | Fase |
| --- | --- |
| `const`, `let`, `var` | 1. Totes les variables. |
| `getElementById` | 1. Trobar `llista`, `formulari`, botons. |
| `querySelectorAll` | 4. Recórrer els enllaços del filtre. |
| `getElementsByClassName` | 3. Veure una HTMLCollection viva. |
| `querySelector` | 7A. Comptar elements visibles. |
| HTMLCollection | 3. Per què el número canvia sol. |
| Arrow function | 1 a 6. Totes les funcions. |
| Closure | 2. El comptador de la sessió. |
| `localStorage` | 3. Desar i carregar. |
| `window.location` | 4 i 5. Llegir i copiar l'adreça. |
| `URLSearchParams` | 4. Llegir i escriure el filtre. |
| `history` | 4. Canviar l'adreça sense recarregar. |
| `navigator.clipboard` | 5. Copiar l'enllaç. |
| `matchMedia` | 6. Tema clar o fosc. |
| `scrollTo` | 6. Baixar fins a la llista. |
| `setTimeout` | 6. Esborrar el missatge. |
| `setInterval` | 6. El rellotge de sessió. |

## Si t'encalles

1. Obre la consola. La primera línia en vermell diu el fitxer i el número de línia.
2. Comprova que els `id` de l'HTML i els noms del JavaScript coincideixen lletra per lletra.
3. Posa `console.log` davant d'una línia per veure què hi ha dins d'una variable.
4. Si la llista surt buida després de recarregar, mira la pestanya Application del navegador, secció Local Storage.
