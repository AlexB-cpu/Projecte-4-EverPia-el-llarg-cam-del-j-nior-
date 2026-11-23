# Pràctica: consultes DNS i mDNS

**Mòdul:** MP 0227 – Serveis de xarxa · 2n SMX · Escola Pia Santa Anna – Mataró
**Tema:** Consultes DNS (autoritatives i no autoritatives) i mDNS
**Alumne:** Alex · **Data:** 23/11/2026

---

## Introducció

En aquesta pràctica s'utilitzen les eines `nslookup` i `dig` des del terminal de la màquina virtual per consultar registres DNS (A, NS, MX, SOA), distingir respostes autoritatives de no autoritatives i comprovar la resolució de noms local amb mDNS entre dues màquines virtuals.

> **Nota:** les adreces IP i els noms de servidor marcats amb `<...>` són marcadors. Cal substituir-los per la sortida real obtinguda en executar les comandes.

---

## 1. IP de www.xtec.cat (resposta no autoritativa)

**Propòsit:** consultar la IP de la pàgina i comprovar que la resposta és no autoritativa.

```console
alex@alex-VirtualBox:~$ nslookup www.xtec.cat
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   www.xtec.cat
Address: <IP_de_www.xtec.cat>
alex@alex-VirtualBox:~$
```

**Observació:** l'avís `Non-authoritative answer` indica que la resposta ve de la memòria cau del resolutor local i no directament del servidor que gestiona el domini.

---

## 2. Servidors de noms de upf.edu amb el DNS de Google (8.8.8.8)

**Propòsit:** obtenir els registres NS del domini `upf.edu` preguntant al servidor 8.8.8.8.

```console
alex@alex-VirtualBox:~$ dig @8.8.8.8 NS upf.edu

;; flags: qr rd ra; QUERY: 1, ANSWER: <n>, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
upf.edu.    <TTL>   IN  NS  <ns1_upf>.
upf.edu.    <TTL>   IN  NS  <ns2_upf>.

;; SERVER: 8.8.8.8#53(8.8.8.8)
alex@alex-VirtualBox:~$
```

**Observació:** la resposta no porta el flag `aa`, per tant no és autoritativa. Els noms de la secció ANSWER són els servidors de noms de la UPF, que s'utilitzen a l'apartat següent.

---

## 3. Consulta directa a un servidor de noms de la UPF (resposta autoritativa)

**Propòsit:** preguntar a un dels NS de `upf.edu` obtinguts a l'apartat 2 i comprovar que la resposta és autoritativa.

```console
alex@alex-VirtualBox:~$ dig @<ns1_upf> www.upf.edu

;; flags: qr aa rd; QUERY: 1, ANSWER: <n>, AUTHORITY: <n>, ADDITIONAL: <n>

;; ANSWER SECTION:
www.upf.edu.    <TTL>   IN  A   <IP_de_www.upf.edu>

;; SERVER: <IP_ns1_upf>#53(<ns1_upf>)
alex@alex-VirtualBox:~$
```

**Observació:** ara apareix el flag `aa` (*authoritative answer*), de manera que la resposta ve del servidor responsable del domini `upf.edu`.

---

## 4. Dominis de correu de upf.edu (registres MX)

**Propòsit:** consultar els servidors de correu del domini.

```console
alex@alex-VirtualBox:~$ dig MX upf.edu +short
<prioritat>  <servidor_correu_1>.
<prioritat>  <servidor_correu_2>.
alex@alex-VirtualBox:~$
```

**Observació:** els registres MX indiquen quins servidors reben el correu del domini. El valor numèric és la prioritat: s'utilitza primer el més baix.

---

## 5. Consulta d'escolapia.cat al servidor de noms de la UPF

**Propòsit:** comprovar que el servidor de la UPF no resol un domini que no gestiona.

```console
alex@alex-VirtualBox:~$ dig @<ns1_upf> escolapia.cat

;; ->>HEADER<<- opcode: QUERY, status: REFUSED
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available
alex@alex-VirtualBox:~$
```

**Observació:** el servidor respon `REFUSED` (o no dona cap resposta útil) perquè només és autoritatiu per als seus dominis i no accepta consultes recursives per a dominis externs.

---

## 6. Registre SOA d'escolapia.cat

**Propòsit:** mostrar el registre d'inici d'autoritat (*Start of Authority*) del domini.

```console
alex@alex-VirtualBox:~$ dig SOA escolapia.cat

;; ANSWER SECTION:
escolapia.cat.  <TTL>  IN  SOA  <ns_primari>. <correu_admin>.
                <serial> <refresh> <retry> <expire> <minimum>
alex@alex-VirtualBox:~$
```

**Observació:** el SOA identifica el servidor de noms primari, el correu de l'administrador i els temps (serial, refresh, retry, expire i TTL negatiu) que controlen la sincronització de la zona.

---

## 7. Consulta mDNS entre dues màquines virtuals

**Propòsit:** resoldre el nom d'una màquina de la xarxa local sense servidor DNS, usant mDNS (domini `.local`).

**Màquina 1** (`alex-VirtualBox`):

```console
alex@alex-VirtualBox:~$ sudo apt install avahi-daemon avahi-utils
alex@alex-VirtualBox:~$ hostname
alex-VirtualBox
alex@alex-VirtualBox:~$
```

**Màquina 2** (`alex-VirtualBox2`, nom d'exemple: cal posar el de la segona VM):

```console
alex@alex-VirtualBox2:~$ avahi-resolve -n alex-VirtualBox.local
alex-VirtualBox.local    <IP_màquina_1>
alex@alex-VirtualBox2:~$ ping -c 3 alex-VirtualBox.local
PING alex-VirtualBox.local (<IP_màquina_1>) 56(84) bytes of data.
64 bytes from alex-VirtualBox.local (<IP_màquina_1>): icmp_seq=1 ttl=64 time=<ms>
alex@alex-VirtualBox2:~$
```

**Observació:** mDNS permet que les màquines de la mateixa xarxa local es resolguin pel nom `.local` mitjançant multidifusió, sense cap servidor DNS. Les dues màquines han d'estar a la mateixa xarxa (xarxa interna o adaptador pont).

---

## Conclusions finals

- Una resposta **no autoritativa** ve de la memòria cau d'un resolutor; una **autoritativa** (flag `aa`) ve del servidor que gestiona el domini.
- Els registres **NS**, **MX** i **SOA** descriuen qui gestiona el domini, on es rep el correu i com es manté la zona.
- Un servidor autoritatiu no resol dominis aliens (`REFUSED`).
- **mDNS** permet resoldre noms en una xarxa local sense servidor DNS.
