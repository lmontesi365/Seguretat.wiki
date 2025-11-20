# Tipus de còpies de seguretat

Podem realitzar tres tipus bàsics de còpia de seguretat, segons l'abast de la informació que es copia:
![Diagrama tipus de backup](url)<img width="500" height="300" alt="tipus-backup" src="https://github.com/user-attachments/assets/58236c3a-7aec-4738-9505-bb5dfff09716" />

### Tipus principals

- Còpia completa  
  Inclou tota la informació identificada per a la còpia (per exemple, tots els fitxers d'un directori o una base de dades completa). És la més fàcil de restaurar, però necessita més espai i temps.

- Còpia diferencial  
  És una còpia parcial que només inclou les dades modificades des de l'última còpia completa. Per restaurar cal tenir la última còpia completa i l'última diferència; la restauració sol ser més ràpida que amb incrementals.

- Còpia incremental  
  És una còpia parcial que només inclou les dades modificades des de l'última còpia de qualsevol tipus (pot ser la darrera completa o l'última incremental). Estalvia espai, però la restauració pot requerir aplicar la completa i totes les incrementals posteriors, augmentant la complexitat i el temps de recuperació.

## Bloc de còpia (cada execució crea un bloc nou)
Cada vegada que s'executa una còpia (per exemple, diàriament) es genera un nou bloc de còpia. Aquest bloc pot ser representat per una cinta, un fitxer, un directori amb snapshot o un objecte remots en un bucket.

Exemples d'implementació del bloc:
- Còpies en cintes: s'utilitza una cinta diferent per cada execució programada (p. ex. una cinta per dia).
- Còpies en disk: es crea un fitxer nou per cada execució (p. ex. `backup-YYYY-MM-DD.tar.gz`) o es grava en un disc/USB diferent.
- Còpies en sistemes amb snapshots o hardlinks: cada bloc pot representar una carpeta de snapshot amb enllaços que estalvien espai (p. ex. rsync + --link-dest, borg, restic).

## Rotació i retenció (exemples)
- Rotació bàsica: conserva les últimes N còpies (p. ex. 7 dies).
- Esquema Grandfather-Father-Son (GFS): diari, setmanal i mensual (p. ex. diaris 7 dies, setmanals 4 setmanes, mensuals 6 mesos).
- Conservació per tipus: mantenir la primera còpia completa i després aplicar incrementals/diferencials segons la política.

## Recomanacions pràctiques
- Sempre genera una còpia completa inicial abans d'aplicar incrementals o diferencials.
- Documenta clarament la política de retenció i rotació.
- Prova periòdicament la restauració per assegurar la consistència.
- Xifra les còpies si contenen dades sensibles (xifrat en repòs i en trànsit).
- Controla l'accés i registra les operacions de backup i restauració.
- Automatitza i monitoritza els jobs de còpia amb alertes per fallades.

## Casos d'ús ràpids
- Vols recuperar un fitxer esborrat ahir: si fas còpies diàries completes, recuperes fàcilment; si utilitzes incrementals, busca en l'últim bloc que contingui el fitxer.
- Vols recuperar tota una base de dades a l'estat d'una hora concreta: utilitza backups coherents amb la BD (dump consistent o snapshot d'instància) i considera còpies contínues o replicació per RPO curt.

## Referències i enllaços
- Vegeu també: [Estrategia 3-2-1 de còpia de seguretat](./tipus_Còpies-de-seguretat#regla-3-2-1-explicada)  
- Eines recomanades: rsync, borgbackup, restic, mysqldump/pg_dump, LVM snapshots, Clonezilla.

---

Si vols que:
- Pengeu una imatge real i l'incorpori (indica la ruta o URL), o
- Generi exemples de scripts (rsync/restic/tar+gpg) adaptats al vostre entorn,

ho faig a continuació.




