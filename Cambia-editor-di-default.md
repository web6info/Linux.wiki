L'editor di default in linux è vi. In questa sezione spiego come cambiare l'editor di default e nello specifico imposterò l'editor nano come editor di default:
```
$ whereis nano
```
Questo comando restituisce una riga simile a questa:
```
nano: /bin/nano /usr/bin/nano /usr/share/nano ...
```
Una volta individuato il nostro editor preferito, inseriamo la seguente riga alla fine del file `~/.bash_profile` oppure `~/.bashrc`:
```
export EDITOR=/bin/nano
```
Per rendere attiva la modifica lanciamo il seguente comando:
```
$ . ~/.bash_profile
```
oppure
```
$ source ~/.bash_profile
```