# Pràctica d'emmagatzematge amb LVM a Zorin OS

## 1. Entorn i discos disponibles
- **Sistema operatiu:** Zorin OS (màquina virtual a VirtualBox)
- **Eines utilitzades:** `lvm2`, `nano`, `git`
- **Discs:** 1 disc principal de 25 GB i 4 discos addicionals de 10 GB cada un.![alt text](img/1.png)![alt text](img/2.png)![alt text](img/3.png)

## 2. Instal·lació de `lvm2` i creació de volums físics (PV)
S'ha instal·lat el paquet `lvm2` i s'han inicialitzat els discos com a volums físics (`pvcreate`).![alt text](img/4.png)![alt text](img/5.png)

## 3. Grup de volums (`vg_dades`) i volum lògic inicial (`lv_inicial`)
- Creació del grup `vg_dades` amb `vgcreate`.
- Creació del volum lògic `lv_inicial` de 5 GB amb `lvcreate`.
- Formatat amb `ext4` (`mkfs.ext4`) i muntatge a `/mnt/dades_inicials`.![alt text](img/6.png)![alt text](img/7.png)

## 4. Muntatge persistent (`/etc/fstab`)
Configuració de l'entrada amb l'UUID del volum a `/etc/fstab` i comprovació amb `sudo mount -a`.![alt text](img/8.png)

## 5. Volum en mirall (`lv_mirall`)
Ampliació del grup de volums (`vgextend`) i creació d'un volum `mirror` de 4 GB (`lv_mirall`) formatat en `ext4` i muntat a `/mnt/dades_mirall`.![alt text](img/9.png)![alt text](img/10.png)

