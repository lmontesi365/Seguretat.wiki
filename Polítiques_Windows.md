# Política de contrasenyes a Windows

## 📌 Canvi de contrasenya

Per canviar la contrasenya d’un usuari des del terminal:

```powershell
net user nom_usuari nova_contrasenya
```
Per exemple, per canviar la contrasenya de l’usuari “test” a “NovaPassword1!”:

```powershell
net user test NovaPassword1!
```

## 📌 Complexitat i requisits de contrasenya

La política de contrasenyes pot gestionar-se des de l’Editor de polítiques locals:

1. Obre el menú d’inici, escriu `secpol.msc` i prem Enter.
2. Ves a **Polítiques de compte > Política de contrasenya**.

Podràs configurar:

- **Longitud mínima de la contrasenya**
- **Complexitat de contrasenya** (majúscules, minúscules, dígits, especials)
- **Temps de vida mínim/màxim**
- **Historial de contrasenyes**

Paràmetres típics:

| Paràmetre                         | Recomanat         | Descripció                                      |
|------------------------------------|-------------------|-------------------------------------------------|
| Longitud mínima                    | 8-12 caràcters    | Nombre mínim de caràcters                        |
| Complexitat requerida              | Activada          | Majúscules, minúscules, números i especials      |
| Historial de contrasenyes          | 3-5               | No pot reutilitzar les darreres N contrasenyes   |
| Durada màxima de contrasenya       | 60-90 dies        | Cal canviar-la cada N dies                       |
| Durada mínima de contrasenya       | 1 dia             | Temps mínim abans de poder tornar a canviar      |
| Bloqueig de compte per intents     | 3-5               | Intents erronis abans de bloqueig                |
| Durada de bloqueig                 | 30 minuts         | Temps d’espera després del bloqueig              |

## 📌 Comandes útils per a la gestió de contrasenyes

| Comanda                                              | Descripció                                              |
|------------------------------------------------------|---------------------------------------------------------|
| net user                                            | Llista tots els usuaris                                 |
| net user nom_usuari                                 | Mostra informació d’un usuari                           |
| net user nom_usuari nova_contrasenya                | Canvia la contrasenya d’un usuari                       |
| net accounts                                        | Mostra la política de comptes actual                    |
| net accounts /minpwlen:N                            | Estableix la longitud mínima de contrasenya a N         |
| net accounts /maxpwage:DD                           | Estableix la durada màxima de contrasenya a DD dies     |
| net accounts /uniquepw:N                            | Estableix l’historial de contrasenyes a N               |

**Exemples:**

```powershell
net accounts /minpwlen:10
net accounts /maxpwage:30
net accounts /uniquepw:5
```

## 📌 Bloqueig de comptes

Configurable des de `secpol.msc` a **Política de bloqueig de compte**:

- **Umbral de bloqueig**: nombre d’intents fallits abans del bloqueig.
- **Durada del bloqueig**: minuts que dura el bloqueig.
- **Restabliment del recompte d’intents**: minuts per reiniciar el recompte.

## 📌 Notes addicionals

- Administradors poden forçar el canvi de contrasenya al proper inici de sessió:
  ```powershell
  net user nom_usuari /logonpasswordchg:yes
  ```
- Es pot forçar l’expiració d’una contrasenya:
  ```powershell
  net user nom_usuari /expires:YYYY-MM-DD
  ```