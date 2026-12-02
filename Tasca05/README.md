# 💾 Tasca 05 · Disaster Recovery Plan: pla de còpies

> **Mòdul:** NF2 – Gestió de dispositius d'emmagatzematge · **Durada:** 3 hores · **Lliurament:** carpeta `Tasca05` del repositori

**Estat:** ✅ Lliurada · **Data de venciment:** 04/12/2026 · **Tipus:** Individual

**Enunciat original:** [Disaster Recovery Plan: pla de còpies](https://github.com/SMX-0226SI/NF2AA2-PlaCopies/)

---

## 📋 Índex

1. [Presentació del cas](#-presentació-del-cas)
2. [Competències i criteris d'avaluació](#-competències-i-criteris-davaluació)
3. [Fase 1 — Respostes individuals](#-fase-1--respostes-individuals)
4. [Fase 2 — Proposta unificada](#-fase-2--proposta-unificada)
5. [Proposta final](#-proposta-final)
6. [Estratègia de recuperació](#-estratègia-de-recuperació)
7. [Què cal lliurar](#-què-cal-lliurar)

---

## 🏢 Presentació del cas

**Muntatges i Serveis Tècnics SL** és una petita empresa d'instal·lació i manteniment d'equips industrials. Té un servidor de fitxers **Ubuntu Server** amb ~420 GB de dades, **10 equips Windows 11** i fibra òptica de **600 Mbps simètrica**.

| Dades | Ubicació | Volum | Canvi | RPO |
| --- | --- | ---: | --- | --- |
| BD de Comptabilitat i Clients | Servidor | 20 GB | Constant | **4 h** (RTO < 4 h) |
| Documents de Projectes (plànols, especificacions) | Servidor | 300 GB | Creixement moderat | 24 h |
| Carpetes personals dels usuaris | Servidor | 100 GB | Diari | 24 h |
| Carpeta Documents d'alguns tècnics (informes) | Equips Windows 11 | Petit (supòsit: < 5 GB/equip) | Temporal | 24 h |

**Requisits:**

- ⏱️ **RTO:** les dades de Comptabilitat/Clients han d'estar disponibles en **menys de 4 hores**.
- 📉 **RPO:** **24 h** per a la majoria de dades, però **4 h** per a Comptabilitat/Clients.
- 🗂️ **Retenció:** historial d'**almenys un mes**.

> ℹ️ **Supòsit:** l'enunciat no indica l'horari de l'empresa; es considera **de dilluns a divendres, de 8:00 a 20:00**.

---

## 🧭 Competències i criteris d'avaluació

| Codi | Competència |
| :---: | --- |
| **a** | Determinar la logística associada a les operacions d'instal·lació, configuració i manteniment de sistemes microinformàtics. |
| **j** | Elaborar documentació tècnica i administrativa del sistema, complint les normes i reglamentació del sector. |

**RA2.** Gestiona dispositius d'emmagatzematge descrivint els procediments efectuats i aplicant tècniques per assegurar la integritat de la informació.

- **2.5** Selecciona estratègies per a la realització de còpies de seguretat.
- **2.6** Té en compte la freqüència i l'esquema de rotació.
- **2.7** Realitza còpies de seguretat amb diferents estratègies.

---

## 👤 Fase 1 — Respostes individuals

### 1. Què copiar? (Priorització)

Les dades més crítiques són les **bases de dades de Comptabilitat i Clients** (20 GB): canvien constantment, s'usen cada dia, tenen obligacions legals (llibres comptables, RGPD) i són les úniques amb RPO de 4 h i RTO < 4 h.

| Prioritat | Dades | Motiu |
| --- | --- | --- |
| 🔴 1 — Crítica | BD de Comptabilitat i Clients (20 GB) | RPO 4 h / RTO < 4 h; dades legals i personals |
| 🟠 2 — Important | Documents de Projectes (300 GB) | Plànols i especificacions difícils de refer; RPO 24 h |
| 🟠 2 — Important | Carpetes personals (100 GB) | Feina diària dels usuaris; RPO 24 h |
| 🟠 2 — Important | Carpeta Documents dels tècnics (Windows 11) | Hi ha informes que no són al servidor; RPO 24 h |
| 🟡 3 — Recuperable | Configuració del servidor Ubuntu (`/etc`, scripts, llista de paquets) | Pesa poc i accelera la reinstal·lació |
| ⚪ No es copia | Windows 11 i programes dels clients, temporals, memòria cau | Es reinstal·len; no contenen dades úniques |

**Cal fer còpia dels 10 equips clients?** No cal fer-ne una còpia completa (imatge), perquè la majoria de dades són al servidor i el sistema es pot reinstal·lar. **Sí** cal copiar la **carpeta Documents dels tècnics**, perquè hi guarden informes importants que no existeixen enlloc més: si el disc falla, es perden. La còpia es fa amb **Veeam Agent for Windows (Free)**, només d'aquesta carpeta, cap a una carpeta del NAS. A més, es guarda una **imatge mestra** de Windows 11 (Clonezilla) per reinstal·lar un equip ràpidament.

### 2. Periodicitat i tipus de còpia

Les BD es copien cada 3 h en horari laboral per complir l'RPO de 4 h; per a la resta de dades n'hi ha prou amb una còpia diària (RPO 24 h).

| Dades | Diari | Setmanal | Mensual |
| --- | --- | --- | --- |
| BD Comptabilitat i Clients | Incremental cada 3 h (11:00, 14:00, 17:00, 20:00) + diferencial a les 22:00 | Completa (diumenge) | Completa arxivada |
| Documents de Projectes | Incremental a les 22:30 | Completa (diumenge) | Completa arxivada |
| Carpetes personals | Incremental a les 22:30 | Completa (diumenge) | Completa arxivada |
| Documents dels tècnics | Incremental a les 13:30 (equips encesos) | Completa (divendres) | — |

- **BD → diferencial a la nit:** en restaurar només cal la completa + l'última diferencial + les incrementals del dia, i això redueix el temps (RTO).
- **Projectes i personals → incremental:** són 400 GB que canvien poc cada dia; la incremental només copia el que ha canviat i és la que ocupa menys.
- **Retenció:** es guarden **5 setmanes** de còpies (més d'un mes, com demana el cas) i les completes mensuals durant 12 mesos.

### 3. Mitjans i ubicació

Utilitzaria un **NAS** com a mitjà local i el **núvol (Cloud)** com a mitjà extern. Descarto les cintes LTO: per a ~420 GB i 10 usuaris són cares i lentes de restaurar. Un **disc dur USB** mensual serviria com a còpia extra desconnectada contra el ransomware.

Segons la regla 3-2-1, la **còpia més recent** ha d'estar al **NAS local**, en una sala diferent de la del servidor, perquè és la que es restaura més ràpid (LAN). Cada còpia es replica al núvol en acabar: amb la fibra de 600 Mbps (~75 MB/s), pujar una completa de 420 GB triga ~1,6 h i una incremental de les BD, pocs minuts. Així sempre hi ha una còpia actualitzada **fora de l'oficina**.

---

## 👥 Fase 2 — Proposta unificada

> ℹ️ La tasca s'ha fet de forma **individual** (sense company/a de grup). Aquesta fase recull la proposta consensuada a partir de comparar les alternatives de la Fase 1.

L'esquema acordat és un **3-2-1 amb NAS local + núvol**: les BD es copien cada 3 h (RPO 4 h) i la resta cada nit (RPO 24 h), amb 5 setmanes de retenció.

**Punts debatuts i decisió presa:**

- **Copiar els 10 equips clients?** No en imatge completa; només la carpeta Documents dels tècnics, que és l'única amb dades que no són al servidor.
- **Diferencial o incremental a la nit?** Diferencial per a les BD (restauració més ràpida, RTO); incremental per a Projectes i carpetes personals (400 GB que canvien poc).
- **USB o núvol per a la còpia externa?** Núvol com a còpia fora de lloc principal (automàtica, i la fibra de 600 Mbps ho permet); disc USB només com a còpia mensual desconnectada.

| Element | Proposta unificada | Justificació |
| --- | --- | --- |
| **Dades crítiques** | BD de Comptabilitat i Clients (20 GB) | Úniques amb RPO 4 h i RTO < 4 h; obligacions legals (comptabilitat, RGPD) |
| **Periodicitat** | BD: cada 3 h en horari laboral + cada nit. Resta: cada nit. Completa setmanal i mensual | 3 h < 4 h deixa marge per repetir una còpia fallida; 24 h compleix l'RPO de la resta |
| **Tipus de còpia** | Completa (diumenge) + diferencial (BD, nit) + incremental (BD de dia, Projectes i personals de nit) | Equilibri entre espai, temps de còpia i velocitat de restauració |
| **Mitjà 1 (local)** | NAS de 2 discos (2 × 8 TB) en RAID 1, en una sala diferent de la del servidor | ~420 GB × 5 setmanes + incrementals ≈ 3 TB; restauració ràpida per LAN |
| **Mitjà 2 (extern)** | Emmagatzematge al núvol xifrat (Azure Blob Storage, regió UE) | Protegeix contra incendi, robatori o ransomware; dades dins la UE (RGPD) |

**Esquema 3-2-1 resultant:**

```text
 ┌────────────────────┐      LAN 1 Gbps      ┌────────────────────┐   Fibra 600 Mbps   ┌──────────────────────┐
 │ CÒPIA 1 (original) │ ───────────────────► │ CÒPIA 2 · Mitjà 1  │ ─────────────────► │ CÒPIA 3 · Mitjà 2    │
 │ Servidor Ubuntu +  │   Bareos / Veeam     │ NAS RAID 1 (local) │   Hyper Backup     │ Azure Blob (UE)      │
 │ Documents tècnics  │                      │ sala diferent      │   xifrat AES-256   │ FORA DE LLOC         │
 └────────────────────┘                      └────────────────────┘                    └──────────────────────┘
```

1. **3 còpies:** dades originals (servidor i equips) + còpia al NAS + còpia al núvol.
2. **2 mitjans:** discos del NAS i emmagatzematge d'objectes al núvol.
3. **1 fora de lloc:** la còpia del núvol, en un centre de dades de la UE.

---

## 📑 Proposta final

Les BD de Comptabilitat i Clients es copien cada 3 h al NAS i es repliquen al núvol, de manera que mai es perden més de 3 h de feina (RPO 4 h) i es poden restaurar en menys d'una hora (RTO < 4 h). La resta de dades es copia cada nit (RPO 24 h) i es guarden 5 setmanes d'historial.

### Dades objecte de la còpia de seguretat

| Dades | Classificació | Freqüència | Retenció |
| --- | --- | --- | --- |
| BD de Comptabilitat i Clients (20 GB) | 🔴 **Crítica** | Cada 3 h (dl–dv) + cada nit + completa setmanal | 5 setmanes; mensuals 12 mesos |
| Documents de Projectes (300 GB) | No crítica (important) | Cada nit + completa setmanal | 5 setmanes; mensuals 12 mesos |
| Carpetes personals (100 GB) | No crítica (important) | Cada nit + completa setmanal | 5 setmanes |
| Carpeta Documents dels tècnics (Windows 11) | No crítica (important) | Cada dia (13:30) + completa setmanal | 5 setmanes |
| Configuració del servidor Ubuntu (`/etc`, scripts, paquets) | No crítica | Cada nit | 5 setmanes |
| Imatge mestra de Windows 11 | No crítica | Després de cada canvi de programari | Última + anterior |
| Windows i programes dels clients, temporals, memòria cau | ⚪ No es copien | — | — |

### Cronograma setmanal

| Dia | Dades | Tipus de còpia | Mitjà |
| --- | --- | --- | --- |
| **Dilluns** | BD Comptabilitat i Clients (11:00, 14:00, 17:00, 20:00) | Incremental | NAS → núvol |
| | Documents dels tècnics (13:30) | Incremental | NAS → núvol |
| | BD (22:00) | Diferencial | NAS → núvol |
| | Projectes + carpetes personals + configuració (22:30) | Incremental | NAS → núvol |
| **Dimarts** | Igual que dilluns | Incremental (dia) + diferencial BD i incremental resta (nit) | NAS → núvol |
| **Dimecres** | Igual que dilluns | Incremental (dia) + diferencial BD i incremental resta (nit) | NAS → núvol |
| **Dijous** | Igual que dilluns | Incremental (dia) + diferencial BD i incremental resta (nit) | NAS → núvol |
| **Divendres** | Igual que dilluns, però Documents dels tècnics en completa (13:30) | Incremental (dia) + diferencial BD i incremental resta (nit) | NAS → núvol |
| **Dissabte** | Sense còpia nova; verificació automàtica de les còpies de la setmana | Verificació | NAS i núvol |
| **Diumenge** | Tot el servidor (~420 GB) a les 22:00 | Completa | NAS → núvol (~1,6 h de pujada) |
| **1r diumenge de mes** | Tot el servidor | Completa mensual (arxiu) | NAS + núvol (capa d'arxiu) + disc USB desconnectat |

### Elecció dels mitjans i ubicació (regla 3-2-1)

- **Programari:** al servidor Ubuntu, **Bareos** (o Bacula) programa les còpies completes, diferencials i incrementals i aplica la retenció de 5 setmanes. Abans de cada còpia de les BD, un script de `cron` fa un bolcat consistent (`mysqldump --single-transaction` o `pg_dump`), perquè copiar els fitxers d'una BD en ús pot donar una còpia corrupta. Als equips dels tècnics, **Veeam Agent for Windows (Free)** copia la carpeta Documents al NAS.
- **Mitjà 1 (local):** NAS de 2 badies (p. ex. Synology DS224+ amb 2 × 8 TB en RAID 1, ~8 TB útils; en calen ~3 TB per a 5 setmanes). Està en una sala diferent de la del servidor, connectat a un SAI, amb credencials pròpies i instantànies immutables, perquè un atac al servidor no arribi a les còpies.
- **Mitjà 2 (extern):** **Microsoft Azure Blob Storage**, regió *Spain Central* (Madrid). El NAS hi replica cada còpia amb Hyper Backup, xifrada amb AES-256 abans de sortir de l'oficina i amb bloqueig d'immutabilitat contra el ransomware. Les completes mensuals passen a la capa d'arxiu (més barata). Com a còpia extra, cada mes es grava la completa en un **disc dur USB** que queda desconnectat.
- **Ubicació fora de lloc:** la còpia lògica és al centre de dades d'Azure a la UE (compleix el RGPD). El disc USB mensual el guarda la gerència fora de l'oficina, en una caixa ignífuga.
- **Responsable:** l'administrador de sistemes (o l'empresa de manteniment informàtic). Revisa cada matí l'informe de còpies, repeteix les que fallin i fa la prova de restauració mensual. La clau de xifratge es guarda en un gestor de contrasenyes i una còpia segellada la custodia la gerència.

---

## 🛟 Estratègia de recuperació

### Com es compleix l'RPO de 4 h (Comptabilitat/Clients)

- Les incrementals de 11:00, 14:00, 17:00 i 20:00 i la diferencial de les 22:00 fan que el temps màxim entre dues còpies en horari laboral sigui de **3 h** (de 8:00 a 11:00, per exemple).
- Cada còpia es replica al núvol en acabar: si el NAS es perd, la pèrdua màxima continua sent de 3 h.
- Si una còpia falla, Bareos envia una alerta per correu i l'administrador la repeteix abans d'una hora (el marge de 3 h a 4 h ho permet).

### Com es compleix l'RTO de 4 h (Comptabilitat/Clients)

Es restaura sempre primer des del NAS i només es recorre al núvol si l'oficina queda inutilitzada. Les BD ocupen només 20 GB:

- Per la LAN de 1 Gbps (~100 MB/s): **~4 minuts**.
- Des del núvol amb la fibra de 600 Mbps (~75 MB/s): **~5 minuts**.

La resta del temps és per preparar el servidor i comprovar les dades.

| Escenari | Origen de la restauració | Temps estimat (BD) |
| --- | --- | --- |
| Registre o fitxer esborrat | Instantània del NAS | < 30 min |
| BD de Comptabilitat/Clients corrupta | NAS: completa + diferencial + incrementals del dia | ≈ 1 h |
| Fallada del servidor Ubuntu (maquinari) | NAS: reinstal·lar Ubuntu (o màquina virtual al NAS) + configuració + BD | 2–3 h |
| Desastre a l'oficina (incendi, ransomware al NAS) | Núvol: primer les BD en un servidor o VM nova, després la resta (420 GB ≈ 1,6 h de baixada) | 3–4 h (BD) |

### Procediment de restauració de les dades crítiques

1. Aïllar el problema (desconnectar de la xarxa si és ransomware) i avisar el responsable.
2. Triar el punt de restauració net més recent.
3. Restaurar la completa del diumenge, l'última diferencial i les incrementals del dia, en aquest ordre, i importar el bolcat a la BD.
4. Comprovar la integritat de la BD i que els usuaris de Comptabilitat i Clients hi poden treballar.
5. Restaurar la resta de dades (Projectes, carpetes personals) quan les BD ja funcionen: tenen RPO de 24 h i no tenen requisit d'RTO.
6. Documentar l'incident: hora, causa, dades perdudes i temps real de recuperació.

**Proves:** cada mes es restaura la BD de Comptabilitat en un entorn de prova i es cronometra. Si el temps real supera les 4 h, es revisa el pla (servidor de reserva o restauració directa en màquina virtual).

---

## 📦 Què cal lliurar

- [x] Document amb les respostes individuals → [Fase 1](#-fase-1--respostes-individuals)
- [x] Document amb la proposta unificada → [Fase 2](#-fase-2--proposta-unificada)
- [x] Document amb la proposta final, cronograma setmanal i estratègia de recuperació → [Proposta final](#-proposta-final) i [Estratègia de recuperació](#-estratègia-de-recuperació)
