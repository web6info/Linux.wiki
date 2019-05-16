### 1. RECUPERO DEL CODICE UNICODE
Per conoscere il codice di un carattere, in Linux Debian possiamo consultare la Tabella caratteri lanciando il comando `gucharmap`.

```
$ sudo apt-get install gucharmap
$ gucharmap
```
Se vogliamo scrivere il carattere `ä` il codice è `U+00e4`.

### 2. SCRITTURA DEL CARATTERE
Premere in sequenza i seguenti tasti:

```
Ctrl + Maiusc + u
```

Rilasciando i tasti compare la u sottolineata. Continuiamo a scrivere il codice 00e4 e sullo schermo vedremo la sequenza di caratteri sottolineati:

```
u00e4
```

Per ottenere il carattere è sufficiente premere il tasto SPAZIO o INVIO.