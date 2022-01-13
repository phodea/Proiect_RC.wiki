UNIVERSITATEA TEHNICĂ “GHEORGHE ASACHI” IAŞI, FACULTATEA DE AUTOMATICĂ ȘI      
  CALCULATOARE, SPECIALIZAREA CALCULATOARE ŞI TEHNOLOGIA INFORMAŢIEI 
                  
# Rețele de calculatoare - proiect

## Titlul proiectului: Descoperire topologie - RIPv2		

Coordonator: Prof. Nicolae-Alexandru Botezatu

Studenti: Hodea Paul-Emanuel, 1308A; Aur Octavian-Andrei, 1307B 

### Cuprins

	- Introducere
	- Istoric - protocolul RIP
	- RIPv2
	- Pasi implementare proiect
	- Bibliografie





### Introducere

> Un protocol de rutare specifică cum routerele comunică între ele pentru a distribui informații, care le permit să selecteze rute între oricare două noduri pe o rețea de calculatoare. Routerele efectuează funcțiile de „direcționare a traficului” pe Internet. Pachetele de date sunt redirecționate prin rețelele internetului de la router la router până când ajung la computerul de destinație. Rutarea algoritmica determină alegerea specifică a rutei. Fiecare router are o cunoaștere prealabilă numai a rețelelor atașate la acesta direct (vecin). Un protocol de rutare împărtășește aceste informații mai întâi vecinilor imediați și apoi întregii rețele. În acest fel, routerele dobândesc cunoștințe despre topologia rețelei.Multe protocoale de rutare sunt definite în documente de standarde tehnice numit RFC-uri.

> Rutarea se poate baza pe algoritmi cu vectori-distanţă (numiţi şi algoritmi Bellman-Ford), care car ca ruterele să paseze periodic copii ale tabelelor de rutare vecinilor cei mai apropiaţi din reţea. Fiecare destinatar adaugă la tabelă un vector-distanţă (propria "valoare" distanţă) şi o expediază vecinilor săi cei mai apropiaţi. Acest proces se desfăşoară în toate direcţiile între routerele aflate în imediată vecinătate.

> Acest proces pas-cu-pas face ca fiecare router sa afle informaţii despre celelalte routere şi să-şi dezvolte o perspectivă cumulativă asupra "distaţelor" reţelei. De exemplu, un protocol timpuriu de rutare este Routing Information Protocol (protocol de rutare a informaţiilor), sau RIP . Acesta utilizează două unităţi de măsură pentru distanţe ca să determine cea mai bună cale următoare pentru orice pachet. Aceste unităţi de măsură pentru distanţă (tacturile şi hopurile) sunt dependente de timp.


### Istoric - protocolul RIP

> S-au stabilit trei versiuni ale acestui protocol: RIPv1, RIPv2 și RIPng.

> RIPv1 - Specificația originală de RIP a fost definita în RFC 1058 (iunie 1988) utiliza rutarea pe baza adresării "classfull". Prin urmare, actualizările periodice, nu includeau și informația de subrețea specifice VLSM, astfel era necesar ca subrețelele existente să fie toate de aceeași dimensiune. Totodată nu există suport pentru autentificarea routerelor făcându-l vulnerabil atacurilor asupra rețelei.

> RIPv2 - a fost dezvoltată în 1993 , publicată ca RFC 1723 în 1994 și a declarat Internet Standard 56 în 1998. Acesta a inclus capacitatea de a transporta informații de subrețea, sprijinind astfel rutarea între domenii fără clasă (CIDR). Pentru a menține compatibilitatea înapoi, a rămas limita de număr de hopuri la 15. 

> RIPng - RIPng (eng. RIP next generation) a fost definit în RFC 2080 și reprezintă o extensie a lui lui RIPv1 oferind suport pentru IPv6. RIPng trimite actualizări utilizând UDP, pe portul 521, către grupul multicast, pe adresa FF02::9.

