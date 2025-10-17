# Descriptors de seguretat

## 1. Descriptors de seguretat
A Windows, cada recurs "protegible" (un fitxer, una carpeta, una clau del registre, etc.) té un descriptor de seguretat. Aquest és un bloc d'informació que emmagatzema les dades de seguretat de l'objecte. El descriptor conté dos tipus principals de llistes de control d'accés:

- DACL (Llista de Control d'Accés Discrecional): Conté entrades que permeten o neguen l'accés a usuaris i grups. Es diu "discrecional" perquè és el propietari de l'objecte qui té la potestat de decidir sobre aquests permisos.
- SACL (Llista de Control d'Accés del Sistema): No s'ocupa de concedir o denegar permisos, sinó de l'auditoria. Registra quins intents d'accés a un objecte han de ser anotats al visualitzador d'esdeveniments del sistema per a finalitats de seguiment.

## 2. Entrades de Control d'Accés (ACE)
Una ACL està formada per una sèrie d'ACE (Entrades de Control d'Accés). Cada ACE és una regla que especifica:
- Identificador de seguretat (SID): L'usuari, grup o altre objecte al qual s'aplica la regla.
- Tipus d'ACE: Pot ser de permissió (Allow) o de negació (Deny).
- Drets d'accés: El conjunt de permisos (llegir, escriure, executar, etc.) que s'apliquen.

## 3. Herència de permisos
A Windows, els permisos s'hereten per defecte, cosa que simplifica l'administració.
- Un nou fitxer o carpeta dins d'una altra hereta automàticament els permisos de l'element pare.
- Aquesta herència es pot trencar o modificar de manera granular si cal, permetent una configuració més específica per a un objecte en particular.

## Tipus de permisos
Hi ha dos tipus principals de permisos a Windows:
- Permisos NTFS: S'apliquen a fitxers i carpetes en particions formatades amb el sistema de fitxers NTFS. Són molt grans i permeten un control detallat de l'accés.
- Permisos de compartició (Share): S'apliquen a carpetes compartides a la xarxa. Controlen l'accés dels usuaris a través de la xarxa, mentre que els permisos NTFS controlen l'accés tant local com per xarxa.

Regla dels permisos: Quan un usuari intenta accedir a un recurs per xarxa, el sistema aplica la intersecció d'ambdós permisos. És a dir, preval el permís més restrictiu.

## Funcionament i avaluació de les ACL
Quan un usuari intenta accedir a un recurs, Windows avalua la DACL de l'objecte per determinar si té els permisos necessaris:
1. El sistema recorre les ACE en un ordre específic, buscant una regla que s'apliqui a l'usuari o a algun dels grups als quals pertany.
2. Les ACE de negació (Deny) es processen primer, de manera que una negació explícita sempre té prioritat sobre una concessió.
3. Si es troba una ACE de negació que coincideix, l'accés es bloqueja i el procés d'avaluació s'atura.
4. Si no hi ha cap ACE de negació que s'apliqui, el sistema busca ACE de concessió (Allow). Si en troba una que atorga els permisos sol·licitats, s'atorga l'accés.
5. Si cap ACE coincideix amb l'intent d'accés, l'accés es denega per defecte.

## Administració a Windows
Per administrar les ACL, s'utilitzen les següents eines:
- Explorador de fitxers: Mitjançant les propietats d'un fitxer o carpeta (pestanya "Seguretat") es poden veure i modificar els permisos de forma gràfica.
- Línia d'ordres: Eines com `icacls` permeten administrar permisos de manera avançada i automatitzada.
- Directiva de grup (GPO): En entorns de domini, un administrador pot configurar polítiques per aplicar permisos de manera massiva a carpetes i fitxers a tota la xarxa.