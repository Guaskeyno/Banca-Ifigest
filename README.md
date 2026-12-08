# Banca Ifigest — sito web

Sito statico in HTML, CSS e JavaScript. Il linguaggio visivo (tipografia Lato + Meghana, set di icone UIkit, bottoni a pillola, navigazione con dropbar, fasce colore con righe verticali) è ripreso dal sito di riferimento; marchio Banca Ifigest su fondo `#DDE9EE` con testo `#003B4C` in tutte le pagine, tranne Il Gruppo che usa il logo Ifigest Gruppo Bancario e `#003B4C` come colore principale (voci di menu selezionate `#005A7C`), testi e immagini specifici di Banca Ifigest.

## Struttura

```
*.html                      pagine generate (non modificare a mano)
assets/
  css/theme.css             tema del sito
  js/main.js                script del sito (menu mobile, ricerca)
  js/search-index.js        indice di ricerca (generato)
  fonts/                    Meghana (webfont)
  img/                      logo e favicon
  vendor/uikit/             libreria UIkit 3.25.25 (MIT), css e js separati
tools/build.py              generatore delle pagine
```

## Modificare i contenuti

Header, sotto-navigazione, sezione "Sedi e Contatti" e footer sono condivisi da tutte le pagine. Le pagine si generano da `tools/build.py`:

```bash
python3 tools/build.py
```

## Anteprima locale

```bash
python3 -m http.server 8000
```

Poi apri http://localhost:8000.

## Segnaposto da completare

- Immagini: testate caricate in `assets/img/pages/`; i blocchi ancora senza immagine (compresi i 5 loghi del Gruppo) sono elencati in `assets/img/pages/README.md`. Estensioni accettate: `.jpg`, `.jpeg`, `.png`, `.svg`, `.webp`.
- Link senza destinazione (`#`): documenti PDF, segnalazione interna whistleblowing, schede prodotto MIFID II.
- Testo provvisorio (Lorem ipsum): Collocamento (Club Deal, FIA, Certificati, Polizze); Gestioni Patrimoniali (due sezioni); due blocchi ciascuna su Prodotti Assicurativi, Richiedi il tuo POS, Finanza Strutturata, Lombard Loans, Debt Advisory.
- Trasparenza, Dichiarazione di Accessibilità e Disconoscimento operazioni (link nel footer) riprendono i contenuti delle pagine corrispondenti di bancaifigest.com, con il layout di Whistleblowing.
- Area Soci e Informazioni: i documenti puntano ai file su bancaifigest.com.
- Le quattro Divisioni (Private Banking, Corporate & Investment Banking, Asset Management, Global Capital Markets) sono sezioni della pagina Il Gruppo, senza pagine dedicate. Finanza Strutturata, Lombard Loans e Debt Advisory restano online ma non sono collegate dal menu.

## Privacy Policy

Il testo di `privacy-policy.html` è copiato dalla privacy policy Iubenda di Banca Ifigest (https://www.iubenda.com/privacy-policy/58439536) e salvato in `content/privacy-policy.html`. Non si aggiorna automaticamente: quando la policy su Iubenda cambia, aggiornare quel file (e la data "Ultima modifica" in `tools/build.py`) e rigenerare le pagine.

## Lavora con noi

Il modulo di candidatura (`lavora-con-noi.html`) è validato in `assets/js/main.js`. Il sito è statico, quindi l'invio delle email richiede un servizio esterno che riceva il modulo (con il CV allegato) e lo inoltri a `recruiting@bancaifigest.it` oppure, se è scelta L&B Partners SpA, solo a `recruiting@lbpartners.it` (campo `destinatari`). Finché `CAREERS_FORM_ENDPOINT` in `tools/build.py` è vuoto, il modulo segnala che l'invio non è ancora attivo.
