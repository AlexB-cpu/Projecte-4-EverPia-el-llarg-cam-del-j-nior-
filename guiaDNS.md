# Projecte de Consultoria DNS – TechCloud Solutions

**Mòdul:** Serveis de xarxa (CFGM SMX)
**Tema:** Protocol DNS: píndola formativa i auditoria de resolució de noms (CLI)
**Client:** Innovació Tecnològica del Maresme S.L.
**Alumne/a:** `<Cognoms, Nom>`
**Data:** `<dd/mm/aaaa>`

> **Nota d'ús d'aquest document:** els blocs de terminal mostren l'**estructura** de la sortida de cada comanda. Els valors entre `<...>` (IPs, TTL, serial, etc.) s'han de substituir pels que doni la vostra màquina virtual en executar-les, i cal adjuntar-hi la captura real. No s'han inventat valors com si fossin definitius.

---

## 1. Introducció

Aquest document recull les dues fases del projecte: la **formació teòrica** al personal tècnic del client sobre el funcionament del DNS i una **auditoria pràctica** de resolució de noms amb `dig` i `nslookup` sobre el domini `tecnocampus.cat`, més una prova de resolució local amb **mDNS**.

---

## 2. Fase teòrica: píndola formativa

### 2.1 Enllaç al vídeo

- **Vídeo (5–10 min):** `<enllaç a YouTube / Vimeo / Google Drive amb permisos de visualització oberts>`

### 2.2 Mapa conceptual

![Mapa conceptual DNS](captures/mapa_conceptual_dns.png)

### 2.3 Resum dels conceptes exposats al vídeo

| Concepte | Idea clau |
|---|---|
| **Concepte de DNS** | Sistema que tradueix noms de domini (`www.exemple.cat`) en adreces IP i viceversa. Objectius: facilitar l'accés als recursos amb noms recordables, desacoblar el nom de la IP i distribuir la gestió. |
| **Gestió de dominis** | Es contracta a un *registrador* (acreditat pel registre del TLD, p. ex. `.cat`): es comprova disponibilitat, es registren les dades del titular, es fixen els servidors de noms i es paga una renovació periòdica. |
| **Arquitectura DNS** | Clients (*resolvers/stub*), servidors recursius, servidors arrel, servidors de TLD i servidors autoritatius, més la memòria cau (*cache*). |
| **Estructura jeràrquica** | Arbre invertit: arrel (`.`) → TLD (`.cat`) → domini (`tecnocampus.cat`) → subdominis/hosts. |
| **Procés de resolució** | Consulta **recursiva** (el client demana la resposta final al servidor recursiu) vs. **iterativa** (el servidor recursiu va preguntant als Root, TLD i autoritatius, que només donen la referència següent). |
| **Tipus de zones** | **Directa** (nom → IP) i **inversa** (IP → nom, `in-addr.arpa`). **Primària** (conté l'original editable) i **secundària** (còpia per transferència de zona). |
| **Resolució local** | **mDNS** (Multicast DNS): resolució de noms `.local` sense servidor DNS centralitzat. |

---

## 3. Fase pràctica: auditoria de resolució de noms

### 3.1 Comprovació de la configuració de xarxa

Entorn: màquina virtual **Zorin OS** amb dues interfícies:

- `enp0s3` → mode **NAT** (sortida a Internet).
- `enp0s8` → mode **Adaptador pont (Bridged)** amb IP estàtica assignada pel responsable tècnic.

```bash
usuari@zorin-vm:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> ...
    inet 127.0.0.1/8 scope host lo
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet <IP_NAT>/24 ... scope global dynamic enp0s3
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet <IP_ESTATICA_BRIDGED>/<MASCARA> ... scope global enp0s8
```
*(Sortida d'exemple: substituir per la real.)*

📸 **Captura:** `captures/00_ip_a.png`

**Observació:** `enp0s3` rep la configuració per DHCP del NAT de VirtualBox i dona accés a Internet; `enp0s8` té una IP estàtica a la xarxa local, necessària per a les proves entre equips (mDNS).

---

### 3.2 Part A. Diagnosi avançada amb `dig`

#### Comanda 1: registre A

```bash
usuari@zorin-vm:~$ dig tecnocampus.cat A

;; ANSWER SECTION:
tecnocampus.cat.    <TTL>    IN    A    <IP_OBTINGUDA>

;; Query time: <n> msec
;; SERVER: <IP_SERVIDOR_DNS>#53(<IP_SERVIDOR_DNS>)
```
*(Sortida d'exemple: substituir per la real.)*

📸 **Captura:** `captures/01_dig_A.png`

**Anàlisi:**
- **IP de resposta:** `<IP_OBTINGUDA>` (és l'adreça on resol el nom).
- **TTL:** `<TTL>` segons: temps durant el qual la resposta es pot guardar a la memòria cau abans de tornar a consultar.
- **Servidor DNS que ha respost:** `<IP_SERVIDOR_DNS>` (línia `SERVER`), normalment el resolver configurat al sistema (`systemd-resolved` o el del NAT).

#### Comanda 2: registre NS

```bash
usuari@zorin-vm:~$ dig tecnocampus.cat NS

;; ANSWER SECTION:
tecnocampus.cat.    <TTL>    IN    NS    <servidor_noms_1>.
tecnocampus.cat.    <TTL>    IN    NS    <servidor_noms_2>.
...
```
*(Sortida d'exemple: substituir per la real.)*

📸 **Captura:** `captures/02_dig_NS.png`

**Anàlisi:** els servidors de noms **autoritatius** del domini són: `<llista de NS obtinguts>`. Són els que contenen la zona original i poden respondre amb autoritat.

#### Comanda 3: registre SOA

```bash
usuari@zorin-vm:~$ dig tecnocampus.cat SOA

;; ANSWER SECTION:
tecnocampus.cat.  <TTL>  IN  SOA  <mname>. <rname>. <serial> <refresh> <retry> <expire> <minimum>
```
*(Sortida d'exemple: substituir per la real.)*

📸 **Captura:** `captures/03_dig_SOA.png`

**Anàlisi:**
- **Correu de l'administrador (`rname`):** `<rname>`. Cal recordar que al registre SOA el primer punt substitueix la `@` (p. ex. `admin.exemple.cat.` equival a `admin@exemple.cat`).
- **Número de sèrie (`serial`):** `<serial>`. Indica la versió de la zona; els servidors secundaris el comparen amb el seu per decidir si cal una transferència de zona.

#### Comanda 4: resolució inversa

```bash
usuari@zorin-vm:~$ dig -x <IP_OBTINGUDA_COMANDA_1>

;; ANSWER SECTION:
<IP_invertida>.in-addr.arpa.  <TTL>  IN  PTR  <nom_de_domini>.
```
*(Sortida d'exemple: substituir per la real. Si no hi ha registre PTR, la resposta serà `NXDOMAIN` o sense secció `ANSWER`; cal indicar-ho així.)*

📸 **Captura:** `captures/04_dig_x.png`

**Anàlisi:** el registre **PTR** associa una IP a un nom dins la zona inversa (`in-addr.arpa`, amb els octets de la IP escrits al revés). La IP introduïda resol a: `<nom_de_domini_obtingut>`. Pot no coincidir amb `tecnocampus.cat`, ja que la zona inversa la gestiona normalment el propietari del bloc d'IPs (el proveïdor o hosting) i no el titular del domini.

---

### 3.3 Part B. Comprovació amb `nslookup` (mode interactiu)

#### Comanda 5: consulta no autoritativa

```text
usuari@zorin-vm:~$ nslookup
> set type=A
> tecnocampus.cat
Server:         <IP_SERVIDOR_DNS>
Address:        <IP_SERVIDOR_DNS>#53

Non-authoritative answer:
Name:   tecnocampus.cat
Address: <IP_OBTINGUDA>
> exit
```
*(Sortida d'exemple: substituir per la real.)*

📸 **Captura:** `captures/05_nslookup_noauth.png`

**Anàlisi:** la resposta és **no autoritativa** (*Non-authoritative answer*) perquè no prové d'un servidor que tingui la zona `tecnocampus.cat` com a pròpia, sinó d'un servidor recursiu que l'ha obtinguda d'un altre servidor o de la seva **memòria cau**.

#### Comanda 6: consulta autoritativa directa

```text
usuari@zorin-vm:~$ nslookup
> server <PRIMER_NS_OBTINGUT_A_LA_COMANDA_2>
Default server: <PRIMER_NS_OBTINGUT_A_LA_COMANDA_2>
Address: <IP_NS>#53
> set type=A
> tecnocampus.cat
Server:         <PRIMER_NS_OBTINGUT_A_LA_COMANDA_2>
Address:        <IP_NS>#53

Name:   tecnocampus.cat
Address: <IP_OBTINGUDA>
> exit
```
*(Sortida d'exemple: substituir per la real.)*

📸 **Captura:** `captures/06_nslookup_auth.png`

**Anàlisi:** en consultar directament un servidor autoritatiu, **desapareix** la línia `Non-authoritative answer` (si és el cas a la vostra captura, confirmar-ho). La IP ha de coincidir amb la de la Comanda 5 (`<IP_OBTINGUDA>`), amb la diferència que aquesta resposta ve de la font original de la zona i no d'una memòria cau.

---

### 3.4 Part C. Resolució local i protocol mDNS

#### Nom d'host de la màquina Zorin OS

```bash
usuari@zorin-vm:~$ hostname
<NOM_HOST>
```
📸 **Captura:** `captures/07_hostname.png`

#### Prova de ping des d'un altre equip

```bash
usuari@altre-equip:~$ ping <NOM_HOST>.local
PING <NOM_HOST>.local (<IP_ESTATICA_BRIDGED>) 56(84) bytes of data.
64 bytes from <NOM_HOST>.local (<IP_ESTATICA_BRIDGED>): icmp_seq=1 ttl=64 time=<n> ms
...
```
*(Sortida d'exemple: substituir per la real. Si no respon, comprovar que `avahi-daemon` està actiu a Zorin OS i que ambdós equips són a la mateixa xarxa bridged.)*

📸 **Captura:** `captures/08_ping_local.png`

**Anàlisi del protocol mDNS (Multicast DNS):**
- Permet resoldre noms de la xarxa local (domini `.local`) **sense cap servidor DNS** dedicat.
- Cada equip escolta consultes enviades per **multicast** (IPv4 `224.0.0.251`) i respon si el nom demanat és el seu.
- Utilitza el port **UDP 5353**.
- **Avantatge:** configuració zero. Equips, impressores o dispositius es troben pel nom en xarxes petites sense administrar zones ni registres DNS. En Linux sol implementar-lo `avahi-daemon`.

---

## 4. Conclusions finals

- El DNS és un sistema **jeràrquic i distribuït** que depèn de servidors arrel, TLD i autoritatius, amb memòria cau per millorar el rendiment.
- `dig` i `nslookup` permeten diferenciar respostes **autoritatives** i **no autoritatives**, i revisar registres A, NS, SOA i PTR, útil per diagnosticar la lentitud i incidents del client.
- El **TTL** i el **serial del SOA** són claus per entendre la propagació i el cacheig dels canvis.
- **mDNS** resol noms en xarxa local sense servidor central, i complementa el DNS tradicional.

---

## 5. Fonts i eines consultades

- Documentació `man dig`, `man nslookup` i `man avahi-daemon`.
- RFC 1034 i 1035 (DNS) i RFC 6762 (Multicast DNS).
- **Declaració d'ús d'IA generativa:** s'ha utilitzat Claude (Anthropic) com a ajuda per estructurar aquest document `guia.md`. Les execucions, captures i comprovacions a la màquina virtual són del propi alumne/a. `<ajustar aquesta declaració al vostre ús real>`
