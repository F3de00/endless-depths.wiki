# Funzionalità

## Schermata iniziale

- Mostra l'**ultima partita** giocata e il **record** (la partita con più stanze superate), con il tipo dell'eroe e il numero di stanze.
- Se esiste una partita salvata compare il pulsante **Continua partita**.
- Per iniziare una nuova partita si sceglie uno degli eroi disponibili. Per ogni eroe la scheda mostra vita, mana, attacco, velocità e azioni.

## Eroi e nemici

| Tipo | Categoria | Vita | Mana | Attacco | Velocità | Azioni |
|---|---|---|---|---|---|---|
| Guerriero | giocabile | 120 | 40 | 12 | 6 | Colpo base, Fendente |
| Mago | giocabile | 100 | 60 | 8 | 8 | Colpo base, Palla di fuoco, Cura |
| Goblin | nemico semplice | 30 | 0 | 3 | 7 | Morso |
| Scheletro | nemico semplice | 40 | 0 | 3 | 5 | Colpo osseo |
| Drago | boss | 120 | 40 | 8 | 4 | Morso, Fiammata |

| Azione | Costo in mana | Effetto |
|---|---|---|
| Colpo base | 0 | 5 danni + attacco di chi colpisce |
| Fendente | 5 | 15 danni + attacco |
| Palla di fuoco | 10 | 30 danni + attacco |
| Morso | 0 | 3 danni + attacco |
| Colpo osseo | 0 | 4 danni + attacco |
| Fiammata | 15 | 14 danni + attacco |
| Cura | 8 | recupera 25 vita (su sé stessi) |

## Il dungeon

Il dungeon è infinito ed è fatto di cicli di quattro stanze, generate una alla volta quando il giocatore ci entra:

1. combattimento contro due nemici semplici scelti a caso;
2. combattimento contro due nemici semplici scelti a caso;
3. riposo: l'eroe recupera il 50% della vita e del mana massimi;
4. combattimento contro un boss scelto a caso.

A ogni nuovo ciclo i nemici guadagnano il 20% della vita e dell'attacco base per ogni ciclo già superato (+20% nel secondo ciclo, +40% nel terzo, e così via). Tra una stanza e l'altra la schermata di esplorazione mostra il numero della prossima stanza e lo stato dell'eroe.

## Combattimento

- Il combattimento è a turni. L'ordine è deciso dalla velocità; a parità di velocità agisce prima l'eroe. Le creature sconfitte vengono saltate.
- Nel suo turno il giocatore sceglie il bersaglio con un clic su un nemico (di default il primo nemico vivo) e poi l'azione. Le azioni sono disattivate se non è il turno del giocatore o se manca il mana.
- I nemici agiscono da soli, con una pausa di un secondo tra un turno e l'altro: scelgono l'azione che fa più danno tra quelle che possono pagare.
- Ogni turno viene scritto nel registro del combattimento.
- Il combattimento finisce con la vittoria, quando tutti i nemici sono sconfitti, o con la sconfitta, quando l'eroe muore. Il pulsante Continua porta alla schermata successiva.

## Riposo

La stanza di riposo ha una sua schermata, con il numero della stanza, quanta vita e quanto mana sono stati recuperati e lo stato dell'eroe.

## Potenziamento

Dopo ogni boss il giocatore sceglie un potenziamento:

| Potenziamento | Effetto |
|---|---|
| Vita | +20 vita massima (sale anche la vita attuale) |
| Mana | +10 mana massimo (sale anche il mana attuale) |
| Attacco | +3 attacco |
| Velocità | +1 velocità |

Insieme al potenziamento l'eroe recupera il 50% della vita e del mana massimi.

## Fine della partita

La partita finisce solo con la sconfitta dell'eroe. La schermata finale mostra le stanze superate e il pulsante **Gioca ancora**, che riporta alla schermata iniziale. Il risultato viene registrato in automatico come ultima partita e, se supera il record, come nuovo record.

## Salvataggio

- Nella schermata di esplorazione, cioè prima di entrare in una stanza, il pulsante **Salva ed esci** salva la partita in corso e torna alla schermata iniziale. Anche la partita interrotta viene registrata come ultima partita (e come record, se lo supera).
- **Continua partita** riprende la partita salvata dalla stessa stanza, con la stessa vita, lo stesso mana e gli stessi potenziamenti.
- Esiste una sola partita salvata: un nuovo salvataggio sostituisce il precedente.
- Quando l'eroe viene sconfitto la partita salvata viene cancellata: dalla schermata iniziale si può solo iniziare una nuova partita.
