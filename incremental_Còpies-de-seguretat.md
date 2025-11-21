# 3. Còpia de seguretat incremental

## Què passa quan es fa la còpia i quan es restaura?

### Procés de còpia
- Velocitat: molt alta.
- Què copia: només les dades modificades des de l'última còpia (pot ser la darrera còpia completa o la darrera incremental). S'utilitza el bit de backup.
- Bit de backup: sí, s'esborra (marca les dades com a copiate).
- Nombre de blocs/cintes: un per còpia (un fitxer o un suport per cada incremental).
- Observació: les còpies incrementals són petites i ràpides perquè només registren els canvis més recents.

### Procés de restauració
- Velocitat: la més baixa de totes les estratègies (pot ser molt lent).
- Requisits per restaurar: cal la darrera còpia completa i totes les còpies incrementals des de la completa fins al punt desitjat.
- Nombre de blocs/cintes: múltiples — la completa + totes les incrementals successives.
- Observació: si falta alguna incremental la cadena queda incompleta i la restauració pot fallar o quedar incompleta.

![copy_inc](https://github.com/user-attachments/assets/ca636ef6-2132-47bd-a5f7-f1d4ceafa652)

## Avantatges
- Procés de backup més ràpid de tots.
- Ocupa menys espai global que les còpies completes o diferencials.
- Cada incremental pot contenir versions diferents de fitxers, facilitant la disponibilitat de punts temporals més freqüents.

## Inconvenients
- Restauració més lenta i complexa (cal aplicar la completa i totes les incrementals en ordre).
- Requereix conservar totes les còpies de la cadena (si es perd una, es pot perdre la capacitat de restaurar fins aquell punt).
- Per restaurar una versió concreta d’un fitxer cal localitzar l’increment on es troba.

## Recomanacions d'ús
- Indicada quan es prioritza la velocitat i l'estalvi d'espai durant la còpia.
- Fer còpies completes periòdiques per truncar la cadena d'incrementals i reduir el temps de restauració.
- Mantenir una política clara de retenció i verificació de la integritat de les còpies per evitar pèrdues de cadena.

## Font
- https://web.archive.org/web/20221207091151/http://www.expertosensistemas.com/estrategias-de-copias-de-seguridad-iii/