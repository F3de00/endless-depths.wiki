# Estendibilità e principi SOLID

## Come integrare nuove funzionalità

Le aggiunte più probabili si fanno aggiungendo classi o dati, senza modificare il codice esistente:

| Per aggiungere | Basta |
|---|---|
| un eroe, un nemico o un boss | una nuova `StatisticheBase` nel catalogo: la schermata iniziale e il generatore del dungeon la usano da soli; per mostrarne l'immagine basta aggiungere un PNG con il nome del tipo nella cartella `immagini/` |
| un'azione (per esempio un veleno) | una classe che implementa `Azione`, assegnata ai tipi che devono averla |
| un potenziamento | un nuovo valore dell'enum `Potenziamento` |
| un tipo di persistenza (database, servizio remoto) | una classe che implementa `RepositoryPartite` e una riga in `App` |
| un'interfaccia diversa (web, mobile, console) | nuovi controller e viste: `model` e `servizi` non dipendono da JavaFX, e la nuova interfaccia riceve gli aggiornamenti come `OsservatorePartita` |
| una notifica | un record che implementa `Notifica`: il compilatore segnala gli `switch` da aggiornare |

**Limite noto:** un nuovo tipo di stanza (per esempio un tesoro) richiede anche un nuovo `case` nello `switch` di `Partita.entraNellaProssimaStanza`. Il compilatore lo segnala, perché `EventoStanza` è `sealed`, ma `Partita` va modificata. Un miglioramento possibile è far restituire a ogni evento cosa deve fare la partita, così che `Partita` non debba conoscere i singoli eventi.

## Principi SOLID

| Principio | Come è applicato |
|---|---|
| Singola responsabilità | ogni classe ha un compito solo: `Creatura` lo stato di una creatura, `Combattimento` i turni, `Partita` gli stati della partita, `ServizioPartite` il salvataggio, `RepositoryPartiteJson` i file |
| Aperto/chiuso | nuovi eroi, nemici, azioni, potenziamenti e tipi di persistenza si aggiungono con nuove classi o nuovi dati, senza modificare le classi che li usano; fanno eccezione le nuove stanze (vedi il limite noto) |
| Sostituzione di Liskov | `Combattimento` usa qualunque `Azione` e qualunque `Entita`; `ServizioPartite` funziona con qualunque `RepositoryPartite` |
| Segregazione delle interfacce | interfacce piccole: `OsservatorePartita` e `CatalogoStatistiche` hanno un solo metodo |
| Inversione delle dipendenze | `ServizioPartite` dipende dall'interfaccia `RepositoryPartite`, il generatore da `CatalogoStatistiche`, `Partita` da `OsservatorePartita`; le classi concrete le sceglie solo `App` |
