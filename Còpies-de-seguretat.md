# Còpies de seguretat (backups)

Les còpies de seguretat (backups) són duplicats o rèpliques exactes de la informació amb l'objectiu de poder restaurar l'original després d'una pèrdua de dades. Garantitzen dues propietats fonamentals de la seguretat de la informació: la integritat i la disponibilitat.

![Diagrama resum de còpia de seguretat](https://via.placeholder.com/1200x400.png?text=C%C3%B2pia+de+seguretat+%28placeholder%29)  
*Figura: Diagrama resum (substituïu per una imatge real quan estigui disponible).*

## Per què són útils?
- Restaurar un sistema i tornar-lo operatiu després d'un desastre (còpia de sistema).
- Recuperar directoris o fitxers esborrats o danyats (còpia de dades).
- Complir obligacions legals i normatives (p. ex. LOPD / AEPD).

## Requisits legals (AEPD)
Per a empreses que gestionen dades personals sensibles, l'Agència Espanyola de Protecció de Dades exigeix:
- Realitzar còpies de seguretat de les dades personals tractades.
- Emmagatzemar les còpies xifrades.
- Guardar les còpies en una ubicació diferent a la de les dades originals (offsit).

## Què cal fer còpia?
- Sistema: discs d'arrencada, particions i configuracions (per recuperar el sistema en cas de fallada de maquinari o software).
- Dades: bases de dades, correu, documentació, factures, etc.

## Tipus de còpies de seguretat
- Còpia **completa**: es copia tot l'objecte a protegir. És la més senzilla de restaurar, però ocupa més espai i triga més temps.
- Còpia **incremental**: només copia els canvis des de l'última còpia (p. ex. última incremental o última còpia completa, segons l'estratègia). Estalvia espai però la restauració pot ser més lenta (cal aplicar la completa i successives incrementals).
- Còpia **diferencial**: copia els canvis des de l'última còpia completa. Es restaura la completa i l'última diferencial — restauració més ràpida que amb incrementals, però ocupa més espai que les incrementals.
- Còpia **contínua**: registra i emmagatzema canvis en temps real o quasi real; ideal per dades molt dinàmiques.

Nota: la primera vegada que s'executa una política incremental, diferencial o contínua normalment es crea automàticament una còpia completa inicial.

## Bones pràctiques i política de retenció
- Regla 3-2-1: conserva 3 còpies de les dades, en 2 tipus de mitjà diferents, i almenys 1 còpia offsite.
- Planifica retencions i versions (p. ex. diari 7 dies, setmanal 4 setmanes, mensual 6 mesos).
- Xifra les còpies en repòs i en trànsit (AES-256, TLS).
- Automatitza i programa les còpies (cron, systemd timers, o solucions d'orquestració).
- Verificació: comprova la integritat de les còpies amb checksums i amb proves de restauració periòdiques.
- Control d'accés: limita qui pot accedir i restaurar les còpies.
- Registre i alertes: genera logs i alertes davant errors o fallades de còpia.

## Estratègies i eines recomanades
- Arxius i directoris: rsync (+ hardlinks per snapshots), tar + gpg, borgbackup, restic.
- Bases de dades: dumps coherents (mysqldump / pg_dump) o snapshots consistents amb l'atac de transaccions (p. ex. LVM snapshots).
- Sistemes complets: imatges de disc (Clonezilla, dd + compressió) o solucions de backup d'hipervisor.
- Emmagatzematge offsite: S3/Swift, unitats externes, ubicacions físiques separades.

Exemples senzills:
- Còpia completa amb tar i xifrat:
  ```bash
  tar -czf /backups/backup-$(date +%F).tar.gz /ruta/dades
  gpg --symmetric --cipher-algo AES256 /
