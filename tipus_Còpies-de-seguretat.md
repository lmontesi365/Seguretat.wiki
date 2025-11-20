# Estratègia 3-2-1 de còpia de seguretat (bàsica)

Les còpies de seguretat no han d'estar al mateix dispositiu que les dades originals: si el suport falla o hi ha un desastre físic, perdríem tot. L'estratègia 3-2-1 és una regla simple i provada per garantir redundància i recuperabilitat.

![Diagrama 3-2-1 de còpies de seguretat](https://via.placeholder.com/1200x400.png?text=3-2-1+Backup+Strategy)  
*Figura: Diagrama resum (substituïu per una imatge real quan estigui disponible).*


## Principi
Conservar múltiples còpies en mitjans i ubicacions diferents per minimitzar el risc de pèrdua permanent de dades.

## Regla 3-2-1 explicada
- "3" — Tres còpies de les dades en total: l'original més almenys dues còpies de seguretat. Això evita que un únic incident esborri totes les versions.
- "2" — Emmagatzemar les còpies en com a mínim dos tipus de mitjà diferents (per exemple: disc extern USB i NAS). Això redueix riscos relacionats amb fallades específiques d'un tipus de suport.
- "1" — Tenir almenys una còpia fora del lloc (offsite) per protegir davant catàstrofes físiques (robatoris, incendis, inundacions). Pot ser una unitat física en una ubicació separada o una còpia al núvol.

## Exemples pràctics
- Original: servidor de fitxers a l'oficina.
- Còpia 1 (local): NAS de la mateixa xarxa (snapshot diari).
- Còpia 2 (offsite): bucket segur S3 o unitat externa emmagatzemada en un altre edifici.

## Bones pràctiques relacionades
- Xifrat: xifra les còpies en repòs i en trànsit (p. ex. AES-256 i TLS).
- Automatització: programa backups regulars i supervisa els jobs.
- Verificació: comprova checksums i realitza proves de restauració periòdiques.
- Rotació i retenció: defineix polítiques de retenció i rotació de medis (p. ex. diari, setmanal, mensual).
- Control d'accés: limita i audita qui pot crear o restaurar còpies.
- Documentació: mantén un pla de recuperació amb passos clars i contactes.

## Per què funciona
Un incendi o robatori pot destruir l'original i la còpia local; amb una còpia offsite (o al núvol) es disposa d'una versió recent que ha quedat fora de l'abast del desastre.

## Checklist ràpid
- [ ] 3 còpies confirmades (original + 2 backups)
- [ ] 2 tipus de mitjà diferents
- [ ] 1 còpia offsite (nube o ubicació física separada)
- [ ] Còpies xifrades
- [ ] Prova de restauració feta recentment
- [ ] Registre i alertes configurats

## Notes per a la wiki
- Per afegir una imatge real, pengeu-la a `docs/images/` i referencieu-la així:
  `![3-2-1 Backup](./docs/images/3-2-1-diagram.png)`.  
- Podeu adaptar els exemples a la vostra topologia (servidors, cloud provider, polítiques de retenció).
