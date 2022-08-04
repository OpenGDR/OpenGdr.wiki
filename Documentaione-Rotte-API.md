Il pacchetto è interamente basato su API per il recupero delle informazioni e dei dati.
Di seguito verranno elencate le rotte e la documentazione delle possibili variabili da passare.

## Struttura base della risposta delle rotte
```
{
   success: true/false,
   message: 'messaggio di risposta',
   data: 'null o oggetto dei dati di ritorno in base alla chiamata effettuata'
}
```
| chiave | type | note |
| ------------- | -------- | -------- |
| success | boolean | sempre presente |
| message | string | sempre presente (o vuoto) |
| data | varius | dipende dalla singola richiesta |

## Lista delle rotte disponibili

### /auth/login
Rotta per l'accesso
#### Campi
| chiave | note |
| ---- | ---- |
| email | obbligatoria |
| password | obbligatoria |
