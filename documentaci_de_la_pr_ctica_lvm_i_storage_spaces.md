# Pràctica: Gestió d'Emmagatzematge Avançada (LVM i Storage Spaces)

**Autor:** Alex  
**Mòdul / Assignatura:** Sistemes Operatius  

---

## 1. LVM (Logical Volume Manager) amb Zorin OS

En aquesta primera part de la pràctica implementarem un sistema de gestió de volums lògics a Linux (Zorin OS), configurant alta disponibilitat, instantànies (*snapshots*) i ampliació en calent.

### 1.1. Preparació de l'entorn a VirtualBox
Abans d'iniciar la màquina virtual de Zorin OS, s'han creat i connectat **4 discos durs virtuals addicionals de 10 GB** cadascun al controlador SATA, a més del disc principal de 25 GB del sistema operatiu.

> 📸 **Captura 1:** VirtualBox - Configuració d'Emmagatzematge amb el disc principal i els 4 discos addicionals de 10 GB connectats al controlador SATA.  
> ![Configuració de discos a VirtualBox](imatges/captura_01_discos_virtuals.png)

Un cop iniciat el sistema operatiu Zorin OS, obrim el terminal i verifiquem que el nucli reconeix tots els nous dispositius de blocs mitjançant la comanda `lsblk`.

```bash
lsblk
```

> 📸 **Captura 2:** Terminal de Zorin OS - Sortida de la comanda `lsblk` mostrant els discos `sdb`, `sdc`, `sdd` i `sde` de 10 GB cadascun.  
> ![Detecció de discos amb lsblk](imatges/captura_02_lsblk_discos.png)

---

### 1.2. Configuració Inicial (PV, VG, LV i muntatge a `/etc/fstab`)
Utilitzem els dos primers discos addicionals (`/dev/sdb` i `/dev/sdc`) per inicialitzar-los com a volums físics (*Physical Volumes*) i agrupar-los dins d'un mateix grup de volums (*Volume Group*) anomenat `vg_dades`.

```bash
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate vg_dades /dev/sdb /dev/sdc
sudo vgdisplay
```

> 📸 **Captura 3:** Terminal de Zorin OS - Creació dels volums físics i del grup de volums `vg_dades` verificat amb `vgdisplay`.  
> ![Creació del Grup de Volums](imatges/captura_03_vg_creat.png)

A continuació, creem un volum lògic inicial (`lv_inicial`) de 5 GB, li donem format amb el sistema de fitxers `ext4` i el muntem al directori `/mnt/dades_inicials`. Per fer que el muntatge sigui permanent en reiniciar el sistema, obtenim el seu `UUID` amb `blkid` i l'afegim a l'arxiu `/etc/fstab`.

```bash
sudo lvcreate -L 5G -n lv_inicial vg_dades
sudo mkfs.ext4 /dev/vg_dades/lv_inicial
sudo mkdir -p /mnt/dades_inicials
sudo mount /dev/vg_dades/lv_inicial /mnt/dades_inicials
sudo blkid /dev/vg_dades/lv_inicial
sudo nano /etc/fstab
```

> 📸 **Captura 4:** Editor `nano` mostrant l'arxiu `/etc/fstab` amb la línia del `UUID` configurada per al muntatge automàtic a `/mnt/dades_inicials`.  
> ![Configuració de /etc/fstab](imatges/captura_04_fstab_muntatge.png)

---

### 1.3. Alta Disponibilitat (Mirall / Mirroring)
Per protegir les dades davant d'una possible fallada física d'un dels discos, convertim el volum lògic en un mirall (`-m 1`), replicant la informació entre els discos del grup.

```bash
sudo lvconvert -m 1 /dev/vg_dades/lv_inicial /dev/sdc
sudo lvs -a -o +devices
```

> 📸 **Captura 5:** Terminal de Zorin OS - Resultat de la conversió a mirall i verificació dels dispositius replicats amb `lvs`.  
> ![Configuració de mirall LVM](imatges/captura_05_lvm_mirall.png)

---

### 1.4. Instantànies (Snapshots) i Recuperació
Incorporem els altres dos discos nous de 10 GB (`/dev/sdd` i `/dev/sde`) al grup de volums `vg_dades`. Amb el primer (`/dev/sdd`) creem un nou volum anomenat `lvm_dades`, el formatem, el muntem a `/mnt/lvm_dades` i hi desem arxius de prova (imatges). Amb l'espai del segon disc (`/dev/sde`), creem una instantània (`lv_snapshot`).

```bash
sudo pvcreate /dev/sdd /dev/sde
sudo vgextend vg_dades /dev/sdd /dev/sde
sudo lvcreate -L 5G -n lvm_dades vg_dades
sudo mkfs.ext4 /dev/vg_dades/lvm_dades
sudo mkdir -p /mnt/lvm_dades
sudo mount /dev/vg_dades/lvm_dades /mnt/lvm_dades

# Després de copiar arxius a /mnt/lvm_dades, creem el snapshot:
sudo lvcreate -L 2G -s -n lv_snapshot /dev/vg_dades/lvm_dades
sudo lvs
```

> 📸 **Captura 6:** Terminal de Zorin OS - Creació del volum `lvm_dades`, còpia dels arxius i creació de la instantània `lv_snapshot` visible amb `lvs`.  
> ![Creació de Snapshot LVM](imatges/captura_06_snapshot_creat.png)

**Procediment de restauració:** En cas que els arxius del volum original `lvm_dades` es danyin o s'esborrin accidentalment, desmuntem el volum i fusionem la instantània per recuperar l'estat original:

```bash
sudo umount /mnt/lvm_dades
sudo lvconvert --merge /dev/vg_dades/lv_snapshot
sudo mount /dev/vg_dades/lvm_dades /mnt/lvm_dades
```

> 📸 **Captura 7:** Terminal de Zorin OS - Procés de restauració mitjançant `lvconvert --merge` i comprovació que els fitxers originals s'han recuperat.  
> ![Restauració del Snapshot](imatges/captura_07_snapshot_restaurat.png)

---

### 1.5. Escalabilitat (Ampliació del volum)
Finalment, aprofitem l'espai lliure restant dins del grup de volums `vg_dades` per ampliar la capacitat de `lvm_dades` en calent i redimensionar el sistema de fitxers sense perdre dades.

```bash
sudo lvextend -l +100%FREE /dev/vg_dades/lvm_dades
sudo resize2fs /dev/vg_dades/lvm_dades
df -h /mnt/lvm_dades
```

> 📸 **Captura 8:** Terminal de Zorin OS - Comprovació amb `df -h` on s'observa l'augment de capacitat total del volum muntat a `/mnt/lvm_dades`.  
> ![Ampliació del volum lògic](imatges/captura_08_escalabilitat.png)

---

## 2. Espais d'Emmagatzematge (Storage Spaces) a Windows 11

En aquesta segona part utilitzem les eines natives de Windows 11 per crear grups d'emmagatzematge i avaluar diferents nivells de resiliència.

### 2.1. Preparació dels discos i creació del Storage Pool
S'han preparat **3 discos addicionals de 10 GB** (mitjançant discos virtuals VHD o discos afegits a la màquina virtual) i s'han inicialitzat des de l'Administrador de Discos de Windows.

> 📸 **Captura 9:** Administrador de Discos de Windows 11 - Visualització dels 3 discos de 10 GB preparats i sense assignar.  
> ![Discos preparats a Windows 11](imatges/captura_09_windows_discos.png)

A continuació, accedim a **Espais d'emmagatzematge** (*Storage Spaces*), seleccionem els 3 discos de 10 GB i creem un nou grup d'emmagatzematge (*Storage Pool*).

> 📸 **Captura 10:** Finestra d'Espais d'Emmagatzematge de Windows 11 - Creació del *Storage Pool* agrupant els tres discos de 10 GB.  
> ![Creació del Storage Pool](imatges/captura_10_storage_pool.png)

---

### 2.2. Estudi de Configuracions de Resiliència

1. **Resiliència de Mirall (Two-way mirror):**  
   Utilitzant dos dels discos del pool, les dades s'escriuen per duplicat. Això garanteix alta disponibilitat: si un dels discos deixa de funcionar, el sistema continua operant sense pèrdua d'informació, tot i que la capacitat útil es redueix al 50%.

2. **Resiliència de Paritat (Parity):**  
   Utilitzant els tres discos del pool, Windows distribueix les dades juntament amb informació de paritat (similar a RAID 5). Ofereix una eficiència d'espai molt superior al mirall (aprofita aproximadament dos terços de la capacitat total en lloc de la meitat), suportant la fallada d'un disc.

3. **Resiliència de Mirall Triple (Three-way mirror):**  
   Afegint més discos de 10 GB al pool (mínim 5 discos físics en Windows Storage Spaces), el sistema guarda tres còpies simultànies de cada dada. Això permet tolerar la fallada simultània de fins a **dos discos** alhora sense pèrdua de dades.

> 📸 **Captura 11:** Configuració de l'espai d'emmagatzematge - Selecció del tipus de resiliència (Mirall / Paritat / Mirall triple) i mida de la unitat.  
> ![Configuració de resiliència](imatges/captura_11_resiliencia.png)

---

### 2.3. Demostració de la Gestió i Estat del Pool
Des de la consola d'Espais d'Emmagatzematge i l'Administrador de Discos podem supervisar en temps real l'estat de salut de cada disc físic i de l'espai virtual creat, facilitant tasques de manteniment com la substitució o addició de nous discos en calent.

> 📸 **Captura 12:** Panell de gestió d'Espais d'Emmagatzematge - Estat correcte (*Healthy*) del pool, ús de capacitat i estat dels discos físics membres.  
> ![Gestió i estat del Storage Pool](imatges/captura_12_gestio_pool.png)