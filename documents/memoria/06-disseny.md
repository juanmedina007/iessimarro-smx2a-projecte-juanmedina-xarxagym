# 6. Disseny de la solució

## Decisions tècniques i comparativa d'alternatives

Per definir l'arquitectura de xarxa i de serveis del centre esportiu **XarxaGym**, s'han analitzat dues decisions tècniques clau comparant alternatives amb criteris objectius de cost, prestacions, escalabilitat i manteniment.

### Decisió 1: Segmentació de xarxa mitjançant VLAN gestionables vs. xarxa plana sense segmentar

| Criteri | Alternativa A (Triada): Segmentació amb VLAN (802.1Q) | Alternativa B (Descartada): Xarxa plana única |
| :--- | :--- | :--- |
| Cost | Mitjà-baix: encaminador GW-01 (59,90 €) i commutador gestionable SW-01 (79,99 €) | Baix: commutador no gestionable estàndard (~35 €) |
| Prestacions | Aïllament del trànsit de gestió, administració, serveis interns i WiFi de socis | Congestió i difusió (*broadcast*) compartida entre tots els equips |
| Escalabilitat | Permet afegir noves VLAN (control d'accés, videovigilància) sense recablejar | Molt limitada; qualsevol ampliació augmenta el risc i el soroll de xarxa |
| Manteniment i seguretat | Regles de tallafocs per subxarxa i control d'accés estricte entre zones | Sense aïllament entre clients WiFi i el servidor central SRV-XARXAGYM |

**Solució triada i justificació:** Es tria l'**Alternativa A (segmentació amb VLAN)** perquè en un gimnàs conviuen equips d'administració i el servidor central amb usuaris externs connectats per WiFi (AP-01 i AP-02). La inversió addicional és mínima i garanteix l'aïllament lògic i el compliment del RGPD.

### Decisió 2: Servidor central dedicat Linux (Ubuntu Server 24.04 LTS) vs. serveis distribuïts o en núvol públic

| Criteri | Alternativa A (Triada): Servidor central local Ubuntu Server 24.04 LTS (SRV-XARXAGYM) | Alternativa B (Descartada): Serveis dispersos en equips d'usuari / núvol extern |
| :--- | :--- | :--- |
| Cost | 389,00 € (pagament únic de maquinari + programari lliure sense llicències) | Quotes recurrents mensuals o sobrecàrrega sobre l'equip de recepció |
| Prestacions | Recursos dedicats (Intel i5, 16 GB RAM, NVMe 512 GB) per a DHCP, DNS, web i còpies | Dependència de la sortida a Internet o rendiment irregular en hores punta |
| Escalabilitat | Ampliable fins a 32 GB de RAM i segon disc local per a còpies de seguretat | Escalabilitat subjecta a tarifes externes o limitacions del lloc de treball |
| Manteniment | Administració centralitzada per SSH, registres unificats i còpies locals automàtiques | Configuració fragmentada i major complexitat de recuperació davant fallades |

**Solució triada i justificació:** Es tria l'**Alternativa A (SRV-XARXAGYM)** perquè centralitza els serveis crítics de xarxa (ISC DHCP, BIND9), el portal web Nginx i les còpies automatitzades amb alta disponibilitat local i protecció elèctrica mitjançant SAI-01.

## Plànols i esquemes de la infraestructura

Els plànols i esquemes tècnics s'emmagatzemen a la carpeta documents/planols/ (fitxer font i exportació per a l'Annex E):

* **Plànol de distribució en planta (documents/planols/planol-planta-xarxagym.svg / .drawio):** Representa la distribució física del centre (recepció/administració, sala de fitness, sala d'activitats dirigides i sala tècnica amb l'armari RACK-01), incloent-hi caixetí, escala gràfica, orientació nord, cotes principals i llegenda de punts de xarxa i ubicació de AP-01 i AP-02.
* **Esquema lògic de la xarxa (documents/planols/esquema-logic-xarxagym.svg / .drawio):** Mostra la topologia lògica amb la sortida ISP, l'encaminador/tallafocs GW-01, el commutador SW-01, el servidor SRV-XARXAGYM, els punts d'accés AP-01 i AP-02, les VLAN definides i el pla d'adreçament IPv4.

## Especificacions tècniques i pla d'adreçament IP

### Inventari d'equips i identificadors

| Codi | Equip | Model / Especificacions principals | Ubicació |
| :--- | :--- | :--- | :--- |
| RACK-01 | Armari de comunicacions | Armari mural 19" 6U amb regleta PDU de 6 preses | Sala tècnica / despatx |
| GW-01 | Encaminador / Tallafocs | TP-Link Omada ER605 Gigabit Multi-WAN amb suport VLAN | RACK-01 |
| SW-01 | Commutador principal | TP-Link TL-SG1016DE 16 ports Gigabit gestionable (802.1Q) | RACK-01 |
| SRV-XARXAGYM | Servidor central | Mini-PC Intel Core i5, 16 GB RAM, SSD NVMe 512 GB, Ubuntu Server 24.04 LTS | RACK-01 |
| SAI-01 | Protecció elèctrica | Sistema d'Alimentació Ininterrompuda 900 VA | RACK-01 |
| AP-01 | Punt d'accés WiFi 1 | TP-Link EAP610 WiFi 6 de sostre (multi-SSID) | Zona recepció / sala fitness |
| AP-02 | Punt d'accés WiFi 2 | TP-Link EAP610 WiFi 6 de sostre (multi-SSID) | Sala activitats dirigides |

### Pla d'adreçament IPv4 i segmentació VLAN

| VLAN | Nom de la xarxa | Subxarxa IPv4 | Porta d'enllaç (GW-01) | Rang DHCP / Estàtic | Ús principal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VLAN 10 | Gestió i Infraestructura | 192.168.10.0/24 | 192.168.10.1 | .2 – .20 (Estàtic) | SW-01 (.2), AP-01 (.3), AP-02 (.4) |
| VLAN 20 | Serveis i Administració | 192.168.20.0/24 | 192.168.20.1 | .10 estática / .50-.100 DHCP | SRV-XARXAGYM (192.168.20.10) i PCs de recepció |
| VLAN 30 | WiFi Socis / Convidats | 192.168.30.0/24 | 192.168.30.1 | .50 – .200 (DHCP) | Accés sense fil a Internet i portal web per a clients |
