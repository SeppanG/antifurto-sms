# App SMS Antifurto BTicino – versione 0.4

## Cosa fa
Scegli le zone (1-8), l'app compone il messaggio `CUST:` + zone in ordine crescente
(es. zone 1,2,4,8 → `CUST:1248`) e apre Messaggi con numero e testo già pronti.
Tu premi solo "Invia". iOS non permette l'invio automatico senza conferma.

Pulsanti: verde "Attiva" (`CUST:<zone>`), blu "Verifica stato" (`SYS ?`), rosso "Disattiva" (`SYS OFF`).
Configurazione (pagina separata, icona ⚙️, si apre da sola al primo avvio): numero della centrale
e nomi delle zone, più un interruttore per mostrare o nascondere
il messaggio da inviare nella pagina principale. Nella pagina principale compaiono solo le zone con un nome, già attive:
tocchi quelle da escludere prima di inviare.

## Regole confermate
- Zone in ordine crescente, senza separatori. Nessun PIN.
- Attivazione `CUST:<zone>`, disattivazione `SYS OFF`, stato `SYS ?`. Un solo numero di centrale.

## Opzione A – Web app (index.html)
Funziona su iPhone e Android. Per installarla come icona:
1. Va pubblicata su un indirizzo web (es. GitHub Pages, gratuito; posso prepararlo io).
2. Aprila in Safari → Condividi → "Aggiungi alla schermata Home".
Numero e ultime zone scelte restano salvati sul telefono.

## Opzione B – Scorciatoia iOS (nessuna installazione)
App Comandi → "+" → aggiungi azioni in questo ordine:
1. **Scegli dall'elenco** – elementi: 1 2 3 4 5 6 7 8, attiva "Seleziona più elementi".
2. **Combina testo** – testo: "Elemento scelto", separatore: **Personalizzato** lasciato vuoto.
3. **Testo** – scrivi `CUST:` e subito dopo inserisci la variabile "Testo combinato".
4. **Invia messaggio** – messaggio: variabile "Testo"; destinatario: numero della centrale;
   disattiva "Mostra quando eseguito" se vuoi meno passaggi (iOS può comunque chiedere conferma).
Nota: l'elenco restituisce le zone nell'ordine in cui le tocchi; toccale in ordine crescente.
Puoi creare anche scorciatoie fisse (es. "Inserisci tutto" = `CUST:12345678`) da mettere su Home o widget.

## Android (dopo)
La web app funziona già anche su Android. In futuro si può fare un'app nativa
(es. Flutter) che su Android può inviare l'SMS anche senza aprire Messaggi.
