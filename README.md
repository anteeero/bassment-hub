# Bassment Hub

App (PWA) per il registro di [@andreadeblasiobass](https://instagram.com/andreadeblasiobass): calendario, repertorio, dischi, numeri, Check.

- **Frontend**: `index.html` (+ `sw.js`, `manifest.webmanifest`, `icons/`), pubblicato con GitHub Pages.
- **Dati**: il Google Sheet "Registro Definitivo Da Bassment Shaolin", letto e scritto tramite l'app web di Apps Script (`apps-script/Code.gs`, funzione `doPost`).
- L'indirizzo dell'app web **non sta in questo repository**: si incolla una volta nell'app ("Collegamento al foglio") e resta salvato solo sul dispositivo.
- L'app si apre subito con l'ultima copia salvata e aggiorna i dati in sottofondo; funziona anche offline (in sola lettura).

## Aggiornare
- Modifiche all'interfaccia: basta un commit su `main`. Il telefono le prende alla prossima apertura.
- Modifiche al motore (`apps-script/`): vanno incollate nell'editor di Apps Script e serve una **nuova versione** della distribuzione "API app (PWA)". Nell'editor, `Code.gs` corrisponde a "Codice.gs"; `Push.gs` + `Notify.gs` stanno insieme nel file "Senza titolo.gs".

## Funzioni
- Aspetto (Impostazioni → Aspetto): palette Vinile (predefinita), Reel, Cantina, Grafite e Classica, ognuna chiara e scura. Il logo è un'immagine-maschera (`icons/logo-mask.png`, disegnata con Estrella: il file del font non è nel repository) che prende il colore della palette.
- Barra in basso scorrevole in orizzontale con tutte le sezioni su telefono e tablet; menu laterale fisso su schermi larghi.
- **Oggi**: una lista sola di cose da fare, raccolta da tutte le schede (video da segnare o programmare, foto, storie, Reddit, registrazioni, promemoria, numeri mancanti), con un pulsante per chiuderle e "Rimanda" (vale fino a domani, solo su quel dispositivo). Sotto: i numeri da tenere d'occhio, la prossima uscita e l'agenda dei prossimi 14 giorni.
- **Pubblicazione**: Instagram è un pulsante a quattro stati (Da montare, Montato, Programmato, Pubblicato) che scrive insieme le colonne "Stato" e "Programmato"; YouTube ne ha due. I ganci del tipo "? → 2006" non si mostrano: il gancio è sempre una frase.
- **Piano d'azione**: la scheda del foglio con filtri per stato e per chi se ne occupa; cambiando stato si aggiorna anche la data. "+ Promemoria" scrive nella scheda Promemoria.
- **Numeri**: quattro schede (Obiettivi, Video, Promozioni, Follower). Il prossimo traguardo follower (a passi di 100), la quota anglofona e la spesa del mese si leggono dal foglio; il tetto mensile delle promozioni è `PROMO_MESE` in `index.html`.
- **Sfide a due** (Brani → Sfide): due brani, si sceglie la linea più bella. La scelta sposta il **Gusto** (colonna V del Repertorio) come nella classifica Elo: ±0,15 a parità di Gusto, di più se vince il brano più debole. Punteggio e tier si ricalcolano con i pesi di sempre. Le anteprime vengono dalla iTunes Search API (30 secondi in streaming, senza chiave, circa 20 ricerche al minuto) e non si salvano. Le coppie già viste restano solo sul dispositivo.
- **Ganci e titoli** (Brani → Ganci): per ogni video propone frasi di gancio in inglese e il titolo YouTube da copiare. Le frasi con la fonte vengono dalla scheda **Ganci** del foglio (Brano, Artista, Anno, Tipo, Gancio, Parola in giallo, Angolo, Primo trivia, Fonte, Verifica, Nota); le altre si costruiscono da campioni, produttore e basso del Repertorio e del calendario, e restano "Da controllare" quando la fonte non è verificata. "Usa questo gancio" scrive la frase nella colonna Gancio della stagione. "Falle cercare a Claude" apre una richiesta già scritta: l'app non usa chiavi né servizi a pagamento. La scheda Ganci deve esistere, altrimenti la lettura del foglio fallisce.
- **Note lunghe**: Statistiche, Promozioni e Piano d'azione hanno una colonna **In breve** (una riga, massimo 160 caratteri; 90 nel Piano d'azione). L'app mostra quella e tiene la nota completa dietro "Tutta la nota", divisa in passaggi. Senza "In breve" mostra la prima frase.
- Didascalie Instagram/YouTube lette dal documento "Didascalie" su Drive, da copiare con un tocco. TikTok è stato tolto dall'app (decisione D-10, dicembre 2026): niente più spunte, promemoria o numeri di TikTok; nel registro follower si ripete l'ultimo numero di TikTok.
- Storie (scheda **Storie** del foglio, piano A-43): calendario con una rubrica al giorno, card nella pagina Oggi, spunta Pubblicata/Saltata e numeri (copertura, risposte + voti, uscite) da compilare. Notifica del mattino con la storia del giorno.
- Impostazioni (Opzioni nella barra in basso): notifiche, orari, categorie, calendario per Google Calendar (`…/exec?ics=1`), collegamento al foglio.
- Scrittura nel foglio in una sola chiamata (`hubSet`), con controllo che la riga non sia cambiata.
- Lettura veloce con il servizio avanzato Google Sheets, se attivo nel progetto Apps Script.
- Valutazione dei brani (Repertorio, colonne S-Y del foglio): cursori per Basso = riff (peso 3), Storia (peso 2) e Gusto (peso 2), ascolti Spotify in milioni (la notorietà 1-5 si calcola da lì, peso 2), interruttore Reel brevi. Punteggio su 45 calcolato nell'app (e nel foglio con due ARRAYFORMULA in X1 e Y1). Ordinamento per punteggio e filtri Reel brevi / Da valutare. Le colonne della valutazione non vengono copiate nell'Archivio scartati.

## Notifiche
- Web Push firmato in Apps Script (`Push.gs`, curva P-256 in JS puro: le chiavi nascono e restano nelle Proprietà dello script).
- `Notify.gs` controlla il foglio ogni ora (attivatore creato da `attivaNotifiche`): riepilogo del mattino alle 8 nel fuso del telefono, numeri della settimana la domenica alle 20, e la scheda **Promemoria** per avvisi liberi.
- Ogni notifica finisce anche nella scheda **Notifiche** del foglio.
- Alcune notifiche hanno bottoni (Fatto su YouTube, Segna pubblicato, Pubblicata/Programmata, Storia pubblicata): scrivono nel foglio senza aprire l'app.
