# Gestió de Permisos amb ACLs: Windows i Linux

Les **Llistes de Control d'Accés** (ACL, de l'anglès *Access Control List*) són un mecanisme de seguretat que permet definir permisos d'accés a fitxers i directoris de manera molt més granular i específica que els sistemes de permisos tradicionals. Aquesta guia explora com funcionen i com es gestionen a Windows i Linux.

---

## Què és una ACL? 🤔

Una ACL és una llista de permisos adjunta a un objecte (com un fitxer). Cada entrada d'aquesta llista, anomenada **ACE** (*Access Control Entry*), especifica un usuari o grup concret i els permisos que té sobre aquest objecte (per exemple, llegir, escriure, executar).

L'avantatge principal de les ACLs és la seva **flexibilitat**. Mentre que el model de permisos clàssic de Linux es limita a un propietari, un grup i "la resta del món" (`ugo`), les ACLs permeten donar permisos a múltiples usuaris i grups diferents sobre el mateix fitxer, sense necessitat de crear grups addicionals.

---

## ACLs a Windows (NTFS) 💻

A Windows, les ACLs són una part fonamental del sistema de fitxers **NTFS**. La gestió es pot fer tant a través d'una interfície gràfica com per línia de comandes.

### Gestió amb la Interfície Gràfica (GUI)

La forma més visual de gestionar-les és:
1.  Fes clic dret sobre el fitxer o carpeta ➡️ **Propietats**.
2.  Ves a la pestanya **Seguretat**.
3.  Per a un control detallat, fes clic a **Opcions avançades**.

Des d'aquí pots afegir usuaris o grups, assignar permisos específics (com Lectura, Escriptura, Control total) i, molt important, configurar la **denegació explícita** d'un permís, que sempre té prioritat sobre els permisos de concessió.



### Gestió amb la Línia de Comandes (`icacls`)

L'eina `icacls` és la utilitat de consola per gestionar ACLs.

**1. Veure l'ACL d'un directori:**
Mostra qui té accés al directori `C:\Projectes` i quins són els seus permisos.
```powershell
icacls C:\Projectes
