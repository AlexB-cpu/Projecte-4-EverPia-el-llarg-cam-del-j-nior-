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
  - [1. Conceptes bàsics](#1-conceptes-bàsics)
  - [2. Entorn i discos disponibles](#2-entorn-i-discos-disponibles)
  - [3. Creació del grup d'emmagatzematge](#3-creació-del-grup-demmagatzematge)
  - [4. Espai simple](#4-espai-simple)
  - [5. Espai en mirall doble](#5-espai-en-mirall-doble)
  - [6. Espai amb paritat](#6-espai-amb-paritat)
  - [7. Espai en mirall triple](#7-espai-en-mirall-triple)
  - [8. Alternativa amb PowerShell](#8-alternativa-amb-powershell)
- [Enllaços d'interès](#enllaços-dinterès)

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

Els espais d'emmagatzematge (*Storage Spaces*) existeixen des de Windows 8 i Windows Server 2012. Permeten crear volums virtuals amb redundància i tolerància a fallades, i són més flexibles que un RAID tradicional: es poden afegir discos al grup a mesura que creixen les necessitats.

### 1. Conceptes bàsics

| Concepte | Descripció |
|----------|------------|
| Grup d'emmagatzematge | Conjunt de discos físics que actua com a contenidor de discos. |
| Espai d'emmagatzematge | Volum virtual creat a partir d'un grup. Un grup pot tenir diversos espais i un espai pot ocupar diversos discos. |

| Tipus d'espai | Equivalent RAID | Discos mínims | Fallades tolerades |
|---------------|-----------------|---------------|--------------------|
| Simple | RAID 0 | 1 | 0 – si un disc falla es perd tota la informació |
| Mirall doble | RAID 1 | 2 | 1 |
| Paritat | RAID 5 | 3 | 1 |
| Mirall triple | RAID 1 amb tres còpies | 5 | 2 |

### 2. Entorn i discos disponibles

| Element | Valor |
|---------|-------|
| Sistema operatiu | Windows (màquina virtual a VirtualBox) |
| Discos addicionals | 3 discos de 10 GB cadascun |

Es creen els tres discos a la màquina virtual.

![Creació dels discos a la màquina virtual](img/11.png)

Un cop iniciada la màquina, a l'**Administrador de discos** s'inicialitzen els discos com a **MBR**.

![Inicialització dels discos a l'Administrador de discos](img/12.png)

> 💡 **Alternativa:** els discos virtuals també es poden crear des del mateix Windows amb PowerShell (com a administrador):
>
> ```powershell
> New-VHD -Path "C:\ruta\nom_disc.vhdx" -SizeBytes 10GB -Dynamic
> Mount-VHD -Path "C:\ruta\nom_disc.vhdx"
> $disk = Get-Disk | Where-Object PartitionStyle -eq 'RAW'
> $disk | Initialize-Disk -PartitionStyle MBR
> ```

### 3. Creació del grup d'emmagatzematge

S'accedeix a **Sistema → Almacenamiento → Configuración avanzada de almacenamiento → Espacios de almacenamiento** i es crea un grup nou.

![Espais d'emmagatzematge a Configuració](img/13.png)

![Crear un grup d'emmagatzematge](img/14.png)

Apareixen els discos disponibles. Inicialment se seleccionen **dos dels tres** discos; el tercer es podrà afegir més endavant.

![Selecció dels discos per al grup](img/15.png)

En crear el grup, l'assistent ja ofereix crear un espai a dins (si es cancel·la, es pot crear més tard). Des del menú del grup es poden afegir discos, canviar-ne el nom, crear espais, eliminar el grup i **optimitzar** (repartir les dades entre tots els discos del grup).

![Menú de gestió del grup d'emmagatzematge](img/16.png)

> 💡 **Nota:** aquestes mateixes opcions també són al **Panel de control**, amb l'aspecte clàssic de Windows, però Microsoft les està traslladant progressivament a **Configuració**.

### 4. Espai simple

Es crea un espai de tipus **Simple**, indicant nom, lletra d'unitat i mida. La mida pot ser més gran que la capacitat real del grup (*thin provisioning*), ja que més endavant s'hi poden afegir discos. Després es dona format i el volum apareix a l'Explorador de fitxers.

![Creació de l'espai simple](img/17.png)

![Volum simple a l'Explorador de fitxers](img/18.png)

Per eliminar-lo: **Espacios de almacenamiento → seleccionar l'espai → Eliminar**. Això no elimina ni el grup ni els discos físics.

### 5. Espai en mirall doble

Es crea un espai de tipus **Mirall doble** (nom, lletra d'unitat i mida). Es comporta com un RAID 1: cada dada es guarda en dos discos.

![Creació de l'espai en mirall doble](img/19.png)

**Prova de redundància:**

1. Es copien fitxers al volum i es comprova que s'hi pot accedir.
2. S'apaga la màquina virtual i es desconnecta un dels dos discos del grup.
3. En tornar a arrencar, les dades continuen accessibles i el sistema indica que l'espai està **degradat**.

![Espai en mirall amb un disc amb problemes](img/20.png)

4. S'afegeix el tercer disc al grup i el sistema reconstrueix la còpia que faltava. En acabar, tots els discos apareixen correctes.

Finalment s'elimina l'espai en mirall i es comprova que el volum ja no és accessible.

### 6. Espai amb paritat

Similar a un RAID 5: guarda les dades i la informació de paritat repartides entre els discos, i tolera la fallada d'un d'ells. Necessita **tres discos**, per tant abans cal tornar a connectar el disc que s'havia desconnectat.

Es crea l'espai de tipus **Paritat** indicant nom, lletra d'unitat i mida.

![Creació de l'espai amb paritat](img/21.png)

### 7. Espai en mirall triple

Similar a un RAID 1 però amb **tres còpies** de cada dada, de manera que tolera la fallada de dos discos. A Windows requereix un mínim de **cinc discos** físics al grup.

![Opció de mirall triple](img/22.png)

### 8. Alternativa amb PowerShell

Tot el procés es pot fer també des de PowerShell (com a administrador):

```powershell
# Discos que es poden afegir a un grup
Get-PhysicalDisk -CanPool $true

# Crear el grup amb tots els discos disponibles
New-StoragePool -FriendlyName "Grup1" -StorageSubSystemFriendlyName "Windows Storage*" -PhysicalDisks (Get-PhysicalDisk -CanPool $true)

# Crear un espai en mirall doble de 8 GB, inicialitzar-lo i donar-li format
New-VirtualDisk -StoragePoolFriendlyName "Grup1" -FriendlyName "Mirall" -ResiliencySettingName Mirror -Size 8GB |
  Get-Disk | Initialize-Disk -PassThru |
  New-Partition -AssignDriveLetter -UseMaximumSize |
  Format-Volume -FileSystem NTFS -NewFileSystemLabel "Mirall"

# Estat dels espais i dels discos
Get-VirtualDisk
Get-PhysicalDisk
```

Per a paritat s'utilitza `-ResiliencySettingName Parity`, i per a simple `-ResiliencySettingName Simple`.

---

## Enllaços d'interès

- [Microsoft Learn – Storage Spaces overview](https://learn.microsoft.com/en-us/windows-server/storage/storage-spaces/overview)
- [Xataka Windows – Storage Spaces a Windows 10](https://www.xatakawindows.com/windows/asi-funciona-la-aplicacion-de-uso-de-almacenamiento-de-windows-10)
