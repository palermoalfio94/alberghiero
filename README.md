# Attività didattiche dell’istituto alberghiero

Attività interattive per gli studenti dell'istituto alberghiero.

Le attività sono organizzate in due sezioni: **Accoglienza turistica** e **TIC**.

Sito: https://palermoalfio94.github.io/alberghiero/

- **Che tipo di turista sei?** — questionario sul profilo del turista.
- **Trova la destinazione perfetta!** — attività di scelta della destinazione.
- **Missione valigia** — quattro clienti, oggetti da scegliere e proposte di viaggio da completare.
- **Parole in viaggio** — cruciverba con 15 parole e cercaparole con altre 15 parole, con schede PDF per gli studenti.

Il ripasso di Accoglienza **Il turista: completa la frase e vero o falso** è in `Accoglienza/ripasso-turista.html`: 30 completamenti e 24 vero/falso, con salvataggio locale e stampa delle risposte. Il vero/falso richiede solo di scegliere Vero o Falso; non è presente un pulsante per mostrare le soluzioni.

## TIC

- **Catalogo delle periferiche** (`TIC/catalogo-periferiche.html`): 18 illustrazioni originali, nomi e funzioni mescolati, quattro categorie inclusa l'unità centrale. Controllo solo alla fine e download PDF delle risposte.
- **Manuale tutto sbagliato** (`TIC/manuale-sbagliato.html`): 10 voci con esattamente 20 errori complessivi nei nomi, nelle funzioni e nelle categorie. Controllo finale e PDF del manuale ricostruito dallo studente.
- **Taboo delle periferiche** (`TIC/taboo-periferiche.html`): 20 carte di input, output e input/output, due squadre, turni da 60 secondi.

I primi due laboratori salvano localmente le risposte; il PDF è generato nel browser con jsPDF, distribuito con la sua licenza in `TIC/vendor/`. Non contiene soluzioni non scelte dallo studente e non viene inviato automaticamente al docente. Nessun contenuto sui componenti interni dell'unità centrale.

Giochi di Accoglienza per due squadre: `Accoglienza/taboo-accoglienza.html` (50 carte con tre parole vietate) e `Accoglienza/mimo-accoglienza.html` (50 azioni da mimare). Turni da 60 secondi, mazzo senza ripetizioni, punti manuali e tabellone separato nello stesso browser. Un punto per carta indovinata; passaggi e infrazioni valgono zero. Il vero/falso del ripasso richiede solo Vero/Falso, senza motivazione scritta.



- **Caccia alle periferiche** (`TIC/periferiche.html`) — cercaparole con 15 dispositivi da classificare come input, output o input/output. Nessun pulsante per mostrare le soluzioni.

- **[Operazione PC](https://palermoalfio94.github.io/alberghiero/TIC/)** — tre missioni su componenti del PC, input/output ed enigmi informatici, con punteggio massimo di 55 e attestato finale. [Istruzioni](TIC/README.md).

## Pubblicazione

GitHub Pages pubblica il ramo `main` dalla cartella principale (`/`).
La pagina iniziale è `index.html`; le attività sono in `Accoglienza/` e `TIC/`.
I PDF di Parole in viaggio sono in `Accoglienza/materiali-turismo/`.
Non sono necessarie installazioni o compilazioni.

Per aggiornare il sito, modificare i file HTML, effettuare un commit e inviarlo al ramo `main`.
Il file `.gitignore` esclude gli altri documenti scolastici dalla pubblicazione.
