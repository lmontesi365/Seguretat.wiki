# Llista de Control d'Accés a Linux (ACL)

## 📌 Instal·lació de paquets

```bash
sudo apt update
sudo apt install acl
```

---

## 📌 Taula de permisos

| Alfabètic | Octal | Binari | Permisos                       |
|-----------|-------|--------|--------------------------------|
| ---       | 0     | 000    | sense permisos                 |
| --x       | 1     | 001    | execució                       |
| -w-       | 2     | 010    | escriptura                     |
| -wx       | 3     | 011    | escriptura, execució           |
| r--       | 4     | 100    | lectura                        |
| r-x       | 5     | 101    | lectura, execució              |
| rw-       | 6     | 110    | lectura, escriptura            |
| rwx       | 7     | 111    | lectura, escriptura, execució  |

---

## 📌 Modificació del propietari i el grup d'un arxiu o carpeta

```bash
sudo chown -R nom_propietari:nom_grup ruta_arxiu_carpeta
```
`-R` (opcional) per aplicar a totes les subcarpetes i arxius (recursivitat).

---

## 📌 Modificació dels permisos d'un arxiu o carpeta

```bash
sudo chmod -R desti+permisos ruta_arxiu_carpeta
```
- `-R` (opcional) per recursivitat.
- `desti`: propietari (`u`), grup (`g`) o altres (`o`).
- `+permisos`: permisos per afegir (rwx, per lectura, escriptura i execució).

**Exemples:**

| Comanda                             | Descripció                                                     |
|-------------------------------------|----------------------------------------------------------------|
| chmod u+rwx ruta_arxiu_carpeta      | Afegir permisos de propietari                                  |
| chmod g+rwx ruta_arxiu_carpeta      | Afegir permisos de grup                                        |
| chmod o+rwx ruta_arxiu_carpeta      | Afegir permisos d'altres usuaris                               |
| chmod ugo+rwx ruta_arxiu_carpeta    | Afegir permisos a tots (propietari, grup, altres)              |

---

## 📌 Eliminació dels permisos d'un arxiu o carpeta

```bash
sudo chmod -R desti-permisos ruta_arxiu_carpeta
```
- `-R` (opcional), `desti` (u/g/o), `-permisos` (rwx).

**Exemples:**

| Comanda                             | Descripció                                                     |
|-------------------------------------|----------------------------------------------------------------|
| chmod u-rwx ruta_arxiu_carpeta      | Eliminar permisos de propietari                                |
| chmod g-rwx ruta_arxiu_carpeta      | Eliminar permisos de grup                                      |
| chmod o-rwx ruta_arxiu_carpeta      | Eliminar permisos d'altres usuaris                             |
| chmod ugo-rwx ruta_arxiu_carpeta    | Eliminar permisos a tots (propietari, grup, altres)            |

---

## 📌 Visualització de les ACLs d'un arxiu o carpeta

| Comanda                    | Descripció                         |
|----------------------------|------------------------------------|
| getfacl ruta_arxiu_carpeta | Mostrar les ACLs d'un arxiu/carpeta|

---

## 📌 Creació de les ACLs d'un arxiu o carpeta

| Comanda                                                          | Descripció                        |
|------------------------------------------------------------------|-----------------------------------|
| setfacl -R -m u:nom_usuari:permisos ruta_arxiu_carpeta           | Crear ACL per usuari              |
| setfacl -R -m g:nom_grup:permisos ruta_arxiu_carpeta             | Crear ACL per grup                |
| setfacl -R -m o:permisos ruta_arxiu_carpeta                      | Crear ACL per altres usuaris      |

- `-R` (opcional), `permisos` (rwx).

---

## 📌 Eliminació de les ACLs d'un arxiu o carpeta

| Comanda                                                          | Descripció                        |
|------------------------------------------------------------------|-----------------------------------|
| setfacl -R -x u:nom_usuari ruta_arxiu_carpeta                    | Eliminar ACL d'un usuari          |
| setfacl -R -x g:nom_grup ruta_arxiu_carpeta                      | Eliminar ACL d'un grup            |
| setfacl -R -b -k ruta_arxiu_carpeta                              | Eliminar totes les ACLs           |

- `-R` (opcional), `-b` (totes les ACLs exteses), `-k` (totes les predeterminades).

---

## 📌 Exportació i importació de les ACLs d'un arxiu o carpeta

| Comanda                                      | Descripció                          |
|----------------------------------------------|-------------------------------------|
| getfacl -p ruta_arxiu_carpeta > nom_export   | Exportar ACLs d'un arxiu/carpeta    |
| setfacl --restore=nom_import                 | Importar ACLs d'un arxiu/carpeta    |

- `-p` no elimina `/` inicial en els noms de les rutes.