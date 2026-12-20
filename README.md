# Classifica giochi tra amici

Pagina mobile del Gruppo BANG per registrare le partite di BANG!, Uno, Samurai Sword e altri
giochi da tavolo, con classifica generale e per singolo gioco.

- Persone iniziali: Davide, Sara, Simone e Nico.
- Giochi iniziali: BANG!, Uno e Samurai Sword.
- Si possono aggiungere persone e giochi.
- Ogni partita può avere uno o più vincitori e note facoltative.
- La pagina è ospitata su GitHub Pages.
- I dati condivisi stanno in Firebase Firestore.
- Ogni modifica a una partita usa una transazione e un numero di revisione:
  se due persone modificano la stessa partita, la seconda modifica viene
  bloccata invece di sovrascrivere la prima.
- Il link da condividere contiene un codice stanza non indovinabile dopo
  `#room=`. Chi possiede quel link può modificare i dati: va mandato solo
  agli amici.

## Prova locale

Prima del collegamento Firebase, aprire `index.html` mostra la modalità prova
locale: i dati restano solo sul dispositivo usato. Per forzarla anche dopo il
collegamento, aggiungere `?demo=1` all'indirizzo.

## Collegamento Firebase (una sola volta)

1. Aprire <https://console.firebase.google.com/> con il proprio account Google.
2. Creare un progetto, `statistiche-gruppo-bang`. Google Analytics
   non serve e può restare disattivato.
3. Nel menu del progetto aprire **Firestore Database** e scegliere
   **Crea database**.
4. Scegliere una posizione europea, per esempio `eur3` se proposta.
5. Scegliere la modalità di produzione/bloccata. Non usare la modalità test
   come configurazione definitiva.
6. Aprire la scheda **Regole**, sostituire tutto il contenuto con quello del
   file `firestore.rules` di questa repository e pubblicare.
7. Tornare alla panoramica del progetto e registrare un'app **Web** con il
   pulsante `</>`. Firebase Hosting non serve: la pagina sta su GitHub Pages.
8. Copiare l'oggetto `firebaseConfig` mostrato da Firebase e inserirlo in
   `index.html`. Nel progetto attuale è già stato inserito.

I valori di `firebaseConfig` identificano il progetto e sono destinati a stare
nella pagina Web; non sono la password dell'account Google. La protezione dei
dati è affidata alle regole Firestore e al codice stanza nel link.

## Pubblicazione su GitHub Pages

1. Caricare `index.html`, `firestore.rules`, `README.md` e `.nojekyll` nella
   repository.
2. In **Settings → Pages**, pubblicare dal ramo `main`, cartella `/ (root)`.
3. Aprire per primo il sito pubblicato: la pagina genera il codice stanza e lo
   aggiunge all'indirizzo dopo `#room=`.
4. Dalla sezione **Persone e giochi** copiare o condividere quel link completo
   con gli amici. Non condividere l'indirizzo senza `#room=...`, altrimenti
   ogni telefono potrebbe creare una stanza diversa.
5. Su iPhone: aprire il link in Safari, toccare **Condividi** e poi
   **Aggiungi alla schermata Home**.

## Note sui dati

- Nascondere una persona o un gioco non cancella lo storico.
- Eliminare una partita la marca come eliminata (`deleted=true`) in Firestore:
  sparisce da classifica e storico, ma resta recuperabile dalla console.
- La classifica viene calcolata dai partecipanti e dai vincitori di ogni
  partita non eliminata: con più vincitori, ognuno riceve una vittoria.
