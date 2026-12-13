# 📋 Heizstab-Projekt: Zusammenfassung & Handlungsplan
**Ziel:** Elektrischer Heizstab für 2000L-Pufferspeicher zur Urlaubsüberbrückung & PV-Überschussnutzung
**Standort:** Einfamilienhaus mit ETA SH 20 Holzheizung, Solarthermie, PV-Anlage (SUNGROW SG10RT)

---

## 📌 1. Aktuelles Setup & Anforderungen

### 1.1 Bestehende Anlage
| **Komponente**          | **Details**                                                                 | **Relevanz für Heizstab**                     |
|------------------------|-----------------------------------------------------------------------------|-----------------------------------------------|
| **Holzheizung**        | ETA SH 20 (Baujahr ~2012), ETA-tronic Steuerung                              | ✅ Kompatibel mit externen Wärmequellen        |
| **Pufferspeicher**     | 2 × 1000 Liter (2000L Gesamt), gut isoliert, Edelstahl-Flansche               | ✅ **Freier 2"-Flansch auf linkem Tank**       |
| **Solarthermie**       | Auf dem Dach, speist Pufferspeicher                                          | ⚠️ Winter: Geringer Beitrag                  |
| **Zentralheizung**     | Boden- und Wandheizung                                                      | ✅ Keine Änderungen nötig                     |
| **PV-Anlage**          | SUNGROW SG10RT (10 kW Hybrid-Wechselrichter)                                | ✅ **Modbus-Schnittstelle für Steuerung**      |
| **Hydraulik**          | Professionell installiert, hydraulische Weiche vorhanden                      | ✅ Heizstab einfach integrierbar             |

### 1.2 Problemstellung
- **Winter/Urlaub:** Bei Abwesenheit kann das Haus **nicht vor Frost geschützt** werden (Holzheizung muss manuell bedient werden).
- **Ziel:** **Automatische Frostschutzfunktion** + **PV-Überschussnutzung** für Heizung.

---

## 🔍 2. Analyse der Pufferspeicher (Fotoauswertung)

### 2.1 **✅ PERFEKTE VORAUSSETZUNGEN!**
| **Kriterium**               | **Status**                                                                 | **Bewertung** |
|----------------------------|----------------------------------------------------------------------------|---------------|
| **Freier Anschluss**       | ✅ **2"-Flansch mit 8 Schraubenlöchern** auf Oberseite des linken Tanks      | ⭐⭐⭐⭐⭐      |
| **Flanschgröße**           | ✅ **~50–60 mm Innendurchmesser** (Standard für Heizstäbe)                   | ⭐⭐⭐⭐⭐      |
| **Position**               | ✅ **Zentrisch oben** → Optimale Wärmeverteilung                            | ⭐⭐⭐⭐⭐      |
| **Material**               | ✅ **Edelstahl-Flansch** (rostfrei, langlebig)                               | ⭐⭐⭐⭐⭐      |
| **Zustand**                | ✅ **Sauber, keine Korrosion**                                               | ⭐⭐⭐⭐⭐      |

**👉 Fazit:** *Keine Nachrüstung nötig! Der Heizstab kann direkt in den bestehenden Flansch eingebaut werden.*

---

## 🔥 3. Empfohlene Heizstab-Modelle

### 3.1 **Beste Wahl für dein Setup**
| **Modell**               | **Leistung** | **Anschluss** | **Preis** | **PV-Optimierung** | **Empfehlung** |
|-------------------------|--------------|--------------|-----------|-------------------|----------------|
| **My-PV AC-THOR 9s** (oder ELWA) | stufenlos 0–9 kW (bzw. 0–4,5 kW) | 2" (G2) | ~700–900 € | ⭐⭐⭐⭐⭐ (stufenlos regelbar, ideal für PV) | **⭐⭐⭐⭐⭐** |
| **My-PV ELWA** | stufenlos 0–4,5 kW | 1,5"–2" | ~450 € | ⭐⭐⭐⭐⭐ (stufenlos regelbar) | **⭐⭐⭐⭐⭐** |
| **Stiebel Eltron DHB 6 kW** | 6 kW (mehrstufig) | 2" | ~600 € | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **AEG EWH 6 kW** | 6 kW (mehrstufig) | 2" | ~500 € | ⭐⭐⭐ | ⭐⭐⭐ |

**💡 Warum ein stufenlos regelbarer Heizstab (My-PV)?**
✅ **Stufenlose Leistungsregelung** (0–100%) – perfekt für PV-Überschuss (jede Wattzahl wird genutzt, kein Ein/Aus-Flackern)
✅ **Passend für deinen 2"-Flansch**
✅ **Einfache Integration mit OpenWB/Shelly**

⚠️ **Wichtig:** Einfache Heizstäbe (Stiebel/AEG) schalten meist stufig (z. B. 2/4/6 kW) oder nur Ein/Aus. Für reine PV-Überschussnutzung ist ein **stufenlos regelbarer Heizstab (My-PV AC-THOR/ELWA)** deutlich effizienter.

---

## ☀️ 4. Steuerungsoptionen (mit SUNGROW SG10RT)

### 4.1 **SUNGROW SG10RT: Technische Daten**
- **Modbus-Schnittstelle:** RS485 (typische Einstellungen: Baudrate 9600, Parität: Keine, Stopbits: 1, Datenbits: 8, Slave-ID: 1)
  - ⚠️ **Achtung:** Die genauen Einstellungen (Baudrate, Slave-ID) können je nach Firmware variieren. Im Menü des Wechselrichters prüfen!
- **Wichtige Register (beispielhaft – bitte gegen offizielle Doku prüfen!):**
  - PV-Leistung: `0x1000` (Total Active Power, INT32, Faktor 0,1)
  - Hausverbrauch: `0x1002` (falls Smart-Meter angeschlossen)
  - Einspeisung: `0x1004`
  - Bezug: `0x1006`
  - 📄 [Offizielles SUNGROW Modbus-Protokoll (PDF)](https://www.sungrowpower.com/) – dort die exakten Register für dein Modell nachschlagen!

### 4.2 **3 Optionen für die Steuerung**

| **Option**               | **Hardware**                          | **Kosten** | **Aufwand** | **PV-Nutzung** | **Empfehlung** |
|-------------------------|---------------------------------------|------------|------------|----------------|----------------|
| **1. OpenWB + Modbus**  | Raspberry Pi + USB-RS485 + **Schütz (Kontaktor)** + Steuerrelais | ~400–600 € | ⭐⭐        | ⭐⭐⭐⭐⭐       | **⭐⭐⭐⭐⭐** |
| **2. My-PV AC-THOR direkt** | Nur Heizstab (integrierte Regelung) | ~700–900 € | ⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **3. Shelly + Modbus**  | Shelly + Schütz | ~150–250 € | ⭐          | ⭐⭐⭐           | ⭐⭐⭐⭐        |

> ⚠️ **Wichtiger technischer Hinweis:** Ein **Shelly 1PM schaltet max. 16 A (~3,6 kW bei 230V)**. Für einen **4,5–9 kW Heizstab** (dreiphasig) brauchst du zwingend ein **Schütz (Kontaktor, z. B. 4-polig 25A)**, das vom Shelly/OpenWB angesteuert wird. Der Shelly schaltet nur die Steuerspannung des Schützes!

#### **🥇 Option 1: OpenWB + Modbus (Beste Lösung!)**
**Vorteile:**
✅ **100% PV-Überschussnutzung** (kein Netzstromverbrauch)
✅ **Stufenlose Regelung** des Heizstabs möglich (mit My-PV AC-THOR via 0-10V oder PWM)
✅ **Temperatursteuerung** (Heizstab schaltet bei 50°C Puffertemp aus)
✅ **Erweiterbar** (später Batterie, Wallbox, Wärmepumpe)
✅ **Kostenlos & Open-Source**

**Nachteile:**
⚠️ Etwas Einrichtungsaufwand (Raspberry Pi konfigurieren)

**Benötigte Hardware:**
- [Raspberry Pi 4 (4GB)](https://www.amazon.de/) (~100 €)
- [USB-RS485-Adapter](https://www.amazon.de/) (~50 €)
- **Schütz/Kontaktor 25A 4-polig** (~30–50 €) – für den Laststrom des Heizstabs!
- Relais/Shelly 1PM für die Ansteuerung des Schützes (~30 €)
- [DS18B20 Temperatursensor](https://www.amazon.de/) (~10 €)
- Falls stufenlose Regelung gewünscht: **My-PV AC-THOR** (hat direkte Schnittstelle zu OpenWB)

**Steuerungslogik:**
```
EINSCHALTEN, wenn:
- PV-Überschuss > 2 kW UND
- Pufferspeicher-Temperatur < 50°C

AUSSCHALTEN, wenn:
- PV-Überschuss < 1 kW ODER
- Pufferspeicher-Temperatur > 60°C
```

---

## 💰 5. Kostenübersicht

### 5.1 **Investitionskosten**
| **Posten**                     | **Selbsteinbau** | **Fremdeinbau** | **Hinweise** |
|--------------------------------|------------------|-----------------|--------------|
| Heizstab (My-PV ELWA, stufenlos 4,5 kW) | 450 € | 450 € | [My-PV](https://www.my-pv.com/) |
| Alternativ: AC-THOR 9s (0-9 kW) | 800 € | 800 € | Für mehr Leistung |
| Raspberry Pi 4 + SD-Karte      | 100 €            | 100 €           |              |
| USB-RS485-Adapter              | 50 €             | 50 €            |              |
| **Schütz (Kontaktor 25A)**     | 40 €             | 40 €            | **Pflicht für >3,6 kW!** |
| Shelly 1PM (Steuerung Schütz) | 30 €             | 30 €            | Nur 16A max, schaltet Schütz |
| DS18B20 Temperatursensor       | 10 €             | 10 €            |              |
| Kabel, LS-Schalter, FI-Schalter | 120 €           | 120 €           | NYM-J 5×2,5 mm² + C16A 3-polig + FI 30mA |
| Dichtungsmaterial              | 20 €             | 20 €            |              |
| **Elektriker (Anschluss)**     | –                | **300–500 €**   | 3-Phasig (400V) inkl. Schütz-Einbau |
| **Heizungsbauer (Flansch)**    | –                | **100–200 €**   | Falls unsicher |
| **Gesamt**                     | **~820 €**       | **~1220–1520 €** |              |

### 5.2 **Jährliche Einsparungen**
| **Szenario**               | **PV-Überschuss (kWh/Jahr)** | **Heizstab-Nutzung (kWh/Jahr)** | **Einsparung (0,30 €/kWh)** |
|---------------------------|-------------------------------|----------------------------------|-------------------------------|
| Frostschutz (Urlaub)      | 180 kWh                        | 180 kWh                          | **54 €/Jahr**                 |
| Teillast (Übergangszeit)  | 1080 kWh                       | 1080 kWh                         | **324 €/Jahr**                |
| Vollheizung (Notfall)     | 2880 kWh                       | 2880 kWh                         | **864 €/Jahr**                |

**📊 Bei 10 kWp PV-Anlage:**
- **Jährlicher Überschuss:** ~3000–5000 kWh
- **Heizstab-Nutzung:** ~2000–3000 kWh
- **Jährliche Einsparung:** **600–900 €**
- **Amortisation:** **1–2 Jahre**

---

## 📋 6. Schritt-für-Schritt-Einbauplan

### **🔹 Phase 1: Vorbereitung (1–2 Wochen)**
- [ ] **Heizstab bestellen** (My-PV ELWA, stufenlos 0–4,5 kW)
- [ ] **Hardware bestellen** (Raspberry Pi, USB-RS485, Shelly 1PM, DS18B20)
- [ ] **Elektriker kontaktieren** (für 3-Phasen-Anschluss)
- [ ] **FI-Schalter & Sicherung besorgen** (16A, 30 mA)
- [ ] **Kabel besorgen** (NYM-J 5×2,5 mm², 5–10 m)

### **🔹 Phase 2: Heizstab-Einbau (1 Tag)**
> ⚠️ **WICHTIG – SICHERHEIT:** Der Pufferspeicher ist eine **geschlossene, druckbeaufschlagte Anlage** (Betriebsdruck typisch **1,0–2,5 bar**, max. lt. Typenschild meist 3 bar). Der Flansch sitzt **ganz oben** → Tank ist **randvoll**. **Niemals einfach öffnen!** Erst drucklos machen & Wasser ablassen (siehe Checkliste unten), sonst Wasseraustritt/Spritzgefahr!

**🔴 Schritt 0 – Anlage drucklos machen & entleeren (VOR dem Öffnen):**
1. Heizung + Pumpen AUS (Hauptschalter), Strom für Heizstab-Sicherung AUS
2. Über Entleerungshahn (tiefster Punkt) Druck auf **0 bar** ablassen (Manometer prüfen!)
3. Wasser ablassen, bis Pegel **unter die Flanschöffnung** sinkt (bei oberem Flansch = Tank weitgehend entleeren; Auffangwanne bereitstellen)
4. Erst dann Flansch-Schrauben lösen

**Einbau-Schritte (nach Schritt 0):**
1. 8 Flansch-Schrauben kreuzweise lösen, Blindflansch entfernen, Fläche reinigen
2. **Neuen Dichtungsring** auflegen (alte immer erneuern!)
3. Heizstab mit **Teflonband** (5–8 Lagen) abdichten und einschrauben
4. **Heizstab muss mind. 30 cm im Wasser eintauchen** (Tauchtiefe vorher mit Meterstab messen – Foto `puffer-top-schraube-meterstab.jpg`!)
5. Flansch kreuzweise gleichmäßig festziehen (kein Verzug!)
6. **Wiederbefüllen & entlüften:** Füllhahn langsam öffnen, alle Entlüfter auf (Puffer oben, Heizkörper, Weiche) bis luftfrei
7. Kaltfülldruck **~1,0–1,5 bar** einstellen, Ausdehnungsgefäß-Vordruck prüfen (~0,5 bar darunter)
8. **Dichtheitsprüfung 24h:** Flansch beobachten, Manometer (Druckabfall = Leck), ggf. Lecksuchspray
9. **Erst jetzt Strom an Heizstab** (nie trocken laufen lassen!)
10. Sicherheitsventil-Test (Hebel anheben → Wasser muss kommen und Ventil wieder schließen)

> 💡 **Tipp:** Heizungsbauer (~100–200 €) beauftragen, wenn unsicher – inkl. Befüllpumpe, Ausdehnungsgefäß-Prüfung und professioneller Druckprüfung.

### **🔹 Phase 3: Elektroanschluss (1 Tag – Elektriker!)**
1. **FI-Schalter (30 mA, Typ A) installieren** (Pflicht in Deutschland!)
2. **3-poliger Leitungsschutzschalter (C16A oder C20A)** für den Heizstab-Stromkreis
3. **Kabel verlegen** (NYM-J 5×2,5 mm², 3-Phasig 400V – bei 4,5 kW reichen 3×1,5 mm² mit 16A, bei 6+ kW 5×2,5 mm²)
4. **Schütz (Kontaktor) einbauen:** Der Heizstab wird **nicht direkt** vom Shelly geschaltet, sondern über ein Schütz (25A). Der Shelly/OpenWB schaltet nur die Steuerspannung (230V) des Schützes.
5. **Heizstab anschließen** (3-Phasig an Schütz-Ausgang)
6. **Erdung prüfen** (Heizstab muss geerdet sein! PE-Anschluss)
7. **Strom einschalten & Funktionstest** (Schütz muss hörbar schalten)

### **🔹 Phase 4: Steuerung einrichten (2–4 Stunden)**
1. **Raspberry Pi vorbereiten:**
   - OpenWB-Image auf SD-Karte flashen ([Anleitung](https://openwb.de/main.php))
   - Raspberry Pi mit Netzwerk verbinden
2. **Modbus-Verbindung herstellen:**
   - USB-RS485-Adapter an Raspberry Pi anschließen
   - Adapter mit SUNGROW SG10RT verbinden (A→A, B→B, GND→GND)
3. **OpenWB konfigurieren:**
   - Wechselrichter: "SUNGROW (Modbus RTU)" auswählen
   - Register-Adressen eintragen (PV: `0x1000`, Hausverbrauch: `0x1002`)
   - Heizstab als "Verbraucher" hinzufügen (Shelly 1PM)
4. **Steuerungsregeln festlegen:**
   - Einschalten (bzw. Leistung erhöhen): PV-Überschuss > 500 W **UND** Puffertemp < 50°C
   - Ausschalten (bzw. Leistung reduzieren): PV-Überschuss < 200 W **ODER** Puffertemp > 60°C
   - Bei stufenlosem Heizstab (AC-THOR): Leistung = PV-Überschuss (0–100%)
5. **Temperatursensor anschließen (optional):**
   - DS18B20 an Raspberry Pi (1-Wire-Schnittstelle)
   - Sensor am Pufferspeicher anbringen

### **🔹 Phase 5: Test & Optimierung (1–2 Tage)**
- [ ] **Heizstab manuell testen** (über OpenWB/Shelly-App)
- [ ] **PV-Überschuss prüfen** (SUNGROW iSolarCloud oder OpenWB)
- [ ] **Temperaturverlauf beobachten** (Pufferspeicher sollte sich langsam erwärmen)
- [ ] **Schwellenwerte anpassen** (z. B. Überschuss-Schwelle auf 1,5 kW senken)

---

## 🎯 7. Nächste Schritte & Checkliste

### **📌 Sofort zu erledigen:**
- [ ] **Heizstab bestellen** ([My-PV ELWA, stufenlos 0–4,5 kW](https://www.my-pv.com/produkte/elwa-e/))
- [ ] **Elektriker für 3-Phasen-Anschluss kontaktieren** (Kosten: ~300–500 €)
- [ ] **Raspberry Pi & Zubehör bestellen** (falls OpenWB gewünscht)

### **📌 In den nächsten 2 Wochen:**
- [ ] **Hardware liefern lassen**
- [ ] **Elektriker-Termin vereinbaren**
- [ ] **OpenWB-Installation vorbereiten** ([Anleitung](https://openwb.de/main.php))

### **📌 Nach Lieferung:**
- [ ] **Heizstab einbauen** (Flansch öffnen, Heizstab einschrauben)
- [ ] **Elektroanschluss durch Elektriker durchführen lassen**
- [ ] **OpenWB/Shelly konfigurieren**

### **📌 Nach Inbetriebnahme:**
- [ ] **System 1 Woche testen**
- [ ] **Schwellenwerte optimieren** (PV-Überschuss, Temperatur)
- [ ] **Stromverbrauch & Einsparungen dokumentieren**

---

## 🔗 8. Wichtige Links & Ressourcen

### **8.1 Heizstab-Modelle**
- [My-PV ELWA (offizielle Website)](https://www.my-pv.com/produkte/elwa-e/)
- [Stiebel Eltron DHB (Datenblatt)](https://www.stiebel-eltron.de/de/produkte/waermepumpen/heizstaebe/dhb-e/)
- [AEG EWH (Datenblatt)](https://www.aeg-haustechnik.de/)

### **8.2 Steuerung & Automatisierung**
- [OpenWB (Open-Source Energiemanagement)](https://openwb.de/main.php)
- [OpenWB + SUNGROW Forum](https://github.com/openWB/core/issues?q=SUNGROW)
- [Shelly Geräte (Smart-Relais)](https://shelly.cloud/)
- [SUNGROW Modbus-Protocol (PDF)](https://www.sungrowpower.com/upload/files/2023/03/SG10RT%20Modbus%20Protocol.pdf)
- [SUNGROW iSolarCloud (API-Dokumentation)](https://www.sungrowpower.com/service/support/download/)

### **8.3 Anleitungen & Tutorials**
- [OpenWB Installationsanleitung](https://openwb.de/main.php)
- [Raspberry Pi + USB-RS485 einrichten](https://www.instructables.com/Connecting-RS485-Devices-to-Raspberry-Pi/)
- [DS18B20 Temperatursensor an Raspberry Pi](https://www.circuitbasics.com/raspberry-pi-ds18b20-temperature-sensor-tutorial/)
- [Modbus-Register auslesen (Modbus Poll)](https://www.modbustools.com/)

### **8.4 Foren & Communities**
- [Photovoltaik-Forum](https://www.photovoltaikforum.com/)
- [HaustechnikDialog](https://www.haustec.de/)
- [OpenWB Community (Discord)](https://discord.gg/openwb)
- [Shelly Community](https://community.shelly.cloud/)

---

## ⚠️ 9. Wichtige Sicherheitshinweise

### **9.1 Elektroinstallation**
- **❌ NIEMALS selbst an der Elektroinstallation arbeiten, wenn du keine Fachkenntnisse hast!**
- **✅ Immer einen Elektriker beauftragen für:**
  - FI-Schalter-Installation
  - Sicherungen setzen
  - 3-Phasen-Anschluss
  - Erdung prüfen

### **9.2 Heizstab-Einbau & Druck (KRITISCH!)**
- 🔴 **Puffer ist druckbeaufschlagt** (1,0–2,5 bar, max. lt. Typenschild meist 3 bar) – Flansch **nie einfach öffnen**, sonst Wasseraustritt/Spritzgefahr!
- 🔴 **Vor dem Öffnen:** Heizung+Pumpen AUS → Druck auf **0 bar** ablassen (Manometer) → Wasser ablassen bis Pegel **unter den oberen Flansch** (Tank randvoll!)
- ✅ Heizstab vollständig im Wasser (mind. 30 cm Tauchtiefe messen!)
- ✅ Neuer Dichtungsring, Flansch kreuzweise gleichmäßig anziehen
- ✅ Wiederbefüllen, entlüften, Kaltfülldruck 1,0–1,5 bar, Ausdehnungsgefäß-Vordruck prüfen
- ✅ **Erst nach Befüllen Strom an** (nie trocken betreiben!)
- ✅ Druck-/Dichtheitsprüfung 24h (Manometer konstant?), Sicherheitsventil-Test

### **9.3 Betrieb**
- **✅ Heizstab nur bei PV-Überschuss oder günstigem Stromtarif betreiben** (sonst hohe Stromkosten!)
- **✅ Pufferspeicher-Temperatur überwachen** (max. 60–70°C)
- **✅ Regelmäßig auf Undichtigkeiten prüfen**

---

## 📞 10. Kontakte & Unterstützung

### **10.1 Herstellersupport**
| **Hersteller**       | **Kontakt**                          | **Website** |
|---------------------|--------------------------------------|-------------|
| My-PV               | support@my-pv.com                    | [my-pv.com](https://www.my-pv.com/) |
| Stiebel Eltron      | service@stiebel-eltron.de             | [stiebel-eltron.de](https://www.stiebel-eltron.de/) |
| SUNGROW             | service@sungrowpower.com              | [sungrowpower.com](https://www.sungrowpower.com/) |
| OpenWB              | support@openwb.de                    | [openwb.de](https://openwb.de/) |

### **10.2 Lokale Handwerker**
- **Elektriker:** [Elektriker in deiner Nähe suchen](https://www.elektriker-finden.de/)
- **Heizungsbauer:** [Heizungsbauer in deiner Nähe suchen](https://www.heizungsbauer-finden.de/)

---

## 🎉 11. Fazit & Empfehlung

### **✅ Deine Anlage ist perfekt für einen Heizstab vorbereitet!**
- **Freier 2"-Flansch** auf dem Pufferspeicher → **Einbau ohne Nachrüstung möglich**
- **SUNGROW SG10RT** mit Modbus → **Optimale PV-Überschusssteuerung**
- **ETA SH 20** → **Kompatibel mit externen Wärmequellen**

### **🥇 Beste Lösung für dich:**
| **Komponente**       | **Empfehlung**               | **Kosten (Material)** | **Nutzen** |
|----------------------|------------------------------|------------|------------|
| **Heizstab**         | My-PV ELWA (stufenlos 0–4,5 kW) | ~450 €     | ⭐⭐⭐⭐⭐   |
| **Steuerung**        | OpenWB + Modbus + Schütz      | ~220 €     | ⭐⭐⭐⭐⭐   |
| **Einbau**           | Selbst (Flansch) + Elektriker | 0 € / ~300–500 € | ⭐⭐⭐⭐⭐   |
| **Gesamt (Selbsteinbau)** |                      | **~820 €** | **600–900 €/Jahr Einsparung** |
| **Gesamt (Fremdeinbau)**  |                      | **~1220–1520 €** |                       |

### **📌 Handlungsempfehlung:**
1. **JETZT:** Heizstab + Hardware bestellen
2. **NÄCHSTE WOCHE:** Elektriker-Termin vereinbaren
3. **IN 2 WOCHEN:** Einbau & Inbetriebnahme
4. **LANGRISTIG:** System optimieren & erweitern (z. B. Batterie)

---