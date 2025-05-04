### Einstellungen Flot-Diagramme Adapter
 \
Nach der Installation der Instanz zu den Objekten wechseln.  
Da sich diese Schritte wiederholen, werde ich das hier nur für die Objekt-ID Hausverbrauch zeigen.  
Die Objekt-ID "0_userdata.0.Charge_Control.Allgemein.Hausverbrauch" suchen und rechts auf das Zahnrad klicken:  
 \
![grafik](https://github.com/user-attachments/assets/a56b2993-3461-4692-8165-cc8de289dded)  
 \
 \
In dem Fenster, was sich dann öffnet, Aktiviert auswählen, um die Einstellungen zu öffnen:  

![grafik](https://github.com/user-attachments/assets/05ff058e-e656-4427-b51e-b4147372d77f)  
 \
 \
Hier dann folgende Werte eintragen und unten auf SPEICHERN klicken:  
(Die Aufbewahrungsdauer kann nach eigenem belieben eingestellt werden)  
 \
![grafik](https://github.com/user-attachments/assets/d61098ce-2ea9-4c9e-a47c-16ff302eb1d9)  
 \
 \
Das muss jetzt für folgende Objekt-ID's wiederholt werden, wenn vorhanden:  
* 0_userdata.0.E3DC_Wallbox.Allgemein.WallboxLeistungAktuell
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.04
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_SOH
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.04
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_SOH
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.04
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_SOH
* e3dc-rscp.0.BAT.BAT_1.DCB_0.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_1.DCB_0.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_1.DCB_0.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_1.DCB_0.DCB_CELL_TEMPERATURE.04
* e3dc-rscp.0.BAT.BAT_1.DCB_0.DCB_SOH
* e3dc-rscp.0.BAT.BAT_1.DCB_1.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_1.DCB_1.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_1.DCB_1.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_1.DCB_1.DCB_CELL_TEMPERATURE.04
* e3dc-rscp.0.BAT.BAT_1.DCB_1.DCB_SOH
* e3dc-rscp.0.BAT.BAT_1.DCB_2.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_1.DCB_2.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_1.DCB_2.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_1.DCB_2.DCB_CELL_TEMPERATURE.04
* e3dc-rscp.0.BAT.BAT_1.DCB_2.DCB_SOH
* e3dc-rscp.0.EMS.BAT_SOC
* e3dc-rscp.0.EMS.POWER_BAT
* e3dc-rscp.0.EMS.POWER_GRID
* e3dc-rscp.0.EMS.POWER_HOME
* e3dc-rscp.0.EMS.POWER_PV
* e3dc-rscp.0.EMS.POWER_WB_ALL
* e3dc-rscp.0.EMS.STATUS_4
* e3dc-rscp.0.EMS.STATUS_7
* e3dc-rscp.0.PVI.PVI_0.Phase_0.AC_POWER
* e3dc-rscp.0.PVI.PVI_0.Phase_1.AC_POWER
* e3dc-rscp.0.PVI.PVI_0.Phase_2.AC_POWER
* e3dc-rscp.0.PVI.PVI_0.String_0.DC_POWER
* e3dc-rscp.0.PVI.PVI_0.String_0.DC_VOLTAGE
* e3dc-rscp.0.PVI.PVI_0.String_1.DC_POWER
* e3dc-rscp.0.PVI.PVI_0.String_1.DC_VOLTAGE
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.00
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.01
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.02
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.03  

<br><br>
Wenn alle aktiviert wurden, dann zu der Flot Instanz wechseln und den Flot Editor öffnen, indem mann auf den Pfeil klickt:<br>

![grafik](https://github.com/user-attachments/assets/c7d76d37-18cd-40bb-bd62-b701aec6bd2a)<br><br>
***

### View 28_E3DC_PV_Diagramm:
Hier ein neues Diagramm erstellen und einen Ausagekräftigen Namen vergeben z.B. PV Leistung für das PV-Diagramm:  
![grafik](https://github.com/user-attachments/assets/9c6cf60e-ca17-48f4-8873-e04ec665fc45)  
 \
 \
Die Einstellungen für das PV-Diagramm sind nur Beispiele und können natürlich individuell angepasst werden.  
 \
 \
Einstellungen im Reiter Eingangsdaten.  
Hier müssen unter ID (von oben nach unten) folgende Objekt-IDs ausgewählt werden, wenn vorhanden:  

* e3dc-rscp.0.EMS.POWER_HOME
* 3dc-rscp.0.EMS.POWER_BAT
* e3dc-rscp.0.EMS.POWER_PV
* e3-rscp.0.EMS.POWER_GRIDdc
* e3dc-rscp.0.EMS.BAT_SOC
* 0_userdata.0.E3DC_Wallbox.Allgemein.WallboxLeistungAktuell
* e3dc-rscp.0.EMS.STATUS_4
* e3dc-rscp.0.EMS.STATUS_7
* modbus.2.holdingRegisters.40  

 \
![grafik](https://github.com/user-attachments/assets/c43a3dbd-4332-4234-afc9-2bc33005fa46)  
 \
 \
Einstellungen im Reiter Markierungen:  
![grafik](https://github.com/user-attachments/assets/c281c396-8f63-47a4-91bd-982312358f34)<br><br><br>

Einstellungen im Reiter Zeit:  
![grafik](https://github.com/user-attachments/assets/450f77dc-4309-491c-b4d0-f9b249152bb7)<br><br><br>  

Einstellungen im Reiter Optionen:  
![grafik](https://github.com/user-attachments/assets/1e5eb917-8f1b-4aae-91ab-d0f5cc669185)<br><br><br>

1. Mit dem Button Vorschau aktualisieren, kann man sich nach jeder Änderung eine aktuelle Vorschau erstellen lassen.  
2. Wenn dann alles eingestellt ist, auf Speichern klicken und 3. den Link in der Mitte kopieren  
Darauf achten das auch der ganze Link kopiert wird, da dieser sehr lang ist, muss nach unten gescrollt werden:
  
![grafik](https://github.com/user-attachments/assets/4ebbcf94-c5c4-4514-91fd-31396599af3a)<br><br>
Jetzt zum VIS.Editor wechseln und die View 28_E3DC_PV_Diagramm öffnen auf das Widget basic - iFrame klicken und den Link bei Quelle einfügen:  
 \
![grafik](https://github.com/user-attachments/assets/2937ed09-1773-4d5d-b7d8-66bd62fc7969)<br><br><br>

***
Für die nächsten Diagramme werde ich nur noch die Einstellungen für den Flot Editor zeigen, da sich der Rest wiederholt.  
Wenn ein Reiter bei den Bildern fehlt, dann weil dort keine Einstellungen vorgenommen wurden.<br><br><br>

### View 28_E3DC_String_Diagramme:  

(enthält drei Diagramme)  

![grafik](https://github.com/user-attachments/assets/10e1e552-5495-4c60-854d-294b5bee6fbf)<br><br>  

Einstellungen Flot:  

**Objekt-IDs 1.Diagramm:**
* e3dc-rscp.0.PVI.PVI_0.String_0.DC_VOLTAGE
* e3dc-rscp.0.PVI.PVI_0.String_1.DC_VOLTAGE

![grafik](https://github.com/user-attachments/assets/53aeb5b4-d93c-4c54-befb-8ca0665977dd)<br><br>

**Objekt-IDs 2.Diagramm:**
* e3dc-rscp.0.PVI.PVI_0.String_0.DC_POWER
* e3dc-rscp.0.PVI.PVI_0.String_1.DC_POWER

![grafik](https://github.com/user-attachments/assets/1a23dbbb-63f1-4d47-86fd-cc2c7d63bde6)<br><br>

**Objekt-IDs 3.Diagramm:**
* e3dc-rscp.0.PVI.PVI_0.Phase_0.AC_POWER
* e3dc-rscp.0.PVI.PVI_0.Phase_1.AC_POWER
* e3dc-rscp.0.PVI.PVI_0.Phase_2.AC_POWER

![grafik](https://github.com/user-attachments/assets/1937920e-c0d1-4770-800d-604aed30bbb2)<br><br>  

Reiter Zeit und Optionen haben bei allen drei Diagramme die gleiche Einstellung:  

![grafik](https://github.com/user-attachments/assets/4789ace9-f746-4851-9169-43d15f100bb1)  

![grafik](https://github.com/user-attachments/assets/7560eca4-8c01-469b-8ccb-e50e66998c4c)<br><br><br>

### View 28_E3DC_WR_Diagramm:  

![grafik](https://github.com/user-attachments/assets/009be79d-5759-420d-b8fe-fe58b11239b6)<br><br>  

Einstellungen Flot:  

**Objekt-IDs:**
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.00
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.01
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.02
* e3dc-rscp.0.PVI.PVI_0.TEMPERATURE.03  

In meiner Darstellung ist noch ein Temperatursensor enthalten, der auch die Raumfeuchte misst.<br><br>
![grafik](https://github.com/user-attachments/assets/3c091bd7-3a6f-4a6f-a3b4-754ad561eee9)
![grafik](https://github.com/user-attachments/assets/b4557ee6-19b1-4496-8f21-6d235c0afc1c)
![grafik](https://github.com/user-attachments/assets/55fd50be-7260-45f1-9982-8a3d89652cee)
![grafik](https://github.com/user-attachments/assets/40c45995-9c9e-4d69-b688-a4b93e97152e)<br><br><br>

### View 28_E3DC_SOH_Diagramm:  

![grafik](https://github.com/user-attachments/assets/490b1440-2411-4ec7-a583-6f7af1633c34)<br><br>  

Einstellungen Flot:  

**Objekt-IDs wenn vorhanden:**
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_SOH
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_SOH
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_SOH
* e3dc-rscp.0.BAT.BAT_1.DCB_0.DCB_SOH
* e3dc-rscp.0.BAT.BAT_1.DCB_1.DCB_SOH
* e3dc-rscp.0.BAT.BAT_1.DCB_2.DCB_SOH  

![grafik](https://github.com/user-attachments/assets/14751aa4-4e2b-47f9-b76f-ee05fd43c218)
![grafik](https://github.com/user-attachments/assets/f039a2c2-1058-4cf7-a493-63fbaadc14c3)  
Hier muss jeder seine Garantiezeit für die Batterien einstellen:  
![grafik](https://github.com/user-attachments/assets/b184e0b7-0029-4abd-820d-365e9be54faf)
![grafik](https://github.com/user-attachments/assets/dc1126c7-0abf-4cc4-b319-a649ecaf0cf1)<br><br><br>

### View 28_E3DC_Zell_Temp_Diagramm:  

(enthält bei mir sechs Diagramme)  

![grafik](https://github.com/user-attachments/assets/2599cfdd-f5f4-4cf5-a02f-427dd7a934aa)<br><br>  

Einstellungen Flot:  

**Objekt-IDs 1.Diagramm:**
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_0.DCB_0.DCB_CELL_TEMPERATURE.04

![grafik](https://github.com/user-attachments/assets/2723d6aa-cdf3-4d3f-bbf8-53eb3799fab0)<br><br>

**Objekt-IDs 2.Diagramm:**
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_0.DCB_1.DCB_CELL_TEMPERATURE.04

![grafik](https://github.com/user-attachments/assets/d5a22538-fd83-4951-b33c-56009aa47026)<br><br>

**Objekt-IDs 3.Diagramm:**
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.00
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.01
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.03
* e3dc-rscp.0.BAT.BAT_0.DCB_2.DCB_CELL_TEMPERATURE.04

![grafik](https://github.com/user-attachments/assets/9cbe9dd9-1c60-4612-b05d-8d4ab02e234f)<br><br>

Die restlichen Batterien werden gleich aufgebaut und spare ich mir hier :-)  
Diese Einstellungen sind bei allen Diagramme wieder gleich:  
![grafik](https://github.com/user-attachments/assets/e959db1d-dd33-4364-b1e8-3130b7571e07)
![grafik](https://github.com/user-attachments/assets/bc41fa0f-b1eb-4c85-baca-2ed1770d5f1d)




  



