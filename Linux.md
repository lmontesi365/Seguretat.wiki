# Política de contrasenyes a Linux

## 📌Arxius de sistema

| Arxiu         | Descripció                                |
|---------------|-------------------------------------------|
| /etc/passwd   | Arxiu amb els usuaris                     |
| /etc/shadow   | Arxiu amb les contrasenyes encriptades    |
| /etc/group    | Arxiu amb els grups                       |

Les contrasenyes dels usuaris s'emmagatzemen a l'arxiu `/etc/passwd` amb el format següent:

```bash
cat /etc/passwd  
test:x:1001:1001:test,,,:/home/test:/bin/bash
```
Cada línia conté diferents parts separades per `:`  
La segona part `x` indica que la contrasenya està a l'arxiu `/etc/shadow`

```bash
sudo cat /etc/shadow
test:$6$hJEeOMmR$Me7dw.6F1IAjZ41GkLgKi4LjekilcY3oJ5KmnP83JHJSvMvzXWN.eiXYPyKtOV/JLVDoHVd.f0Ml4DA4/Q6Pq/:18562:0:99999:7:::
```
Cada línia conté diferents parts separades per `:`  
La segona part conté 3 parts diferents separades per `$`:
- **Primera part:** Method és el mètode utilitzat per encriptar.
  - 1 > MD5
  - 2/2a > Blowfish
  - 3 > NT Hash
  - 5 > SHA-256
  - 6 > SHA-512
- **Segona part:** Salt és un codi aleatori utilitzat per enfortir l'encriptació.
- **Tercera part:** Hash és la contrasenya encriptada amb el mètode i salt anteriors.

## 📌Hashing de contrasenyes

Instal·lar els paquets:

```bash
sudo apt update
sudo apt install -y whois
```

| Comanda                    | Descripció                                               |
|----------------------------|----------------------------------------------------------|
| mkpasswd -h                | Mostrar l'ajuda                                          |
| mkpasswd -m help           | Mostrar els mètodes disponibles per encriptar            |
| mkpasswd -m metode contrasenya | Encriptar una contrasenya amb un mètode específic    |

Per exemple, encriptar "test" amb SHA-512 i salt "hJEeOMmR":

```bash
sudo mkpasswd -m sha-512 -S hJEeOMmR test
$6$hJEeOMmR$Me7dw.6F1IAjZ41GkLgKi4LjekilcY3oJ5KmnP83JHJSvMvzXWN.eiXYPyKtOV/JLVDoHVd.f0Ml4DA4/Q6Pq/
```

## 📌 Requisits de contrasenyes per defecte

Instal·lar els paquets:

```bash
sudo apt update
sudo apt install -y libpam-pwquality libpwquality-tools
```

### 📍Complexitat de contrasenyes

Editar `/etc/security/pwquality.conf`:

```bash
sudo nano /etc/security/pwquality.conf
```

Configurar les següents línies:

```
difok = 1
minlen = 8
dcredit = -2
ucredit = -1
lcredit = 0
ocredit = -1
enforcing = 1
retry = 2
```

| Configuració   | Descripció |
|----------------|------------|
| difok = N      | Nº mínim de caràcters diferents a l'anterior contrasenya |
| minlen = N     | Longitud mínima (mai inferior a 6 per seguretat)         |
| dcredit = -N   | Nº mínim de dígits                                       |
| ucredit = -N   | Nº mínim de lletres majúscules                           |
| lcredit = -N   | Nº mínim de lletres minúscules                           |
| ocredit = -N   | Nº mínim de caràcters especials                          |
| enforcing = 1  | Atura la creació de la contrasenya si no compleix        |
| retry = N      | Nº intents abans de mostrar error                        |

**Crèdit positiu:**

| Crèdit        | Descripció                                      |
|---------------|-------------------------------------------------|
| dcredit = +N  | Suma 1 punt per cada dígit fins el màxim +N     |
| ucredit = +N  | Suma 1 punt per cada lletra majúscula fins +N   |
| lcredit = +N  | Suma 1 punt per cada lletra minúscula fins +N   |
| ocredit = +N  | Suma 1 punt per cada caràcter especial fins +N  |

Exemple:  
Amb `minlen=9` i `dcredit=3`, una contrasenya com "aeiou12" (7 lletres + 2 números = 9) podria ser vàlida.

**Exemple de missatge d'error**

- ⚠️ La contraseña es demasiado parecida a la anterior
- ⚠️ La contraseña tiene menos de N caracteres
- ⚠️ La contraseña contiene menos de N dígitos
- ⚠️ La contraseña contiene menos de N letras en mayúscula
- ⚠️ La contraseña contiene menos de N letras en minúscula
- ⚠️ La contraseña contiene menos de N caracteres alfanuméricos
- ⚠️ Se ha agotado el número máximo de reintentos para el servicio

### 📍Historial de contrasenyes

Editar `/etc/pam.d/common-password`:

```bash
sudo nano /etc/pam.d/common-password
```

Configurar:

```
# Modificar
password [success=1 default=ignore] pam_unix.so obscure use_authtok try_first_pass yescrypt remember=2
```

| Configuració   | Descripció                                   |
|----------------|----------------------------------------------|
| remember = N   | Nº de contrasenyes anteriors emmagatzemades  |

### 📍Bloqueig de comptes d'usuari

Editar `/etc/security/faillock.conf`:

```bash
sudo nano /etc/security/faillock.conf
```

Configurar:

```
deny = 2
unlock_time = 60
```

Editar `/etc/pam.d/common-auth`:

```bash
sudo nano /etc/pam.d/common-auth
```

Configurar:

```
# Afegir
auth required pam_faillock.so preauth

# No modificar
auth [success=1 default=ignore] pam_unix.so nullok

# Afegir
auth [default=die] pam_faillock.so authfail
auth sufficient pam_faillock.so authsucc
```

| Configuració   | Descripció                                                    |
|----------------|---------------------------------------------------------------|
| deny = N       | Nº intents erronis permesos abans de bloquejar l'usuari        |
| unlock_time = N| Segons per desbloquejar automàticament l'usuari (per defecte 600) |

| Comanda                                      | Descripció                                 |
|-----------------------------------------------|--------------------------------------------|
| faillock --user nom_usuari                    | Mostrar intents erronis d'un usuari        |
| faillock --user nom_usuari --reset            | Reiniciar intents erronis d'un usuari      |

## 📌Administració de contrasenyes per defecte

Editar `/etc/login.defs`:

```bash
sudo nano /etc/login.defs
```

Configurar:

```
PASS_MAX_DAYS 7
PASS_MIN_DAYS 0
PASS_WARN_AGE 1 
```

| Configuració      | Descripció                                                      |
|-------------------|-----------------------------------------------------------------|
| PASS_MIN_DAYS     | Dies mínims entre canvi de contrasenyes                         |
| PASS_MAX_DAYS     | Dies màxims entre canvi de contrasenyes                         |
| PASS_WARN_AGE     | Dies d'avís abans que expiri la contrasenya                     |

## 📌Administració d'una contrasenya

| Comanda                               | Descripció                                      |
|----------------------------------------|-------------------------------------------------|
| chage -l nom_usuari                    | Mostra la informació de la contrasenya          |
| chage -m numero_dies nom_usuari        | Modifica els dies mínims entre canvi            |
| chage -M numero_dies nom_usuari        | Modifica els dies màxims entre canvi            |
| chage -W numero_dies nom_usuari        | Modifica dies d'avís abans que expiri           |