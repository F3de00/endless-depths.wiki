# Architettura e responsabilità

## Package

Tutte le classi stanno nel package `it.unicam.cs.mpgc.rpg127378`.

| Package | Responsabilità | Dipende da |
|---|---|---|
| `model` | regole e stato del gioco: partita, creature, azioni, combattimento, dungeon, notifiche, dati da salvare | nessun altro package del progetto, né JavaFX né librerie esterne |
| `servizi` | nuova partita, ripresa, salvataggio, registrazione dei risultati | `model` |
| `persistenza` | salvataggio su file JSON | `model` |
| `controller` | controller delle schermate e navigazione tra le schermate | `model`, `servizi`, JavaFX |
| `view` (risorse) | schermate FXML e foglio di stile CSS | nessuno |
| `App` | punto di avvio: crea gli oggetti e li collega tra loro | tutti |

Il `model` non conosce né l'interfaccia grafica né il modo in cui vengono salvati i dati: la grafica riceve gli aggiornamenti dal model tramite notifiche (pattern Observer) e la persistenza è nascosta dietro un'interfaccia. Per questo la stessa logica di gioco può essere usata da un'altra interfaccia (web, mobile, console) o con un altro tipo di persistenza, senza modificarla.

## Responsabilità principali

| Responsabilità | Chi se ne occupa |
|---|---|
| Stato della partita (esplorazione, combattimento, potenziamento, fine) e passaggi tra gli stati | `Partita` |
| Generazione delle stanze e rafforzamento dei nemici | `GeneratoreDungeon` |
| Ordine dei turni, scelta delle azioni dei nemici, esito del combattimento | `Combattimento` |
| Vita, mana, bonus di una creatura | `Creatura` |
| Effetto di un'azione | le implementazioni di `Azione` (`Attacco`, `Cura`) |
| Dati fissi di ogni tipo di creatura | `CatalogoStatistiche` / `CatalogoPredefinito` |
| Effetto delle stanze | `EventoCombattimento`, `EventoRiposo` |
| Creazione delle partite | `FabbricaPartita` |
| Salvataggio, ripresa, ultima partita e record | `ServizioPartite` |
| Lettura e scrittura dei file | `RepositoryPartiteJson` |
| Cambio di schermata | `Navigatore` |
| Mostrare una schermata e reagire ai clic | i controller (`ControllerCombattimento`, ...) |

## Pattern e scelte principali

- **MVC**: le schermate sono file FXML, i controller ricevono i clic e chiamano il model, il model contiene le regole del gioco.
- **Observer**: `Partita` avvisa con una `Notifica` gli `OsservatorePartita` iscritti (il controller della schermata visibile), così il model non dipende dalla grafica.
- **Service e Repository**: i controller salvano e caricano tramite `ServizioPartite`, che usa l'interfaccia `RepositoryPartite`; l'implementazione JSON si sceglie solo in `App`.
- **Factory**: `FabbricaPartita` crea una partita nuova o la ricostruisce da un salvataggio.
- **Un'unica classe per eroi e nemici**: `Creatura`; le differenze tra i tipi sono solo dati (`StatisticheBase`), quindi un nuovo tipo non richiede una nuova classe.
- **Bonus immutabile**: `Bonus` è un record e ogni potenziamento crea un nuovo oggetto, così il bonus vuoto condiviso da tutte le creature non può essere modificato per errore.
