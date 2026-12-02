# Tasca 10 – Informe: el costat sostenible d'EverPia

**Alumne:** Alex Barneau
**Curs:** 1r SMX – Escola Pia de Mataró
**Projecte:** EverPia, el llarg camí del júnior

---

## 1. Què són els ODS i els criteris ASG?

Abans de començar he hagut d'entendre bé uns quants conceptes, perquè al principi tot em semblava el mateix.

**Sostenibilitat:** és fer les coses de manera que no ens carreguem el planeta ni perjudiquem la gent que vindrà després. No només va de medi ambient, també de tractar bé les persones i que l'empresa funcioni bé econòmicament.

**ODS (Objectius de Desenvolupament Sostenible):** són 17 objectius que va aprovar l'ONU el 2015 dins l'Agenda 2030. Són com una "llista de deures" per a tot el món: acabar amb la pobresa, igualtat, energia neta, etc.

**Criteris ASG:** són la manera de puntuar si una empresa és sostenible o no. Cada lletra és una part:

| Lletra | Què vol dir | Exemple en una empresa d'informàtica |
| :---: | --- | --- |
| **A** | Ambiental: com afecta el planeta | Quanta llum gasten els servidors, què fem amb els ordinadors vells |
| **S** | Social: com tracta les persones | Igualtat entre homes i dones, horaris, formació |
| **G** | Governança: com es dirigeix l'empresa | Ser honestos, complir les lleis, protegir les dades |

La manera com ho he entès jo: **els ODS són l'objectiu i els ASG són com la nota que et posen** per veure si hi estàs ajudant. Per això DigiCore ens avalua amb criteris ASG.

### I el sector IT què hi pinta?

Mirant l'article del Pacto Mundial he vist que la informàtica té una part bona i una part dolenta:

- **El bo:** gràcies a la informàtica es pot fer teletreball (menys cotxes), es gasta menys paper i es poden fer moltes coses més ràpid.
- **El dolent:** els servidors i els centres de dades gasten moltíssima electricitat, els ordinadors i mòbils generen molts residus i a més al sector hi ha molt poques noies. També hi ha el tema de la ciberseguretat i les dades personals.

O sigui, que una empresa com EverPia pot millorar bastant en les tres lletres.

---

## 2. Exercici d'escalfament

| # | Mesura | Lletra | Per què |
| :---: | --- | :---: | --- |
| 1 | Apagar els equips automàticament a la nit | A | Es gasta menys llum. |
| 2 | Horari flexible per conciliar | S | És pensar en les persones i les seves famílies. |
| 3 | Protocol per protegir dades dels clients | G | És complir la llei (RGPD) i fer les coses ben fetes com a empresa. |
| 4 | Portar els equips vells a un gestor de residus | A | Així no contaminen i es poden reciclar peces. |
| 5 | Publicar cada any un informe de resultats | G | És ser transparent. |
| 6 | Selecció sense foto al currículum | S | Perquè no et triïn o et descartin pel físic. |
| 7 | Codi ètic que prohibeix regals de proveïdors | G | Per evitar "favors" i corrupció. |
| 8 | Electricitat 100 % renovable | A | Menys CO₂. |

El que més em va costar va ser diferenciar la S de la G. Al final em vaig quedar amb això: si va de **persones** és S, i si va de **normes i com es mana a l'empresa** és G.

---

## 3. Els ODS que he triat

He triat tres ODS i he intentat que cada un tingui a veure amb una lletra diferent, així em sortien les tres segur:

- **ODS 7 – Energia neta:** en una empresa d'informàtica hi ha servidors encesos 24 hores, i això és molta llum. Crec que és el que més es nota a nivell ambiental.
- **ODS 5 – Igualtat de gènere:** a la meva classe de SMX gairebé no hi ha noies, i al sector passa el mateix. Per això em va semblar important.
- **ODS 16 – Institucions sòlides (pau i justícia):** sembla que no té res a veure amb la informàtica, però sí: nosaltres toquem les dades dels clients, i si no les protegim bé o no som honestos és un problema gros.

---

## 4. Les accions que proposo

### ODS 7 – Energia neta

**1. Ajuntar tots els servidors en un de sol amb màquines virtuals.**
Si l'empresa té diversos servidors vells (un pels fitxers, un pel domini, un per les impressores...), es poden passar tots a màquines virtuals dins d'un sol servidor nou, per exemple amb Proxmox, que és el que hem vist a classe. Així només hi ha una màquina encesa en comptes de quatre.

**2. Posar els serveis al núvol en un proveïdor que faci servir energia renovable.**
Hi ha empreses de hosting que diuen que els seus centres de dades funcionen amb energia verda. La idea seria triar una d'aquestes per a les webs i les còpies de seguretat dels clients.

### ODS 5 – Igualtat de gènere

**3. Fer un pla d'igualtat i revisar els sous cada any.**
Mirar cada any si les dones i els homes que fan la mateixa feina cobren el mateix, i si no, arreglar-ho.

**4. Agafar noies de cicles d'informàtica en pràctiques amb una mentora.**
Fer un acord amb instituts (com el meu) perquè vinguin alumnes noies a fer pràctiques, i que una treballadora de l'empresa les ajudi. També es podrien fer xerrades a l'ESO perquè més noies s'animin a estudiar informàtica.

### ODS 16 – Institucions sòlides

**5. Treure's una certificació de seguretat (ISO 27001).**
És una norma que obliga l'empresa a tenir ben organitzat com protegeix la informació (contrasenyes, còpies, què fer si hi ha un atac...). I ve una empresa de fora a comprovar que ho fas de veritat.

**6. Comprar només a proveïdors que siguin responsables.**
Abans de comprar ordinadors o contractar serveis, mirar si l'empresa proveïdora tracta bé els treballadors, recicla, etc., i fer-los signar un codi de conducta.

---

## 5. Taula 1. ODS, acció i aspecte ASG

| ODS | Acció concreta | ASG | Per què l'he classificat així? |
| --- | --- | :---: | --- |
| *ODS 12* | *Allargar la vida dels portàtils ampliant RAM i disc en lloc de comprar-ne de nous* | *A* | *Redueix els residus electrònics i el consum de materials. (exemple)* |
| ODS 7 | Ajuntar els servidors en un de sol amb màquines virtuals | A | Hi ha menys màquines enceses i es gasta menys electricitat. |
| ODS 7 | Núvol amb energia renovable | A | La llum que fan servir els nostres serveis no contamina. |
| ODS 5 | Pla d'igualtat i revisió de sous | S | Va de tractar igual a totes les persones de l'empresa. |
| ODS 5 | Pràctiques i mentoria per a noies | S | Dona oportunitats a persones que estan poc representades al sector. |
| ODS 16 | Certificació de seguretat ISO 27001 | G | És organitzar bé l'empresa, controlar riscos i complir la llei. |
| ODS 16 | Comprar a proveïdors responsables | G | Té a veure amb com pren decisions l'empresa i ser ètics. |

Em surten dues accions de cada lletra (A, S i G).

---

## 6. Taula 2. Impacte en els grups d'interès

**+** = hi guanyen · **–** = els costa esforç o diners · **–/+** = una mica de les dues coses

| Acció | Grup d'interès | Com l'afecta | Efecte |
| --- | --- | --- | :---: |
| *Allargar la vida dels portàtils (exemple)* | *Direcció i propietaris* | *Gasta menys en equips nous* | *+* |
| | *Treballadors* | *Treballen amb equips que no són els més nous* | *–* |
| | *Departament de TI* | *Més hores d'ampliació i manteniment* | *+* |
| | *Proveïdors maquinari* | *Venen menys equips, però poden oferir reparacions* | *–/+* |
| | *Client (DigiCore)* | *Pot presentar un proveïdor amb menys impacte ambiental* | *+* |
| | *Societat (medi ambient)* | *Redueix residus electrònics* | *+* |
| **1. Ajuntar servidors** | Direcció | Ha de comprar un servidor nou, però després paga menys de llum | –/+ |
| | Departament de TI | Ha de fer tota la migració (moltes hores), però després només ha de mantenir una màquina | –/+ |
| | Treballadors | Durant la migració potser estan una estona sense accés als fitxers | – |
| | DigiCore | El servei és igual o millor i el proveïdor contamina menys | + |
| | Medi ambient | Menys consum de llum | + |
| **2. Núvol renovable** | Direcció | Potser és una mica més car | – |
| | Departament de TI | Ha de buscar el proveïdor i passar-ho tot | – |
| | Proveïdor de núvol actual | Perd el client | – |
| | DigiCore | Els serveis que contracta contaminen menys | + |
| | Medi ambient | Menys CO₂ | + |
| **3. Pla d'igualtat** | Treballadores | Cobren el mateix que els seus companys | + |
| | Direcció | Si hi ha diferències, les ha de pagar | – |
| | Recursos humans | Més feina per fer l'informe cada any | – |
| | DigiCore | Treballa amb una empresa que compleix la llei d'igualtat | + |
| **4. Pràctiques per a noies** | Alumnes | Poden fer pràctiques de veritat i tenir una referent | + |
| | Treballadora mentora | Ha de dedicar temps a ajudar a més de la seva feina | – |
| | Direcció | Perd una mica de temps de l'equip, però pot trobar futures treballadores | –/+ |
| | Societat | Més noies a la informàtica | + |
| **5. ISO 27001** | Direcció | La certificació i les auditories costen diners | – |
| | Departament de TI | Ha d'escriure molts procediments i documents | – |
| | Treballadors | Han de fer cas a més normes (contrasenyes llargues, doble factor, cursets) | – |
| | DigiCore | Està tranquil perquè les seves dades estan protegides | + |
| **6. Proveïdors responsables** | Proveïdors | Han de demostrar que fan les coses bé, i si no, els deixen de comprar | – |
| | Direcció / compres | Comprar es fa més lent perquè s'ha de revisar més | – |
| | DigiCore | Sap que darrere nostre tampoc hi ha empreses que fan coses mal fetes | + |
| | Societat | Es premia les empreses que treballen bé | + |

El que he vist fent aquesta taula és que **ser sostenible no surt gratis**. Gairebé sempre hi ha algú que ha de fer un esforç, sobretot el departament de TI i els treballadors. Per mi s'hauria de fer poc a poc i explicant-ho bé, perquè si no la gent ho veurà com una molèstia.

---

## 7. Beneficis

**Ambientals:**
- Es gasta menys llum i hi ha menys CO₂.
- Hi ha menys ordinadors que acaben a les escombraries.

**Socials:**
- Dins l'empresa hi ha més igualtat.
- Més noies poden entrar al món de la informàtica.
- Les dades de la gent estan més protegides.

**Econòmics:**
- A la llarga es paga menys de llum.
- Hi ha menys risc d'una multa per protecció de dades o d'un atac informàtic.
- I el més important per a l'empresa: **és més fàcil que clients com DigiCore ens renovin el contracte.**

---

## 8. Conclusió

A DigiCore li interessa treballar amb nosaltres si som sostenibles, perquè ara a ells també els avaluen pels proveïdors que tenen. Si el seu proveïdor informàtic contamina menys, tracta bé la gent i protegeix bé les dades, DigiCore queda millor i té menys riscos. Jo crec que, a més, és una manera de demostrar que som una empresa de confiança i no només "els que arreglen ordinadors".

---

## Fonts

- Pacto Mundial (2023). *Tics ante los ODS: Potenciales y debilidades*. <https://www.pactomundial.org/noticia/potencialidades-y-debilidades-del-sector-de-las-tics-ante-los-ods/>
- Nacions Unides. Objectius de Desenvolupament Sostenible. <https://www.un.org/sustainabledevelopment/es/>
- Apunts del mòdul de Sostenibilitat.
