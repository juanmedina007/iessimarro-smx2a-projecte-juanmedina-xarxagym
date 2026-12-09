# 1. Introducció i context

El nou centre esportiu XarxaGym obri les seues instal·lacions sense cap infraestructura informàtica ni de xarxa desplegada. Es tracta d'una empresa privada del sector esportiu, del fitnes i de la salut que ofereix sala de musculació i càrdio, activitats dirigides, assessorament esportiu i gestió d'abonaments, amb una plantilla inicial de 8 treballadors repartits entre Direcció i Administració (2 persones), Recepció i Atenció al Client (2 persones) i Monitors de Sala i Activitats (4 persones), i una previsió d'entre 250 i 400 socis actius. Actualment, en ser un local de nova obertura, només disposa de l'alta d'accés a Internet de l'operador amb un encaminador bàsic i dels equips d'escriptori per a recepció i administració, però no compta amb cablejat estructurat per zones, segmentació de xarxa, servidors locals ni mesures de seguretat o còpies de seguretat configurades. Aquesta manca de connectivitat segmentada i de serveis interns centralitzats posa en risc l'operativitat diària del centre, la protecció de les dades de gestió i la qualitat de la connexió per a treballadors, socis i convidats.

A partir d'aquest plantejament, el repte del projecte és dissenyar i implementar la infraestructura informàtica completa per a un gimnàs de nova obertura (XarxaGym), garantint la connectivitat interna segmentada, l'accés segur a Internet, la gestió centralitzada d'usuaris i l'allotjament d'un portal web informatiu per als socis. Per assolir-ho, el projecte s'emmarca dins del cicle formatiu de grau mitjà en Sistemes Microinformàtics i Xarxes (2n SMX - Grup A, curs 2026-2027) i implica els mòduls professionals i resultats d'aprenentatge següents:

| Mòdul professional | Resultats d'aprenentatge (RA) implicats | Aportació al projecte |
| :--- | :--- | :--- |
| MP04 · Sistemes Operatius en Xarxa | RA1 i RA2 | Instal·lació i administració del servidor Linux, usuaris, grups i recursos compartits |
| MP06 · Seguretat Informàtica | RA2 i RA3 | Regles de tallafocs restrictives i automatització de còpies de seguretat periòdiques |
| MP07 · Serveis en Xarxa | RA1, RA2 i RA3 | Configuració i verificació dels serveis DHCP, DNS intern i HTTP |
| MP08 · Aplicacions Web | RA1 i RA2 | Desplegament i manteniment del portal web corporatiu de XarxaGym |
| Projecte Intermodular | RA1 i RA2 | Caracterització de l'organització i del sector, anàlisi de viabilitat i pressupost |

Pel que fa a l'abast del treball, el projecte ha arribat fins a l'etiqueta `p4-fase6` al final de la Pràctica 4, sense haver executat físicament el desplegament ni haver recollit evidències reals d'implantació o proves en producció. Per tant, els apartats 8, 9 i 10 d'aquesta memòria es redacten en mode previsió, definint el procediment d'implantació previst, el pla de proves amb criteris d'acceptació pendents d'execució i els riscos previsibles, sense inventar cap resultat ni evidència.

La resta de la memòria s'organitza en els apartats d'objectius i indicadors, anàlisi de la situació inicial i requeriments, normativa aplicable, planificació i organització, disseny de la solució, pressupost, procediment d'implantació previst, proves i validació, incidències i solucions, seguretat i medi ambient, conclusions i propostes de millora, bibliografia, resum i annexos corresponents.
