# 🏠 Heizstab-Projekt für 2000L-Pufferspeicher

**Ziel:** Elektrischer Heizstab zur **Frostschutz-Sicherung während Urlaubsabwesenheit** und/oder **Nutzung von PV-Überschuss** für die Heizungsunterstützung.

**Aktuelles Setup:**
- ETA SH 20 Holzheizung (Baujahr ~2012)
- 2 × 1000 Liter Pufferspeicher (2000L Gesamt)
- Solarthermie
- SUNGROW SG10RT PV-Wechselrichter (10 kW)
- **✅ Freier 2"-Flansch auf linkem Tank vorhanden!** (keine Nachrüstung nötig)

---

## 📚 Dokumente

| **Dokument** | **Beschreibung** | **Ziel** |
|--------------|----------------|----------|
| [📋 heizstab-projekt-zusammenfassung.md](./heizstab-projekt-zusammenfassung.md) | **PV-integrierte Lösung** mit OpenWB, Modbus und SUNGROW SG10RT | Maximale PV-Überschussnutzung, Smart-Home, Automatisierung |
| [📋 heizstab-variante-a-zeitschaltuhr.md](./heizstab-variante-a-zeitschaltuhr.md) | **Minimal A: Zeitschaltuhr** – Heizstab heizt nur zu festen Zeiten | Günstigster Betrieb bei langen Urlauben (3+ Wochen) |
| [📋 heizstab-variante-b-ultra-minimal.md](./heizstab-variante-b-ultra-minimal.md) | **Minimal B: Ultra-Minimal** – nur Heizstab + Thermostat (24/7) | Einfachste Lösung für kurze Urlaube (1–3 Wochen) |

---

## ⚖️ Direkte Gegenüberstellung

| **Kriterium** | **PV-integriert (OpenWB)** | **Minimal A: Zeitschaltuhr** | **Minimal B: Ultra-Minimal** |
|---------------|---------------------------|-------------------------------|-------------------------------|
| **💰 Kosten (Selbsteinbau)** | ~820 € | ~520 € | **~465 €** |
| **💰 Kosten (mit Elektriker)** | ~1220–1520 € | ~820–1120 € | **~765–1065 €** |
| **⚡ PV-Nutzung** | ✅✅✅✅✅ 100% Überschuss, stufenlos | ❌ | ❌ |
| **📡 Steuerung** | Vollautomatisch (OpenWB+Modbus) | Hutschienen-Zeitschaltuhr (feste Zeiten) | **Nur Thermostat (24/7, auto)** |
| **🔌 Aufwand** | ⭐⭐⭐ (Raspberry Pi nötig) | ⭐ (sehr einfach) | ⭐ (am einfachsten!) |
| **🌍 Fernsteuerung** | ✅ App/Web | ❌ | ❌ |
| **🔧 Erweiterbarkeit** | ✅✅✅✅✅ Batterie, Wallbox... | ⚠️ Heizstab tauschen für PV | ⚠️ Heizstab tauschen für PV |
| **🛡️ Sicherheit** | ✅✅✅✅✅ FI+Thermostat+Schütz | ✅✅✅✅ FI+Thermostat | ✅✅✅ FI+Thermostat+**STB Pflicht!** |
| **📉 Stromkosten (Urlaub, 2 Wo)** | ~0–38 € | ~50 € | **~30–40 €** (bei Thermostat 20°C) |
| **📉 Stromkosten (dauerhaft/Monat)** | ~0 € | ~108 € | ~80–250 € (je nach Außentemp) |
| **🎯 Hauptzweck** | PV-Nutzung + Frostschutz | Frostschutz (kurze Urlaube) | **Frostschutz (einfachst, konstante Temp)** |
| **🔥 Heizstab** | My-PV ELWA/AC-THOR (stufenlos) | Stiebel DHB/AEG EWH 3 kW | **Stiebel DHB/AEG EWH 3 kW mit STB** |
| **⚙️ Geräte nötig** | Pi + RS485 + Schütz + Shelly + Sensor | Zeitschaltuhr 16A (Hutschiene) | **Nur Heizstab + FI/LS** |

---

## 🎯 Welche Lösung passt zu dir?

### **✅ Wähle die PV-integrierte Lösung (OpenWB), wenn du...**
- **PV-Überschuss nutzen** willst (bis zu **600–900 €/Jahr Einsparung**)
- **vollautomatische Steuerung** möchtest (kein manuelles Einstellen nötig)
- **später erweitern** willst (z. B. Batterie, Wallbox, Wärmepumpe)
- **Fernsteuerung** brauchst (z. B. per App)
- **technikaffin** bist oder Lust auf ein kleines Projekt hast

### **✅ Wähle die minimalistische Lösung, wenn du...**
- **nur Frostschutz während Urlaubsabwesenheit** brauchst
- **keine PV-Nutzung** benötigst
- **keine Lust auf Smart-Home oder komplexe Steuerung** hast

**Variante A (Zeitschaltuhr):** Für längere Urlaube (3+ Wochen) – spart Strom durch feste Heizzeiten (z. B. nur 4h/Tag).

**Variante B (Ultra-Minimal, nur Thermostat):** Für kurze Urlaube (1–3 Wochen) – denkbar einfach, konstante Temperatur, Thermostat auf **20°C** stellen. Kostet bei 2 Wochen nur ~30–40 € Strom.

Beide Varianten sind **später erweiterbar** (Heizstab gegen stufenlosen My-PV ELWA tauschen für PV-Nutzung).

---

## 📌 Schnellentscheidung

| **Anforderung** | **Empfohlene Lösung** | **Kosten (Material)** | **Aufwand** | **PV-Nutzung** |
|-----------------|----------------------|------------|------------|----------------|
| **Maximale PV-Nutzung + Automatisierung** | [PV-integriert (OpenWB)](./heizstab-projekt-zusammenfassung.md) | ~820 € (Selbst) / ~1220–1520 € (Elektriker) | ⭐⭐⭐ | ✅✅✅✅✅ |
| **Frostschutz 1–3 Wochen, einfachst & konstant** | [Minimal B: Ultra-Minimal](./heizstab-variante-b-ultra-minimal.md) | **~465 €** (Selbst) / ~765–1065 € (Elektriker) | ⭐ | ❌ |
| **Frostschutz 3+ Wochen, günstiger im Betrieb** | [Minimal A: Zeitschaltuhr](./heizstab-variante-a-zeitschaltuhr.md) | ~520 € (Selbst) / ~820–1120 € (Elektriker) | ⭐ | ❌ |
| **Später erweiterbar (PV-Nutzung nachrüsten)** | Minimal mit **My-PV ELWA** (stufenlos) starten | – | – | ⚠️→✅ |

---

## 🚀 Nächste Schritte

### **1. Lösung auswählen**
- [ ] **PV-integriert?** → [heizstab-projekt-zusammenfassung.md](./heizstab-projekt-zusammenfassung.md)
- [ ] **Minimal A (Zeitschaltuhr)?** → [heizstab-variante-a-zeitschaltuhr.md](./heizstab-variante-a-zeitschaltuhr.md)
- [ ] **Minimal B (Ultra-Minimal)?** → [heizstab-variante-b-ultra-minimal.md](./heizstab-variante-b-ultra-minimal.md)

### **2. Komponenten bestellen**
- **PV-integriert:** My-PV ELWA (stufenlos) + Raspberry Pi + USB-RS485 + **Schütz 25A** + Shelly 1PM (nur für Schütz-Ansteuerung, max. 16A!)
- **Minimal A (Zeitschaltuhr):** Heizstab 3 kW **mit Thermostat+STB** + **Hutschienen-Zeitschaltuhr 16A** (Theben TR 610 – keine 10A-Steckdosen-Uhr!)
- **Minimal B (Ultra-Minimal):** Nur Heizstab 3 kW **mit Thermostat + STB** (Stiebel DHB/AEG EWH) – **keine Zeitschaltuhr nötig!**

### **3. Handwerker kontaktieren**
- **Elektriker** (für FI-Schalter, Sicherung, Kabel) → **~200–400 €**
- **Heizungsbauer** (falls Flansch-Einbau unsicher ist) → **~100–200 €**

### **4. Einbau & Inbetriebnahme**
- **Selbsteinbau möglich** (bei minimalistischer Lösung einfacher)
- **Fremdeinbau empfohlen** (bei Elektroanschluss)

> 🔴 **WICHTIG – Druck am Puffer:** Dein Pufferspeicher ist eine **geschlossene, druckbeaufschlagte Anlage** (~1,0–2,5 bar). Der Flansch sitzt **ganz oben** – der Tank ist randvoll mit Wasser. **Vor dem Öffnen des Flansches unbedingt:** Heizung+Pumpen AUS → Druck auf **0 bar** ablassen (Manometer) → Wasser ablassen, bis Pegel **unter dem Flansch** → erst dann Schrauben lösen! Sonst Wasseraustritt/Spritzgefahr. Details siehe Phase 2 in den Detaildokumenten. Erst nach Wiederbefüllen (1,0–1,5 bar) Strom an den Heizstab – nie trocken betreiben!

---

## 🔗 Wichtige Links

| **Link** | **Beschreibung** |
|----------|----------------|
| [My-PV ELWA (Heizstab)](https://www.my-pv.com/produkte/elwa-e/) | Beste Wahl für PV-Überschussnutzung |
| [OpenWB (Energiemanagement)](https://openwb.de/main.php) | Open-Source-Lösung für PV-Integration |
| [SUNGROW SG10RT Modbus-Protocol](https://www.sungrowpower.com/upload/files/2023/03/SG10RT%20Modbus%20Protocol.pdf) | Technische Daten für Steuerung |
| [Theben TR 610 (Hutschienen-Uhr 16A)](https://www.amazon.de/) | Sichere Zeitschaltuhr für 3 kW Heizstab (im Sicherungskasten) |
| Stiebel Eltron DHB 3 kW | Heizstab **mit integriertem Thermostat** |

---

## ❓ Häufige Fragen

### **❔ Welche Lösung ist die beste für mich?**
→ **PV-integriert**, wenn du PV-Überschuss nutzen willst. **Minimalistisch**, wenn du nur Frostschutz brauchst.

### **❔ Kann ich später von minimalistisch auf PV-integriert umrüsten?**
→ **✅ Ja!** Die minimalistische Lösung ist **erweiterbar**. Du kannst später OpenWB + Modbus nachrüsten.

### **❔ Brauche ich einen Elektriker?**
→ **✅ Ja!** Für den **FI-Schalter, Sicherung und Kabelanschluss** ist ein Elektriker **Pflicht** (Sicherheit!).

### **❔ Reicht 3 kW für Frostschutz?**
→ **✅ Ja!** 3 kW reichen aus, um einen **2000L-Pufferspeicher auf 10–15°C** zu halten (Frostschutz).

### **❔ Wie viel Strom verbraucht der Heizstab?**
- **Minimalistisch:** ~12 kWh/Tag (3 kW × 4 h) → **~3,60 €/Tag** (bei 0,30 €/kWh)
- **PV-integriert:** **~0 €** (nur PV-Überschuss, stufenlos geregelt)

### **❔ Warum kein Schütz bei den minimalistischen Lösungen?**
→ Bei **3 kW / 230V (1-phasig, ~13A)** schaltet LS-Schalter bzw. Zeitschaltuhr den Heizstab direkt (16A ausreichend). Bei **>3,6 kW oder 3-phasig** brauchst du zwingend ein **Schütz** (siehe PV-integrierte Lösung).

### **❔ Was ist der Unterschied zwischen Minimal A (Zeitschaltuhr) und Minimal B (Ultra-Minimal)?**
→ **A:** Heizstab heizt nur zu festen Zeiten (z. B. 4h/Tag) – günstiger bei langen Urlauben, Puffer kühlt dazwischen aus.
**B:** Heizstab läuft 24/7, schaltet aber per Thermostat ab (z. B. bei 20°C Puffer) – einfachste Lösung, konstante Temperatur, bei 1–3 Wochen Urlaub ähnlich günstig (~30–40 € Strom). **Wichtig:** Thermostat auf **20–25°C** stellen, nicht höher!
