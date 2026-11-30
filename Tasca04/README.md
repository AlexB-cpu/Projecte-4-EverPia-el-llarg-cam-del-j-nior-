# Tasca04 – Emmagatzematge redundant: LVM i espais d'emmagatzematge

**Estat:** 🔄 En curs · **Data de venciment:** 04/12/2026 · **Tipus:** Individual

**Enunciat:** [NF2AA2 – Gestió de discos](https://github.com/SMX-0226SI/NF2AA2-GestioDiscos)

## Índex

- [Part 1: LVM a Zorin OS](#part-1-lvm-a-zorin-os)
  - [1. Entorn i discos disponibles](#1-entorn-i-discos-disponibles)
  - [2. Instal·lació de lvm2 i volums físics](#2-installació-de-lvm2-i-volums-físics-pv)
  - [3. Grup de volums i volum lògic inicial](#3-grup-de-volums-vg_dades-i-volum-lògic-inicial-lv_inicial)
  - [4. Muntatge persistent](#4-muntatge-persistent-etcfstab)
  - [5. Volum en mirall](#5-volum-en-mirall-lv_mirall)
  - [Incidències](#incidències)
- [Part 2: Espais d'emmagatzematge a Windows](#part-2-espais-demmagatzematge-a-windows)

---

## Part 1: LVM a Zorin OS

### 1. Entorn i discos disponibles

| Element | Valor |
|---------|-------|
| Sistema operatiu | Zorin OS 18.1 (màquina virtual a VirtualBox) |
| Eines | `lvm2`, `nano` |
| Disc del sistema | `sda` – 25 GB |
| Discos addicionals | `sdb`, `sdc`, `sdd`, `sde` – 10 GB cadascun |

S'han creat els quatre discos addicionals a VirtualBox i s'han connectat al controlador SATA de la màquina virtual.

![Creació dels discos a VirtualBox](img/1.png)

![Discos connectats al controlador SATA](img/2.png)

Un cop iniciada la màquina, es comprova que el sistema detecta els discos:

```bash
lsblk
```

![Sortida de lsblk amb els quatre discos de 10 GB](img/3.png)

### 2. Instal·lació de `lvm2` i volums físics (PV)

```bash
sudo apt install lvm2
sudo pvcreate /dev/sdb /dev/sdc
```

![Error inicial: pvcreate no trobat](img/4.png)

![Volums físics creats a sdb i sdc](img/5.png)

### 3. Grup de volums (`vg_dades`) i volum lògic inicial (`lv_inicial`)

```bash
sudo vgcreate vg_dades /dev/sdb /dev/sdc
sudo lvcreate -L 5G -n lv_inicial vg_dades
sudo mkfs.ext4 /dev/vg_dades/lv_inicial
sudo mkdir -p /mnt/dades_inicials
sudo mount /dev/vg_dades/lv_inicial /mnt/dades_inicials
```

![Creació del grup de volums vg_dades](img/6.png)

![Creació, format i muntatge de lv_inicial](img/7.png)

### 4. Muntatge persistent (`/etc/fstab`)

S'afegeix al fitxer `/etc/fstab` una entrada amb l'UUID del volum perquè es munti automàticament en arrencar, i es comprova amb:

```bash
sudo nano /etc/fstab
sudo mount -a
```

![Entrada de lv_inicial a /etc/fstab](img/8.png)

### 5. Volum en mirall (`lv_mirall`)

S'amplia el grup de volums amb els discos `sdd` i `sde` i s'hi crea un volum en mirall (RAID 1) de 4 GB:

```bash
sudo pvcreate /dev/sdd /dev/sde
sudo vgextend vg_dades /dev/sdd /dev/sde
sudo lvcreate --type mirror -m 1 -L 4G -n lv_mirall vg_dades /dev/sdd /dev/sde
sudo mkfs.ext4 /dev/vg_dades/lv_mirall
sudo mkdir -p /mnt/dades_mirall
sudo mount /dev/vg_dades/lv_mirall /mnt/dades_mirall
```

![Ampliació del grup de volums amb sdd i sde](img/9.png)

![Creació, format i muntatge de lv_mirall](img/10.png)

### Incidències

| # | Símptoma | Causa | Solució |
|---|----------|-------|---------|
| 1 | `sudo: pvcreate: orden no encontrada` | El paquet `lvm2` no estava instal·lat | Instal·lar-lo amb `sudo apt install lvm2` |
| 2 | Avís de `mount`: *fstab ha sido modificado, pero systemd sigue utilizando la versión antigua* | systemd no havia recarregat el fitxer `/etc/fstab` | Executar `sudo systemctl daemon-reload` |

---

## Part 2: Espais d'emmagatzematge a Windows

_Pendent de documentar._
