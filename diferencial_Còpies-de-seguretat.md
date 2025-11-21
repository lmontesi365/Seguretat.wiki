# 2. Còpia de seguretat diferencial

## Què passa quan es fa la còpia i quan es restaura?

### Procés de còpia
- Velocitat: mitjana.
- Què copia: només les dades modificades des de l'última còpia completa (s'utilitza el bit de backup).
- Evolució: la durada i la mida de la còpia poden augmentar amb el temps a mesura que s'acumulen més canvis.
- Nombre de blocs/cintes: un per còpia (un fitxer o un suport per cada còpia diferencial).
- Bit de backup: no s'esborra.

### Procés de restauració
- Velocitat: mitjana (pot variar segons la mida de la diferencial).
- Requisits per restaurar: la darrera còpia completa i l'última còpia diferencial.

![copy_inc](https://github.com/user-attachments/assets/e9d6d9b5-b76e-4861-9900-42d3804f5df8)


## Avantatges
- Restauració més ràpida que amb la política incremental (només cal la darrera completa + l'última diferencial).
- Còpia més ràpida que una còpia completa.
- Requereix menys espai que fer còpies completes freqüents.

## Inconvenients
- Restauració més lenta que una còpia completa (cal combinar la completa i la diferencial).
- Còpia més lenta que la incremental (la diferencial tendeix a créixer amb el temps).
- Requereix més espai que la política incremental.

## Recomanacions d'ús
- Indicada quan es busca un equilibri entre temps de còpia i temps de restauració i s'accepta que les diferencials augmentin progressivament.
- Fer una còpia completa periòdica per limitar la mida de les diferencials i reduir el temps de restauració.

## Font
- https://web.archive.org/web/20221207091151/http://www.expertosensistemas.com/estrategias-de-copias-de-seguridad-iii/