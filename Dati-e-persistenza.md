# Dati e persistenza

## Organizzazione dei dati

Il gioco salva tre informazioni, ognuna in un file JSON nella cartella `.rpj` della home dell'utente:

| Dato | Contenuto | Quando si salva |
|---|---|---|
| Partita in corso | tipo dell'eroe, vita, mana, bonus dei potenziamenti, stanze completate | Salva ed esci |
| Ultima partita | tipo dell'eroe, stanze superate | Salva ed esci e sconfitta |
| Record | tipo dell'eroe, stanze superate | come l'ultima partita, se ha superato più stanze |

Si salva solo ciò che non si può ricostruire. Le statistiche di partenza dell'eroe si ritrovano dal suo tipo; i nemici non si salvano perché si può salvare solo tra una stanza e l'altra, e le stanze successive si rigenerano dal loro numero.

## Come è garantita la persistenza

```
Controller ──► ServizioPartite ──► RepositoryPartite (interfaccia, nel model)
                                          ▲
                                          │ implementa
                                   RepositoryPartiteJson (file JSON)
```

- `RepositoryPartite` dice cosa si salva e si carica, non come.
- `RepositoryPartiteJson` è l'unica classe che conosce il formato JSON e i file.
- `ServizioPartite` decide quando salvare, quando cancellare la partita salvata (alla sconfitta) e se una partita è un nuovo record.
- Solo `App` sceglie l'implementazione: per salvare in un altro modo (database, servizio remoto) basta una nuova classe che implementa `RepositoryPartite` e una riga in `App`.
