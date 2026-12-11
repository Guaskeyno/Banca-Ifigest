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
- Tutti i documenti sono collegati (nessun link `#`), tranne il PDF “Gestione dei consensi alle Terze Parti” (Informazioni), in attesa del file.
- Collocamento (`collocamento.html`): pagina mantenuta ma scollegata dal sito (fuori dal menu, dalla ricerca interna e con `noindex`), in attesa dei nuovi contenuti; per ricollegarla, riaggiungerla in `NAV` e toglierla da `UNLINKED` in `tools/build.py`. Le sue immagini di testata sono passate a Investimenti ESG.
- Investimenti ESG (`investimenti-esg.html`, menu Prodotti e Servizi): tutti i contenuti di bancaifigest.com/investimenti-esg/, con i documenti ESG in `documenti/SostenibiltaESG/`.
- Testo provvisorio (Lorem ipsum): Collocamento (Club Deal, FIA, Certificati, Polizze); Gestioni Patrimoniali (due sezioni); due blocchi ciascuna su Prodotti Assicurativi, Richiedi il tuo POS, Finanza Strutturata, Lombard Loans, Debt Advisory.
- Trasparenza, Dichiarazione di Accessibilità e Disconoscimento operazioni (link nel footer) riprendono i contenuti delle pagine corrispondenti di bancaifigest.com, con il layout di Whistleblowing.
- Le quattro Divisioni (Private Banking, Corporate & Investment Banking, Asset Management, Global Capital Markets) sono sezioni della pagina Il Gruppo, senza pagine dedicate. Lombard Loans e Debt Advisory restano online ma non sono collegate dal menu.

## Privacy Policy

Il testo di `privacy-policy.html` è copiato dalla privacy policy Iubenda di Banca Ifigest (https://www.iubenda.com/privacy-policy/58439536) e salvato in `content/privacy-policy.html`. Non si aggiorna automaticamente: quando la policy su Iubenda cambia, aggiornare quel file (e la data "Ultima modifica" in `tools/build.py`) e rigenerare le pagine.

## Lavora con noi

La pagina `lavora-con-noi.html` non ha più un modulo: le candidature si inviano via email a `risorseumane@bancaifigest.it` (costante `CAREERS_EMAIL` in `tools/build.py`). Il codice di validazione del vecchio modulo in `assets/js/main.js` è inattivo (si attiva solo se la pagina contiene `#tm-careers-form`).

## Messa online (IT)

Il sito è statico: basta copiare le pagine `.html` e le cartelle `assets/` e `documenti/` nella radice del dominio **https://bancaifigest.it/**, su qualsiasi hosting. Le cartelle `tools/` e `content/` e questo README servono solo per modificare il sito e non vanno pubblicati. I collegamenti sono tutti relativi: non serve modificare nulla per il nuovo dominio. Assicurarsi che anche `www.bancaifigest.it` porti allo stesso sito.

## Documenti (PDF, Excel, Word)

Tutti i documenti (PDF, Excel, Word) collegati dal sito sono ospitati nel sito stesso, nella cartella `documenti/`: il sito non dipende dal vecchio bancaifigest.com né dall'hosting scelto.

- Nel generatore i link restano scritti con l'indirizzo originale di bancaifigest.com; `tools/build.py` li sostituisce in automatico con la copia in `documenti/` (stesso percorso, senza `PDF/`; i vecchi caricamenti WordPress sono in `documenti/archivio/`). Se la copia manca, il link resta quello originale e il generatore lo segnala.
- Per aggiornare un documento: sostituire il file in `documenti/` mantenendo nome e percorso.
- Per aggiungerne uno nuovo: inserire il link nel generatore e copiare il file nel percorso corrispondente in `documenti/`.
- `tools/documenti-origine.csv` elenca per ogni documento l'indirizzo originale e il nuovo percorso (utile all'IT per eventuali reindirizzamenti dal vecchio sito).

## Link per le firme email

L'informativa privacy usata nelle firme email è `documenti/informativa-privacy.pdf`. Indirizzo da usare nelle firme:

https://bancaifigest.it/documenti/informativa-privacy.pdf

Per aggiornarla in futuro basta sostituire il file mantenendo lo stesso nome e percorso: il link nelle firme resta valido. Il link funziona dal giorno in cui il sito è online su bancaifigest.it.

## Accessibilità

La Dichiarazione di Accessibilità dichiara il sito "parzialmente conforme" (UNI EN 301549 / WCAG 2.2 AA): le pagine web rispettano i criteri, i PDF collegati non ancora. Quando i PDF saranno corretti, tornare a "conforme" e togliere il blocco "Contenuti non accessibili" in `tools/build.py`. Per le pagine web:
- indicatore di focus visibile anche su fondo scuro (`:focus-visible` in `assets/css/theme.css`);
- nessuno scorrimento orizzontale a 320px di larghezza (parole e URL lunghi vanno a capo);
- le animazioni hero oltre i 5 secondi hanno il pulsante pausa/riproduci (`.tm-video-toggle`);
- i testi in un'altra lingua hanno l'attributo `lang` (es. il paragrafo PSD2 in inglese su Informazioni);
- ogni immagine nuova ha un testo alternativo, ogni campo ha un'etichetta.
L'indirizzo a cui si applica la dichiarazione è `ACCESSIBILITY_SITE_URL` in `tools/build.py`.
