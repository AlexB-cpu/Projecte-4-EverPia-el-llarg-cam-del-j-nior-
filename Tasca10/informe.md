# 🌱 Tasca 10 – Informe: el costat sostenible d'EverPia

| | |
| --- | --- |
| **Alumne** | Alex Barneau |
| **Curs** | 1r SMX – Escola Pia de Mataró |
| **Projecte** | EverPia, el llarg camí del júnior |

---

## Índex

1. [Què són els ODS i els criteris ASG?](#1-què-són-els-ods-i-els-criteris-asg)
2. [Exercici d'escalfament](#2-exercici-descalfament)
3. [Els ODS que he triat](#3-els-ods-que-he-triat)
4. [Les accions que proposo](#4-les-accions-que-proposo)
5. [Taula 1. ODS, acció i aspecte ASG](#5-taula-1-ods-acció-i-aspecte-asg)
6. [Taula 2. Impacte en els grups d'interès](#6-taula-2-impacte-en-els-grups-dinterès)
7. [Beneficis](#7-beneficis)
8. [Conclusió](#8-conclusió)
9. [Ús de la intel·ligència artificial](#9-ús-de-la-intel·ligència-artificial)
10. [Fonts](#fonts)

---

## 1. Què són els ODS i els criteris ASG?

Abans de començar he hagut d'entendre bé uns quants conceptes, perquè al principi tot em semblava el mateix.

**Sostenibilitat:** és fer les coses de manera que no perjudiquem el planeta ni les persones que vindran després. No només té a veure amb el medi ambient: també vol dir tractar bé les persones i que l'empresa funcioni bé econòmicament.

**ODS (Objectius de Desenvolupament Sostenible):** són 17 objectius que l'ONU va aprovar el 2015 dins de l'Agenda 2030. Són com una "llista de deures" per a tot el món: acabar amb la pobresa, aconseguir la igualtat, fer servir energia neta, etc.

**Criteris ASG:** són la manera de valorar si una empresa és sostenible o no. Cada lletra correspon a una part:

| Lletra | Què vol dir | Exemple en una empresa d'informàtica |
| :---: | --- | --- |
| **A** | **Ambiental:** com afecta el planeta | Quanta electricitat consumeixen els servidors, què fem amb els ordinadors vells |
| **S** | **Social:** com tracta les persones | Igualtat entre homes i dones, horaris, formació |
| **G** | **Governança:** com es dirigeix l'empresa | Ser honestos, complir les lleis, protegir les dades |

> 💡 **Com ho he entès jo:** els ODS són l'objectiu, i els criteris ASG són com la nota que et posen per veure si hi estàs contribuint. Per això DigiCore ens avalua amb criteris ASG.

### I el sector IT, quin paper hi té?

Llegint l'article del Pacto Mundial he vist que la informàtica té una part bona i una part dolenta:

- ✅ **El que és bo:** gràcies a la informàtica es pot fer teletreball (menys cotxes), es gasta menys paper i moltes tasques es poden fer més ràpidament.
- ⚠️ **El que és dolent:** els servidors i els centres de dades consumeixen moltíssima electricitat, els ordinadors i els mòbils generen molts residus i, a més, al sector hi ha molt poques noies. També hi ha el tema de la ciberseguretat i les dades personals.

Per tant, una empresa com EverPia pot millorar bastant en les tres lletres.

---

## 2. Exercici d'escalfament

| # | Mesura | Lletra | Per què |
| :---: | --- | :---: | --- |
| 1 | Apagar els equips automàticament a la nit | **A** | Es consumeix menys electricitat. |
| 2 | Horari flexible per conciliar la vida laboral i familiar | **S** | És pensar en les persones i en les seves famílies. |
| 3 | Protocol per protegir les dades dels clients | **G** | És complir la llei (RGPD) i fer les coses ben fetes com a empresa. |
| 4 | Portar els equips vells a un gestor de residus | **A** | Així no contaminen i se'n poden reciclar peces. |
| 5 | Publicar cada any un informe de resultats | **G** | És ser transparent. |
| 6 | Selecció sense foto al currículum | **S** | Perquè no et triïn o et descartin pel físic. |
| 7 | Codi ètic que prohibeix acceptar regals de proveïdors | **G** | Per evitar "favors" i corrupció. |
| 8 | Electricitat 100 % renovable | **A** | Menys emissions de CO₂. |

> 💡 El que més em va costar va ser diferenciar la **S** de la **G**. Al final em vaig quedar amb aquesta idea: si va de **persones**, és S; si va de **normes i de com es dirigeix l'empresa**, és G.

---

## 3. Els ODS que he triat

He triat tres ODS i he intentat que cadascun estigui relacionat amb una lletra diferent, perquè així segur que em sortien les tres:

| ODS | Lletra | Per què l'he triat |
| --- | :---: | --- |
| ⚡ **ODS 7 – Energia neta i assequible** | A | En una empresa d'informàtica hi ha servidors encesos 24 hores, i això representa molta electricitat. Crec que és on més es nota l'impacte ambiental. |
| ⚖️ **ODS 5 – Igualtat de gènere** | S | A la meva classe de SMX gairebé no hi ha noies, i al sector passa el mateix. Per això em va semblar important. |
| 🏛️ **ODS 16 – Pau, justícia i institucions sòlides** | G | Sembla que no tingui res a veure amb la informàtica, però sí: nosaltres gestionem les dades dels clients, i si no les protegim bé o no som honestos, és un problema greu. |

---

## 4. Les accions que proposo

### ⚡ ODS 7 – Energia neta i assequible

**1. Unificar tots els servidors en un de sol amb màquines virtuals.**
Si l'empresa té diversos servidors vells (un per als fitxers, un per al domini, un per a les impressores...), es poden passar tots a màquines virtuals dins d'un sol servidor nou, per exemple amb **Proxmox**, que és el que hem vist a classe. Així només hi ha una màquina encesa en lloc de quatre.

**2. Allotjar els serveis al núvol en un proveïdor que faci servir energia renovable.**
Hi ha empreses d'allotjament (*hosting*) que asseguren que els seus centres de dades funcionen amb energia verda. La idea seria triar-ne una per a les webs i les còpies de seguretat dels clients.

### ⚖️ ODS 5 – Igualtat de gènere

**3. Fer un pla d'igualtat i revisar els sous cada any.**
Comprovar cada any si les dones i els homes que fan la mateixa feina cobren el mateix i, si no és així, corregir-ho.

**4. Acollir alumnes de cicles d'informàtica en pràctiques amb una mentora.**
Fer un acord amb instituts (com el meu) perquè hi vinguin alumnes noies a fer pràctiques i que una treballadora de l'empresa les acompanyi. També es podrien fer xerrades a l'ESO perquè més noies s'animin a estudiar informàtica.

### 🏛️ ODS 16 – Pau, justícia i institucions sòlides

**5. Obtenir una certificació de seguretat (ISO 27001).**
És una norma que obliga l'empresa a tenir ben organitzada la protecció de la informació (contrasenyes, còpies de seguretat, què fer si hi ha un atac...). A més, una entitat externa ve a comprovar que realment es compleix.

**6. Comprar només a proveïdors responsables.**
Abans de comprar ordinadors o contractar serveis, comprovar si l'empresa proveïdora tracta bé els treballadors, recicla, etc., i fer-li signar un codi de conducta.

---

## 5. Taula 1. ODS, acció i aspecte ASG

| ODS | Acció concreta | ASG | Per què l'he classificat així? |
| --- | --- | :---: | --- |
| *ODS 12* | *Allargar la vida dels portàtils ampliant la RAM i el disc en lloc de comprar-ne de nous* | *A* | *Redueix els residus electrònics i el consum de materials. (exemple)* |
| ODS 7 | Unificar els servidors en un de sol amb màquines virtuals | **A** | Hi ha menys màquines enceses i es consumeix menys electricitat. |
| ODS 7 | Núvol amb energia renovable | **A** | L'electricitat que fan servir els nostres serveis no contamina. |
| ODS 5 | Pla d'igualtat i revisió de sous | **S** | Es tracta de tractar igual totes les persones de l'empresa. |
| ODS 5 | Pràctiques i mentoria per a noies | **S** | Dona oportunitats a persones que estan poc representades al sector. |
| ODS 16 | Certificació de seguretat ISO 27001 | **G** | És organitzar bé l'empresa, controlar els riscos i complir la llei. |
| ODS 16 | Comprar a proveïdors responsables | **G** | Té a veure amb com pren decisions l'empresa i amb ser ètics. |

> ✅ Resultat: tinc **dues accions de cada lletra** (A, S i G).

---

## 6. Taula 2. Impacte en els grups d'interès

**Llegenda:** **+** = hi surten guanyant · **–** = els suposa esforç o diners · **–/+** = una mica de les dues coses

| Acció | Grup d'interès | Com l'afecta | Efecte |
| --- | --- | --- | :---: |
| *Allargar la vida dels portàtils (exemple)* | *Direcció i propietaris* | *Gasta menys en equips nous* | *+* |
| | *Treballadors* | *Treballen amb equips que no són els més nous* | *–* |
| | *Departament de TI* | *Més hores d'ampliació i manteniment* | *+* |
| | *Proveïdors de maquinari* | *Venen menys equips, però poden oferir reparacions* | *–/+* |
| | *Client (DigiCore)* | *Pot presentar un proveïdor amb menys impacte ambiental* | *+* |
| | *Societat (medi ambient)* | *Redueix els residus electrònics* | *+* |
| **1. Unificar servidors** | Direcció | Ha de comprar un servidor nou, però després paga menys electricitat | –/+ |
| | Departament de TI | Ha de fer tota la migració (moltes hores), però després només ha de mantenir una màquina | –/+ |
| | Treballadors | Durant la migració potser es queden una estona sense accés als fitxers | – |
| | DigiCore | El servei és igual o millor i el proveïdor contamina menys | + |
| | Medi ambient | Menys consum d'electricitat | + |
| **2. Núvol renovable** | Direcció | Potser és una mica més car | – |
| | Departament de TI | Ha de buscar el proveïdor i migrar-ho tot | – |
| | Proveïdor de núvol actual | Perd el client | – |
| | DigiCore | Els serveis que contracta contaminen menys | + |
| | Medi ambient | Menys emissions de CO₂ | + |
| **3. Pla d'igualtat** | Treballadores | Cobren el mateix que els seus companys | + |
| | Direcció | Si hi ha diferències, les ha de corregir i pagar | – |
| | Recursos humans | Més feina per fer l'informe cada any | – |
| | DigiCore | Treballa amb una empresa que compleix la llei d'igualtat | + |
| **4. Pràctiques per a noies** | Alumnes | Poden fer pràctiques reals i tenir una referent | + |
| | Treballadora mentora | Ha de dedicar temps a acompanyar-les, a més de fer la seva feina | – |
| | Direcció | Perd una mica de temps de l'equip, però pot trobar futures treballadores | –/+ |
| | Societat | Més noies a la informàtica | + |
| **5. ISO 27001** | Direcció | La certificació i les auditories costen diners | – |
| | Departament de TI | Ha de redactar molts procediments i documents | – |
| | Treballadors | Han de seguir més normes (contrasenyes llargues, doble factor, cursos) | – |
| | DigiCore | Està tranquil perquè les seves dades estan protegides | + |
| **6. Proveïdors responsables** | Proveïdors | Han de demostrar que fan les coses bé; si no, se'ls deixa de comprar | – |
| | Direcció / compres | Comprar és més lent perquè s'ha de revisar més | – |
| | DigiCore | Sap que darrere nostre tampoc no hi ha empreses que facin les coses malament | + |
| | Societat | Es premien les empreses que treballen bé | + |

> 💭 **Reflexió:** fent aquesta taula he vist que **ser sostenible no surt gratis**. Gairebé sempre hi ha algú que ha de fer un esforç, sobretot el departament de TI i els treballadors. Per a mi, s'hauria de fer de mica en mica i explicant-ho bé, perquè si no la gent ho veurà com una molèstia.

---

## 7. Beneficis

| 🌍 Ambientals | 👥 Socials | 💶 Econòmics |
| --- | --- | --- |
| Es consumeix menys electricitat i s'emet menys CO₂. | Dins de l'empresa hi ha més igualtat. | A la llarga es paga menys d'electricitat. |
| Menys ordinadors acaben com a residus. | Més noies poden entrar al món de la informàtica. | Hi ha menys risc d'una sanció per protecció de dades o d'un atac informàtic. |
| | Les dades de les persones estan més protegides. | **I el més important per a l'empresa: és més fàcil que clients com DigiCore ens renovin el contracte.** |

---

## 8. Conclusió

A DigiCore li interessa treballar amb nosaltres si som sostenibles, perquè ara a ells també els avaluen pels proveïdors que tenen. Si el seu proveïdor informàtic contamina menys, tracta bé les persones i protegeix bé les dades, DigiCore en surt beneficiada i té menys riscos.

A més, crec que és una manera de demostrar que som una empresa de confiança i no només "els que arreglen ordinadors".

---

## 9. Ús de la intel·ligència artificial

Per ser transparent, explico com he fet servir la IA en aquesta tasca.

| | |
| --- | --- |
| **Eina** | Claude (model Opus 5.5), d'Anthropic |
| **Data** | 30 de novembre de 2026 |
| **Per a què l'he fet servir** | Corregir les faltes d'ortografia i millorar la presentació de l'informe |

**Instrucció (*prompt*) que vaig escriure:**

> *"Correigex aquesta tasca, les faltes de ortografia i fesla mes bonica i presentable"*

**Què ha fet la IA:**

- Corregir l'ortografia i la gramàtica (per exemple, "per" i "per a", o concordances com "es premien les empreses").
- Canviar algunes paraules col·loquials per altres de més adequades (per exemple, "llum" per "electricitat").
- Posar els noms oficials dels ODS.
- Millorar el format: índex, taules, requadres destacats i icones.

**Què és meu:**

Les idees, els ODS triats, les sis accions, la classificació ASG, les taules d'impacte, la reflexió i la conclusió són meus. La IA no ha afegit contingut nou: només ha corregit i ha donat format al que jo ja havia escrit.

**Captura de pantalla:**

![Captura de la conversa amb Claude corregint l'informe](img/captura-ia-informe.png)

---

## Fonts

- Pacto Mundial (2023). *TICs ante los ODS: potencialidades y debilidades*. <https://www.pactomundial.org/noticia/potencialidades-y-debilidades-del-sector-de-las-tics-ante-los-ods/>
- Nacions Unides. *Objectius de Desenvolupament Sostenible*. <https://www.un.org/sustainabledevelopment/es/>
- Apunts del mòdul de Sostenibilitat.
- Anthropic. Claude (Opus 5.5) [eina d'IA], utilitzada per a la correcció i el format. <https://claude.ai>
