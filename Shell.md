# Shell de Linux

## Índex:
- 📌 [Comandes bàsiques](#comandes-bàsiques)
- 🧑‍💻 [Usuaris i grups](#usuaris-i-grups)

---

# 💻 Shell de Linux

> ⚠️ **MOLT IMPORTANT!!!**
>
> 💡Recorda l'ús de la tecla tabulador per completar les comandes de Linux automàticament.

---

## 📌 Comandes bàsiques

| 💻 **Comanda**                 | 📝 **Descripció**                                                                |
|--------------------------------|----------------------------------------------------------------------------------|
| `ls`                           | 📁 Llistar els arxius i carpetes sense detalls                                   |
| `ls -F`                        | 📁 Llistar els arxius, carpetes i els seus tipus                                 |
| `ls -la`                       | 📁 Llistar tots els arxius, carpetes i els seus detalls (incloent ocults)        |
| `ls *.txt`                     | 🗃️ Llistar els arxius amb extensió .txt                                          |
| `pwd`                          | 📁 Mostrar la carpeta actual                                                     |
| `cd carpeta`                   | 📁 Entrar a una carpeta específica                                               |
| `cd`                           | 📁 Entrar a la carpeta d'inici                                                   |
| `cd ~`                         | 📁 Entrar a la carpeta d'inici                                                   |
| `cd -`                         | 📁 Entrar a la carpeta anterior                                                  |
| `cd ..`                        | 📁 Entrar a la carpeta superior                                                  |
| `touch nom_arxiu`              | 🗃️ Crear un arxiu buit                                                           |
| `touch .nom_arxiu`             | 🗃️ Crear un arxiu buit i ocult                                                   |
| `cat nom_arxiu`                | 🗃️ Mostrar el contingut d'un arxiu                                               |
| `nano nom_arxiu`               | 📝 Editar un arxiu per modificar el seu contingut                                |
| `mkdir nom_carpeta`            | 📁 Crear una carpeta buida                                                       |
| `rmdir nom_carpeta`            | 📁 Eliminar una carpeta buida                                                    |
| `rm nom_arxiu`                 | 🗃️ Eliminar un arxiu                                                            |
| `rm -r nom_carpeta`            | 📁 Eliminar una carpeta no buida (elimina tot el seu contingut recursivament)    |
| `mv ruta_origen ruta_destí`    | ↔️  Moure o renombrar un arxiu o carpeta                                         |
| `cp ruta_origen ruta_destí`    | ⏩ Copiar un arxiu o carpeta                                                     |
| `grep paraula nom_arxiu`       | 🔍 Mostra les línies d'un arxiu on es troba una paraula específica               |
| `grep -n paraula nom_arxiu`    | 🔍 Mostra les línies i els números de línia on es troba una paraula específica   |
| `cat nom_arxiu \| grep expr`   | 🔍 Mostra les línies i els números de línia on es troba una expressió específica |
| `wc -c nom_arxiu`              | #️⃣ Comptar el número de caràcters d'un arxiu                                    |
| `wc -w nom_arxiu`              | #️⃣ Comptar el número de paraules d'un arxiu                                     |
| `wc -l nom_arxiu`              | #️⃣ Comptar el número de línies d'un arxiu                                       |
| `echo 'missatge'`              | 💬 Mostrar per pantalla un missatge entre cometes simples                        |
| `wget enllaç_web`              | ⬇️ Descarregar un arxiu d'Internet                                              |
| `curl enllaç_web`              | ⬇️ Descarregar un arxiu d'Internet (té més opcions)                             |
| `comanda_linux > nom_arxiu`    | 🗃️ Emmagatzemar el resultat d'una comanda a un arxiu (sí sobreescriu l'arxiu)    |
| `comanda_linux >> nom_arxiu`   | 🗃️ Emmagatzemar el resultat d'una comanda al final d'un arxiu (no sobreescriu)   |
| `comanda_linux -h`             | 💡 Mostrar els paràmetres d'ajuda d'una comanda de Linux                         |
| `man comanda_linux`            | 💡 Mostrar l'ajuda d'una comanda de Linux                                        |

---

## 🧑‍💻 Usuaris i grups

| 🧑‍💻 **Comanda**                         | 📝 **Descripció**                                                     |
|------------------------------------------|----------------------------------------------------------------------|
| `adduser nom_usuari`                     | 🧑‍💻 Crear un usuari humà                                              |
| `useradd -rs /bin/false nom_usuari`      | 🧑‍💻 Crear un usuari de sistema, sense carpeta d'inici ni accés shell  |
| `useldel nom_usuari`                     | 🧑‍💻 Eliminar un usuari                                                |
| `groupadd nom_grup`                      | 🧑‍💻 Crear un grup                                                     |
| `groupdel nom_grup`                      | 🧑‍💻 Eliminar un grup                                                  |
| `usermod -d nom_carpeta nom_usuari`      | 🧑‍💻 Modificar la carpeta d'inici d'un usuari                          |
| `usermod -aG nom_grup nom_usuari`        | 🧑‍💻 Afegir un usuari a un grup                                        |
| `usermod nom_usuari -G nom_grup`         | 🧑‍💻 Modificar el grup d'un usuari                                     |
| `usermod -aG sudo nom_usuari`            | 🛡️  Afegir un usuari al grup sudo (permisos d'administració)           |
| `gpasswd -d nom_usuari sudo`             | 🛡️  Eliminar un usuari del grup sudo                                   |
| `passwd nom_usuari`                      | 🔑 Modificar la contrasenya d'un usuari                                |
| `sudo su`                                | 🛡️  Canviar a l'usuari root (permisos d'administració)                 |
| `su nom_usuari`                          | 🧑‍💻 Canviar a un usuari específic                                     |