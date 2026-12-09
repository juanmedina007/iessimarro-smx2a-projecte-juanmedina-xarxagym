# 3. Anàlisi de la situació inicial i requeriments

## Estat de partida

XarxaGym és un centre esportiu de nova obertura que compta amb una plantilla inicial de 8 treballadors distribuïts en tres àrees: Direcció i Administració (2 persones), Recepció i Atenció al Client (2 persones) i Monitors de Sala i Activitats (4 persones), a més d'una previsió d'entre 250 i 400 socis actius. Pel que fa a l'estat informàtic actual, el local només disposa de l'alta d'accés a Internet de l'operador amb un encaminador bàsic i dels equips d'escriptori per a recepció i administració. No existeix cablejat estructurat per zones, ni segmentació de xarxa, ni servidors locals, ni polítiques de tallafocs o còpies de seguretat desplegades. El plànol de distribució i l'esquema lògic s'elaboren i s'enllacen a l'apartat 6 (disseny de la solució) i a l'Annex E.

## Requeriments funcionals i tècnics

| Codi | Tipus | Requeriment | Objectiu |
| :--- | :--- | :--- | :--- |
| RQ-01 | Tècnic | Definir subxarxes IPv4 separades per a administració, recepció, sala i convidats. | OE1 |
| RQ-02 | Funcional | Assignar adreces IP, màscara, porta d'enllaç i paràmetres de xarxa de forma automàtica als clients mitjançant DHCP. | OE2 |
| RQ-03 | Funcional | Resoldre els noms de domini interns dels serveis locals del gimnàs mitjançant un servidor DNS intern. | OE3 |
| RQ-04 | Funcional | Servir el portal web informatiu de XarxaGym (amb horaris, tarifes i contacte) mitjançant Apache o Nginx. | OE4 |
| RQ-05 | Tècnic | Aplicar regles de tallafocs restrictives per defecte permetent únicament els ports i serveis necessaris. | OE5 |
| RQ-06 | Tècnic | Automatitzar còpies de seguretat periòdiques de les configuracions i del portal web del projecte. | OE5 |

## Restriccions del projecte

* **Pressupost:** Estimació inicial entre 1.400 € i 1.900 € (IVA no inclòs) segons el plantejament del projecte, subjecta al desglossament detallat de l'apartat 7.
* **Termini:** Execució tècnica prevista de 5 setmanes (de l'11/01/2027 al 12/02/2027) dins del calendari de 2n SMX (amb lliurament LL1 el 29/01/2027 i LL2 el 19/02/2027).
* **Espai i equipament:** Adequació a la distribució física del gimnàs de nova obertura i als equips d'escriptori ja adquirits, complementats amb el maquinari i l'entorn virtualitzat definits al disseny.
* **Normativa:** Compliment de la normativa aplicable vigent, especialment en matèria de protecció de dades i gestió de residus/seguretat.
* **Continuïtat del servei:** En tractar-se d'un projecte no executat físicament fins a l'etiqueta `p4-fase6`, el procediment d'implantació, les proves i els riscos es presenten en mode previsió, i en una implantació real caldria minimitzar qualsevol interrupció operativa del centre.
