# Guia pràctica d'ACLs amb exemples (Català)

Una guia pràctica i compacta sobre què són les ACLs (Llistes de Control d'Accés) amb exemples per a Windows i Linux: comandos, explicacions i bones pràctiques.

---

## Transparència 2: Què són les ACLs?

### Introducció a les Llistes de Control d'Accés (ACL)
Una ACL (Access Control List) és un conjunt de permisos associats a un objecte (per exemple, un fitxer o una carpeta) que especifica quins usuaris o grups hi poden accedir i quines operacions hi poden realitzar.

Pensa en una ACL com la llista de convidats d'una festa privada:
- L'objecte: la casa on es fa la festa.
- L'ACL: la llista a la porta.
- Els usuaris/grups: els noms a la llista.
- Els permisos: el que se'ls permet fer (entrar, anar a la cuina, etc.).

L'objectiu principal de les ACLs és oferir un model de permisos més flexible i granular que el model tradicional propietari/grup/altres.

---

## Transparència 3: ACLs a Windows

### ACLs a Windows: icacls i la Interfície Gràfica
A Windows, les ACLs són el mecanisme de seguretat estàndard per a fitxers i carpetes al sistema de fitxers NTFS. Les entrades es denominen ACEs (Access Control Entries).

### Exemples pràctics — Interfície gràfica (GUI)
Passos bàsics per la GUI:
1. Fes clic dret sobre el fitxer o carpeta → Propietats.
2. Pestanya "Seguretat".
3. "Opcions avançades" per gestionar ACEs, trencar herència, afegir/treure usuaris i denegar permisos.

(Recomanació: per documentació, captura la pestanya "Seguretat" → "Advanced Security Settings" i retalla/difumina dades sensibles abans de publicar.)

### Exemples pràctics — línia d'ordres (icacls)

1) Veure l'ACL d'una carpeta:
```powershell
icacls C:\Dades
```
Sortida típica (exemple):
NT AUTHORITY\SYSTEM:(I)(F)
Aquí (I) indica que és heretat i F = Full control.

2) Donar permisos de modificació a un usuari:
Exemple: donar permisos de Modificació a l'usuari `janna` a `C:\Dades` (incloent herència a fitxers i subcarpetes).
```powershell
icacls "C:\Dades" /grant janna:(OI)(CI)M
```
Explicació dels flags:
- OI = Object Inherit (hereta a fitxers)
- CI = Container Inherit (hereta a subcarpetes)
- M = Modify (modificació)

3) Denegar l'escriptura a un usuari:
Exemple: denegar l'escriptura a l'usuari `pau`.
```powershell
icacls "C:\Dades" /deny pau:(W)
```
Notes:
- `/deny` crea una ACE de denegació explícita que té prioritat sobre concessions.
- Revisa sempre l'ordre i l'efecte amb `icacls "C:\Dades"`.

---

## Transparència 4: ACLs a Linux

### ACLs a Linux: getfacl i setfacl
A Linux, les ACLs amplien el model tradicional ugo (user/group/other). Assegura't que el sistema de fitxers té suport per a ACLs (sovint ja activat).

Eines:
- `getfacl`: mostra les ACLs d'un fitxer o directori.
- `setfacl`: modifica les ACLs.

### Exemple pràctic pas a pas
Suposem la carpeta `/projecte_secret/` amb permisos tradicionals:
```bash
ls -ld /projecte_secret/
# Exemple de sortida:
# drwxr-x---. 2 director gestors 4096 oct 26 11:00 /projecte_secret/
```
Només `director` i el grup `gestors` tenen accés.

1) Veure l'ACL actual:
```bash
getfacl /projecte_secret/
# Sortida exemple:
# file: projecte_secret/
# owner: director
# group: gestors
user::rwx
group::r-x
other::---
```

2) Afegir permisos per a una usuària específica (`laia`) — lectura i execució:
```bash
setfacl -m u:laia:rx /projecte_secret/
```

3) Comprovar els canvis:
```bash
getfacl /projecte_secret/
# Ara apareix:
# user:laia:r-x
# i ls -ld /projecte_secret/ mostrarà un '+' al final dels permisos (drwxr-x---+)
```

4) Donar permisos a un grup:
```bash
setfacl -m g:auditors:rwx /projecte_secret/
```

5) Eliminar un permís d'ACL per a un usuari:
```bash
setfacl -x u:laia /projecte_secret/
```

---

## Transparència 5: Resum i comparativa (Windows vs Linux)

Característica | Windows (NTFS) | Linux (ext3/ext4)
---|---:|---
Integració | Integrat nativament a NTFS | Extensió sobre el model ugo
Eines principals | icacls, GUI (Propietats → Seguretat) | getfacl, setfacl
Herència | Granular i molt configurable | ACLs per defecte (més senzilles)
Denegació | Suporta ACEs de "Deny" explícites | No té un "deny" directe; es controla mitjançant concessions
Complexitat | Pot ser més complex per la granularitat | Més simple i directe com a capa addicional

Exportació a fulls de càlcul:
- Pots exportar sortides de comandes (`icacls`, `getfacl`) a fitxers de text i convertir-los a CSV per a fulls de càlcul si cal.

---

## Transparència 6: Conclusions

- Les ACLs permeten un control d'accés molt més precís que els permisos bàsics.
- A Windows, icacls i la GUI són les eines principals; la gestió d'herència i les ACEs de Deny poden fer el sistema molt potent però també complex.
- A Linux, getfacl/setfacl complementen els permisos ugo i són ideals per afegir excepcions i permisos específics.
- Conèixer ambdós sistemes és fonamental per a administradors que gestionen entorns mixtos.

---

## Bones pràctiques i advertències ràpides
- Documenta qualsevol canvi en ACLs (qui, què, quan) per facilitar audits i reversions.
- Evita abús de regles `/deny` (Windows) perquè poden complicar la resolució de problemes.
- Revisa herència i masks en Linux (la `mask` pot limitar permisos efectius).
- Quan comparteixis captures o logs, difumina noms sensibles (dominis, usuaris reals).

---

## Annex: Comprovacions ràpides

- Windows: revisar ACLs d'una carpeta
```powershell
icacls "C:\ruta\al\recurs"
```

- Linux: revisar ACLs d'una carpeta
```bash
getfacl /ruta/al/recurs
```

- Linux: veure indicació d'ACL amb `ls`
```bash
ls -ld /ruta/al/recurs
# si hi ha ACL apareix un '+' al final dels permisos
```

---

Fi de la guia.