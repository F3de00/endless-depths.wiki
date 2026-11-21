# Classi e interfacce

Tutti i package sono sotto `it.unicam.cs.mpgc.rpg127378`.

## `model`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Partita` | classe | Tiene l'eroe, il generatore del dungeon, il numero di stanze completate, lo stato della partita, il combattimento corrente e gli osservatori. Fa entrare nella stanza successiva, esegue i turni del giocatore e dei nemici, applica il potenziamento scelto, crea il salvataggio. Notifica gli osservatori dopo aver aggiornato il proprio stato. Ogni operazione controlla di essere nello stato giusto e altrimenti lancia un'eccezione. |
| `StatoPartita` | enum | `ESPLORAZIONE`, `IN_COMBATTIMENTO`, `POTENZIAMENTO`, `GAME_OVER`. |
| `FabbricaPartita` | classe | Crea una partita nuova dal tipo di eroe scelto (solo tipi giocabili) o ricostruisce una partita da un `PartitaSalvata`. Fornisce l'elenco degli eroi disponibili. |
| `Potenziamento` | enum | I potenziamenti scelti dopo il boss (`VITA`, `MANA`, `ATTACCO`, `VELOCITA`), ognuno con la sua descrizione e il suo `Bonus`. |

## `model.creature`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Entita` | interfaccia | Ciò che serve sapere di un partecipante al combattimento: nome, tipo, vita, mana, statistiche, azioni, compiere un'azione, subire danni, recuperare vita e mana, ricevere un bonus. |
| `Creatura` | classe | Unica implementazione di `Entita`, per l'eroe e per i nemici. Tiene vita e mana attuali e il bonus accumulato; le statistiche restituite sono quelle base più il bonus. `subisceDanno`, `recuperaVita` e `recuperaMana` restituiscono la quantità effettivamente cambiata. Ha un secondo costruttore per ricreare l'eroe da un salvataggio, che controlla che vita e mana siano validi. |
| `StatisticheBase` | record | I valori fissi di un tipo di creatura: vita e mana massimi, attacco, velocità, azioni, categoria. |
| `Bonus` | record | Bonus immutabile a vita, mana, attacco e velocità. `NESSUNO` è il bonus vuoto; `aggiungi` restituisce un nuovo `Bonus` somma dei due. |
| `Categoria` | enum | `GIOCABILE`, `NEMICO_SEMPLICE`, `BOSS`: decide dove compare un tipo di creatura. |
| `CatalogoStatistiche` | interfaccia | Fornisce i tipi di creatura di una categoria. |
| `CatalogoPredefinito` | classe | Implementazione con i tipi del gioco (Guerriero, Mago, Goblin, Scheletro, Drago) e le loro azioni. |

## `model.azioni`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Azione` | interfaccia | Nome, costo in mana, tipo di bersaglio, esecuzione e danno previsto (0 di default), usato dai nemici per scegliere. |
| `Attacco` | classe | Infligge al bersaglio il danno base dell'attacco più l'attacco di chi colpisce. |
| `Cura` | classe | Fa recuperare vita a chi la usa. |
| `TipoBersaglio` | enum | `AVVERSARIO` o `SE_STESSO`. |
| `Risultato` | record | Esito di un'azione e valore (danno subito o vita recuperata). |
| `EsitoAzione` | enum | `COLPITO`, `BERSAGLIO_SCONFITTO`, `CURATO`, `MANA_INSUFFICIENTE`. |

## `model.combattimento`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Combattimento` | classe | Combattimento a passi tra l'eroe e i nemici di una stanza: calcola l'ordine per velocità (a parità prima l'eroe), salta le creature sconfitte, esegue il turno del giocatore controllando che il bersaglio sia valido, sceglie ed esegue l'azione dei nemici (quella con il danno previsto più alto tra quelle pagabili), stabilisce vittoria o sconfitta. |
| `Turno` | record | Resoconto di un turno per la GUI: chi ha agito, con quale azione, su chi e con quale risultato. |
| `StatoCombattimento` | enum | `IN_CORSO`, `VITTORIA`, `SCONFITTA`. |

## `model.dungeon`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `GeneratoreDungeon` | classe | Genera la stanza con un certo numero: cicli di quattro stanze (due combattimenti con due nemici semplici casuali, riposo, boss casuale); a ogni ciclo i nemici ricevono un bonus del 20% di vita e attacco base per ciclo. Sa se una stanza è l'ultima del ciclo. Riceve il generatore di numeri casuali dall'esterno. |
| `Stanza` | classe | Una stanza del dungeon, con il suo evento. |
| `EventoStanza` | interfaccia `sealed` | Ciò che succede in una stanza; ammette solo i due eventi esistenti. |
| `EventoCombattimento` | classe | I nemici della stanza; crea il `Combattimento` con l'eroe. |
| `EventoRiposo` | classe | Fa recuperare all'eroe una percentuale di vita e mana massimi e restituisce quanto è stato recuperato. |
| `Recupero` | record | Vita e mana recuperati con un riposo. |

## `model.notifiche`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `OsservatorePartita` | interfaccia | Chi vuole essere avvisato di ciò che succede nella partita (metodo `riceviNotifica`). |
| `Notifica` | interfaccia `sealed` | Tipo comune di tutte le notifiche; elenca quelle permesse, così il compilatore controlla che chi le gestisce con uno `switch` le consideri tutte. |
| `CombattimentoIniziato` | record | È iniziato un combattimento (contiene il combattimento). |
| `TurnoEseguito` | record | È stato eseguito un turno (contiene il `Turno`). |
| `RiposoEffettuato` | record | L'eroe si è riposato: numero della stanza, vita e mana recuperati. |
| `StanzaCompletata` | record | Una stanza è stata completata (numero della stanza). |
| `PartitaPersa` | record | L'eroe è stato sconfitto. |

## `model.salvataggi`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `RepositoryPartite` | interfaccia | Salva, carica e cancella la partita in corso; salva e carica l'ultima partita e la migliore. Non sa come vengono memorizzati i dati. |
| `PartitaSalvata` | record | I dati necessari per riprendere una partita: tipo dell'eroe, vita, mana, bonus totale, stanze completate. |
| `RisultatoPartita` | record | Una partita conclusa o interrotta: tipo dell'eroe e stanze superate. |

## `servizi`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `ServizioPartite` | classe | Punto di accesso dei controller per tutto ciò che riguarda le partite e il loro salvataggio: eroi disponibili, nuova partita, ripresa della partita salvata, salvataggio, ultima partita e record. A ogni partita creata o ripresa iscrive un osservatore che, alla sconfitta, cancella la partita salvata e registra il risultato; lo registra anche quando la partita viene salvata. Decide se un risultato è un nuovo record. |

## `persistenza`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `RepositoryPartiteJson` | classe | Implementa `RepositoryPartite` con la libreria Gson: un file JSON per la partita in corso, uno per l'ultima partita e uno per il record, in una cartella ricevuta nel costruttore (che crea se non esiste). |

## `controller`

| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Navigatore` | classe | Tiene la scena, il servizio e la partita corrente; carica la schermata richiesta, crea il suo controller, iscrive come osservatore solo il controller della schermata visibile. Inizia, riprende e salva le partite chiedendo a `ServizioPartite`. |
| `ControllerSceltaEroe` | classe | Schermata iniziale: ultima partita, record, Continua partita (solo se c'è un salvataggio) e una scheda per ogni eroe. |
| `ControllerEsplorazione` | classe | Osservatore. Mostra la prossima stanza e lo stato dell'eroe; Entra nella stanza e Salva ed esci; apre la schermata del combattimento o del riposo in base alla notifica ricevuta. |
| `ControllerCombattimento` | classe | Osservatore. Mostra nemici, eroe, azioni e registro; gestisce la scelta del bersaglio e dell'azione; fa agire i nemici con una pausa tra un turno e l'altro (dopo che il controller è stato iscritto, con `inizia`); a fine combattimento porta alla schermata giusta in base allo stato della partita. |
| `ControllerRiposo` | classe | Mostra cosa ha recuperato l'eroe nella stanza di riposo. |
| `ControllerPotenziamento` | classe | Mostra lo stato dell'eroe e un pulsante per ogni `Potenziamento`. |
| `ControllerFine` | classe | Mostra le stanze superate e il pulsante Gioca ancora. |
| `PannelloCreatura` | classe | Crea il riquadro di una creatura usato da più schermate: immagine, nome, barra della vita e, se la creatura ha mana, barra del mana, ognuna con il valore attuale e quello massimo. |
| `ImmagineCreatura` | classe | Carica l'immagine di un tipo di creatura dal file `immagini/<tipo>.png`. Se il file non esiste restituisce un `Optional` vuoto e la creatura viene mostrata senza immagine. |

## `App`

| Classe | Responsabilità |
|---|---|
| `App` | Avvia JavaFX, crea catalogo, generatore, fabbrica, repository JSON e servizio, crea la finestra (1200x800 o il 90% dello schermo se più piccolo, non ridimensionabile) e mostra la schermata iniziale. È l'unico punto in cui si scelgono le implementazioni concrete. |

## Risorse (`view`)

`SceltaEroe.fxml`, `Esplorazione.fxml`, `Combattimento.fxml`, `Riposo.fxml`, `Potenziamento.fxml`, `Fine.fxml` e `stile.css`. Le schermate usano contenitori standard (`VBox`, `HBox`) e non indicano il controller: lo collega `Navigatore`. I colori sono definiti una sola volta nel foglio di stile e usati per nome.

Le immagini di eroi, nemici e fuoco sono nella cartella `immagini/`: sprite in pixel art di 16×16 pixel, ingranditi senza sfumature. Il font Jersey 15 è nella cartella `font/` insieme alla sua licenza. Le fonti sono indicate nel README.
