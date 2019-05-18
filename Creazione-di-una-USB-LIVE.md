Per ottenere la lista dei dispositivi presenti nel pc, digitare nel terminale il comando:
```
# lsblk -o NAME,FSTYPE,RM,RO,SIZE,TYPE,UUID,MOUNTPOINT
```
Collegare il supporto USB al computer. La chiavetta verrà montata automaticamente.
Ripetere il comando per identificare il dispositivo precedentemente assente nella lista. Il nome del dispositivo sarà identificabile dalla dicitura disk in corrispondenza della colonna TYPE.

Scrivere l'immagine `.iso` nel dispositivo con il comando seguente:
```
# dd if=cartella/file.iso of=/dev/sdX bs=4M && sync
```
sostituendo `cartella/file.iso` con il nome del file `.iso` (ad esempio `/home/mario/Scaricati/ubuntu-16.04.2-desktop-amd64.iso`) e `/dev/sdX` con il nome del dispositivo precedentemente identificato (ad esempio `/dev/sdb`).
Il parametro `bs=4M && sync` risulta utile per ottimizzare il processo di scrittura. 

Prestare molta attenzione nell'indicare il dispositivo corretto. Ad esempio, nei casi più comuni, indicare /dev/sda nel comando precedente comporta la perdita e la distruzione del proprio sistema e di eventuali file personali.

Il comando potrebbe restituire un errore qualora il file `.iso` sia salvato in una cartella il cui nome contenga spazi (ad esempio `/home/mario/Documenti di Mario`). In tal caso sarà sufficiente: o spostare il file in un'altra directory avente un nome senza spazi, o rinominare la cartella stessa con un altro nome senza spazi, oppure anteporre il carattere «\» allo spazio (ad esempio `/home/mario/Documenti\ di\ Mario`). 