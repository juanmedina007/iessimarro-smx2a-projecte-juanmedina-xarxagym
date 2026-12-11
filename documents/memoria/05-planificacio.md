# 5. Planificació i organització

## Resum de tasques del projecte

El treball del projecte **XarxaGym** s'organitza al voltant de les activitats planificades a `documents/cronograma.md` i les fitxes d'activitat de `documents/fitxes/` (el detall complet de les quals s'adjunta a l'Annex B). A la taula següent es resumeixen les tasques principals, el rol responsable, la incidència associada i el període previst:

| Tasca | Responsable | Incidència | Setmanes |
| :--- | :--- | :--- | :--- |
| Disseny IPv4, segmentació VLAN i servidor DHCP (`A1`) | Rol A | #13 | Setmana 1 (09/11/2026 - 15/11/2026) |
| Servidor DNS intern i regles de tallafocs (`A2`) | Rol B | #13 | Setmana 2 (16/11/2026 - 22/11/2026) |
| Desplegament del portal web corporatiu de XarxaGym (`A3`) | Rol C | #13 | Setmana 3 (23/11/2026 - 29/11/2026) |
| Còpies de seguretat automatitzades i verificació integral (`A4`) | Rol A | #16 | Setmana 4 (30/11/2026 - 06/12/2026) |
| Revisió global d'evidències, ajustos finals i tancament | Rol A / Equip | #14 | Setmana 5 (07/12/2026 - 22/12/2026) |
| Redacció i revisió de la memòria tècnica (`NM1`–`NM4`) | Rol A, Rol B i Rol C | #18, #19, #20 i #21 | Gener - Febrer 2027 (LL1: 29/01/2027 · LL2: 19/02/2027) |

## Cronograma i desviacions

El cronograma previst de la Pràctica 4 estableix cinc setmanes de treball tècnic (`S1` a `S5`) subjectes a dependències seqüencials: `A1` aporta les subxarxes i l'adreçament base necessaris per a `A2` (DNS i tallafocs); `A1` i `A2` permeten el desplegament i l'accés intern al portal web (`A3`); i `A1`, `A2` i `A3` sostenen les còpies de seguretat i proves integrals (`A4`).

Com que el projecte ha arribat fins a l'etiqueta `p4-fase6` sense execució física del desplegament, aquest cronograma té caràcter previst per a les fases d'implantació i proves. Les desviacions temporals, canvis d'ordre o ajustos registrats durant el desenvolupament es contrasten a partir de `documents/cronograma.md`, les actes del *Diari del Grup* (Annex F) i l'apartat 10 d'aquesta memòria.

## Equip, rols i metodologia de treball

El projecte es desenvolupa de manera individual simulant els tres rols del grup (`Rol A`, `Rol B` i `Rol C`) sota una metodologia àgil lleugera recolzada en Git, GitHub Issues i GitHub Projects:

* **Rol A (Coordinació tècnica, xarxa i DHCP):** Planificació general, disseny IPv4/VLAN, servidor DHCP, còpies de seguretat i seguiment del repositori.
* **Rol B (Serveis de noms i seguretat):** Configuració del servidor DNS intern, polítiques de tallafocs, verificació de ports i auditories bàsiques.
* **Rol C (Desplegament web i documentació):** Posada en marxa del portal web corporatiu de XarxaGym, proves d'accés i suport documental.

Com a normes internes, tots els canvis es pugen a la branca principal seguint *Conventional Commits* en minúscules i sense punt final, incloent sempre `Refs #<número>` al peu del missatge i evitant tancar incidències automàticament abans de la revisió. El cicle de treball combina el seguiment setmanal al *Diari del Grup* (Discussions), les fitxes d'activitat a `documents/fitxes/` i el tauler Kanban amb les columnes *Todo*, *In Progress*, *In Review* i *Done*, tal com es mostra a la Figura 1.

![Figura 1. Tauler Kanban del projecte XarxaGym](figures/fig01-kanban.png)

## Repositori i gestió del projecte a GitHub

La traçabilitat completa del projecte es manté al repositori públic `https://github.com/juanmedina007/iessimarro-smx2a-projecte-juanmedina-xarxagym` i al seu tauler de GitHub Projects vinculat. El projecte s'organitza mitjançant fites (*milestones*, incloent-hi `M3 Memòria del projecte` i les fites de les fases anteriors), etiquetes anotades de lliurament (`lliurament-practica3`, `p4-fase1` a `p4-fase6`, i les de la Pràctica 5 `p5-esborrany` i `lliurament-practica5`), incidències assignades i una estructura de carpetes amb `configuracio/`, `documents/` (amb `fitxes/`, `memoria/` i `planols/`), `evidencies/` i `proves/`.
