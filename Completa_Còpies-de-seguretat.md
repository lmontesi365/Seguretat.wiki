# 1. Còpia de seguretat completa

Què passa quan es fa la còpia i es restaura?

## Procés de còpia
- Velocitat: baixa — és la més lenta perquè s'emmagatzema tota la informació.
- Abast: sempre es copia tot el conjunt de dades seleccionat (p. ex. tots els fitxers d'un directori o una base de dades completa).
- Consistència: per garantir coherència pot ser necessari aturar serveis o utilitzar snapshots/locks; sense això la còpia podria no ser consistent per aplicacions actives.
- Estat dels fitxers: la còpia reflecteix l'estat de les dades en el moment d'execució; els fitxers esborrats abans d'aquell moment no s'inclouen.
- Nombre de blocs / cintes: un únic bloc per execució (una cinta, un fitxer de backup, una imatge de disc, etc.).

## Procés de restauració
- Velocitat: ràpida — la més àgil, perquè només cal restaurar un únic bloc (la còpia completa).
- Requisits: només es necessita la còpia completa corresponent (no cal aplicar incrementals o diferencials).
- Nombre de blocs / cintes: només un.

<img width="1159" height="805" alt="Completa" src="https://github.com/user-attachments/assets/0df82d64-8e83-4f14-b064-676e53095aa5" />

## Exemple bàsic (Linux)
- Crear una còpia completa amb tar i xifrat:
  ```bash
  tar -czf /backups/full-$(date +%F).tar.gz /var/www /etc


  gpg --symmetric --cipher-algo AES256 /backups/full-$(date +%F).tar.gz
  ```
- Restaurar la còpia:
  ```bash
  gpg --decrypt /backups/full-2025-11-20.tar.gz.gpg > /backups/full-2025-11-20.tar.gz
  tar -xzf /backups/full-2025-11-20.tar.gz -C /
  ```

## Bones pràctiques
- Programar còpies completes periòdicament (p. ex. setmanalment o mensualment) segons la capacitat d'emmagatzematge i el RTO/RPO desitjats.
- Complementar amb còpies incrementals o diferencials entre còpies completes per reduir espai i temps.
- Verificar la integritat dels fitxers (checksums) i fer proves de restauració periòdiques.
- Xifrar les còpies si contenen dades sensibles i assegurar un emmagatzematge offsite per a recuperació davant desastres.
