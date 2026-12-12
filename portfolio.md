---
name: Wynn Utilities
tagline: Avvisi automatici sui dati pubblici di un gioco
description: Quattro strumenti che leggono i dati pubblici di Wynncraft, un gioco di ruolo dentro Minecraft, e mandano avvisi su Discord quando succede qualcosa che ti riguarda, come un giocatore che entra nel tuo server, qualcuno che si comporta in modo sospetto o un oggetto da costruire con le statistiche che cerchi.
highlight: Avvisi in tempo reale da dati pubblici
stack:
  - Python
languages: [Python]
types: [tool, automation, api]
priority: 3
status: finished
start_date: 2022-05
end_date: 2023-02
---

## Contesto

Wynncraft è un gioco di ruolo che vive dentro Minecraft e pubblica i dati dei suoi giocatori: chi è online, in che server, con che classe, quante ore ha giocato, quanti passi ha fatto. Sono dati pubblici, ma grezzi e sparsi: da soli non rispondono alle domande che un giocatore si fa davvero, tipo "chi c'è nel mio server adesso" o "chi si sta muovendo in modo strano".

Ho costruito quattro strumenti che trasformano quei dati in avvisi. È il progetto a cui ho dedicato più tempo, e quello di cui vado più fiero: quattro strumenti diversi, un livello di API scritto da me e un problema di dati che mi ha tenuto occupato per mesi.

## Il mio ruolo

Progetto personale, interamente mio: il client dell'API, i modelli, i quattro strumenti, gli avvisi su Discord e la configurazione.

Oltre alla programmazione, ho dovuto raccogliere i dati che servivano a tarare gli avvisi: mettermi d'accordo con molti giocatori, farmi mandare le loro misurazioni, confrontarle e decidere quali fossero attendibili. Senza quel lavoro di raccolta e di accordo con le persone, le soglie sarebbero state solo un'intuizione.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/wynnUtilities/master/docs/screenshots/hunted.jpg" alt="Avviso su Discord di un giocatore cacciato trovato" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/wynnUtilities/master/docs/screenshots/sospetti.jpg" alt="Avviso sui possibili lootrunner, con la previsione del lootrun" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Stalker**: segue un elenco di giocatori e manda un avviso su Discord quando uno di loro entra in un server o quando, dai dati, fa qualcosa di sospetto.
- **Checker**: avvisa quando un possibile cacciatore entra nel server in cui stai giocando, così non ti prendi di sorpresa.
- **Locator**: legge la posizione dei giocatori dall'API e la usa per capire dove si trovano.
- **Crafter**: cerca la combinazione di oggetto artigianale che corrisponde alle statistiche che vuoi.
- **Discord RPC**: mostra su Discord cosa sta facendo il programma.

## Perché è interessante

Il problema più duro è nato da un dato che non c'è più. Il gioco esponeva il numero di casse aperte, che era il modo diretto per capire se qualcuno ripeteva le stesse missioni per accumulare ricompense. Quel dato è stato tolto, e l'unica traccia rimasta è un contatore di passi, che è rumoroso: cammina chiunque, e a volte il gioco restituisce milioni di passi senza motivo.

La soluzione è una stima costruita a mano, con misurazioni raccolte da altri giocatori: per ogni classe si definiscono delle soglie, una zona grigia in cui non si sa, e una soglia oltre la quale si è ragionevolmente certi. Non è una verità, è una stima con margini dichiarati, e il programma tratta i dati di conseguenza, scartando i valori impossibili.

È il tipo di problema che mi interessa di più: **dati incompleti, una domanda precisa, e una risposta di cui bisogna decidere quanto fidarsi**.

## Architettura

Un client dell'API scritto a mano (`api/WynnPy.py`) con quattro famiglie di endpoint (pubblico, web, Athena, legacy) e modelli per giocatori, classi, gilde, territori e oggetti. Gli strumenti (`stalker/`, `checker/`, `locator/`, `crafter/`) usano quel client e girano su thread separati, con un `main.py` che fa da menu.

Lo stalker sincronizza le richieste con il minuto dell'API, invece di interrogarla a intervalli casuali, e le distribuisce su più thread per rispettare il limite configurato. Gli avvisi passano da webhook Discord, configurabili separatamente per cacciatori e giocatori sospetti.

## Scelte tecniche

- **Client API scritto a mano invece di una libreria**: le versioni dell'API sono diverse tra loro, e averle in un solo posto con i propri modelli ha reso il resto del codice molto più semplice.
- **Soglie come configurazione**: i limiti per classe stanno nel file JSON, quindi si tarano senza toccare il codice. È la parte che richiede ore di prova, ed è giusto che sia un dato.
- **Tetto ai valori impossibili**: quando l'API restituisce numeri assurdi, il programma li scarta invece di generare un avviso falso.
- **Richieste allineate al minuto**: l'API aggiorna i dati al minuto, quindi interrogarla a caso significa fare richieste inutili.
- **Avvisi su Discord**: il programma gira in background, e un webhook è il modo più semplice per farsi notificare senza tenere una finestra aperta.

## Stato e limiti

Progetto concluso, non più mantenuto: l'API del gioco è cambiata più volte e alcune parti non funzionano più.

I limiti: il riconoscimento dei giocatori sospetti è una stima, quindi sbaglia in entrambe le direzioni, e va tarato sull'account e sulla classe; il programma richiede Python e un po' di configurazione per essere utile; e dipende da un'API pubblica che non garantisce stabilità.
