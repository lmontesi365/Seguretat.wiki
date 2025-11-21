# Exemple de política de backup: 25 cintes

Aquest és un exemple de política de còpia de seguretat per a una empresa que fa còpies en cinta.  
<img width="747" height="598" alt="exemple_cintes" src="https://github.com/user-attachments/assets/94283ffe-b7aa-46e1-bad3-ba7c8bf50f3f" />

## Resum del funcionament
- Jornada laboral: dilluns a divendres (cap de setmana tancat).
- Cicle de còpia: dissabte a divendres.
- Objectiu: combinar còpies completes en dies sense activitat (dissabtes) i còpies parcials en dies laborables per ajustar temps i espai.

## Procediment i rotació de cintes
1. Còpia completa setmanal
   - Es realitza una còpia completa el dissabte (no hi ha activitat i hi ha temps suficient).
   - Per cada dissabte del mes s'utilitzen cintes etiquetades per setmana del mes (S2, S3, S4 i S5 per mesos amb 5 setmanes). Aquestes cintes es reutilitzen cada mes.
2. Còpia parcial laboral
   - De dilluns a divendres es fan còpies parcials (incrementals o diferencials) perquè hi ha poc temps durant la jornada laboral.
   - Es fa servir una cinta diferent cada dia de la setmana, etiquetada amb la inicial del dia: L, M, X, J, V.
   - Aquestes cintes s'utilitzen i es reutilitzen cada setmana.
3. Inici del cicle anual
   - El procés comença amb una còpia completa el primer dissabte de gener (o el primer dia del cicle a l’inici d’any). Aquesta cinta es retira i s'identifica com a còpia anual (etiqueta Any 1).
4. Cintes mensuales i anuals
   - A partir de la segona setmana, la primera còpia de dissabte de cada mes s'identifica com la còpia del mes (FEB, MAR, ABR, ..., DIC).
   - Aquestes cintes mensuals roten any rere any; la cinta de gener s'ha retirat perquè és la còpia anual.
5. Etiquetatge i traçabilitat
   - S’etiqueten sempre les cintes amb data i dia de la setmana per facilitar la restauració i la identificació del contingut.

## Bones pràctiques i recomanacions
- Documentar clarament la rotació (mapa de cintes) per saber quin contingut conté cada cinta.
- Guardar les còpies anuals en ubicacions segures i, preferiblement, fora de la instal·lació principal (off-site).
- Fer proves de restauració periòdiques per validar la integritat de les cintes i el procediment.
- Mantenir un registre de l'estat físic i les lectures de les cintes per detectar problemes anticipadament.
- Revisar la política i la periodicitat de còpies completes si el volum de dades o la finestra de manteniment canvien.

## Notes
- Aquest esquema busca un equilibri entre disponibilitat de punts de restauració, temps d'execució diari i ús d'espai físic en cinta.
- Ajusteu la quantitat de cintes i la freqüència de còpies completes segons les necessitats reals de recuperació (RTO/RPO) i capacitat operativa.

## Font
- https://web.archive.org/web/20221207091151/http://www.expertosensistemas.com/estrategias-de-copias-de-seguridad-iii/