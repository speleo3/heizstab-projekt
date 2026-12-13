# 📋 Heizstab-Projekt: Variante A – mit Zeitschaltuhr
**Ziel:** Heizstab heizt nur zu **festen Zeiten** (z. B. 4h/Tag) – günstiger im Betrieb bei längeren Urlauben
**Standort:** Einfamilienhaus mit ETA SH 20 Holzheizung, 2000L-Pufferspeicher, SUNGROW SG10RT PV-Anlage

> 🔀 Alternative: [Variante B – Ultra-Minimal (nur Thermostat, 24/7)](./heizstab-variante-b-ultra-minimal.md) | Übersicht: [README.md](./README.md) | PV-Lösung: [heizstab-projekt-zusammenfassung.md](./heizstab-projekt-zusammenfassung.md)

---

## 🎯 Warum diese Lösung?
✅ **Keine IT, keine Smart-Home-Integration nötig**
✅ **Geringe Kosten** – ~520 € (inkl. Heizstab + Zeitschaltuhr)
✅ **Günstigster Betrieb bei langen Urlauben** – Heizstab läuft nur z. B. 4h/Tag statt 24/7
✅ **Sicher** – FI-Schalter + integrierter Thermostat schützen vor Überhitzung
✅ **Perfekt für Frostschutz** während Urlaubsabwesenheit

⚠️ **Nachteile:**
- Keine PV-Überschussnutzung
- Manuelle Zeiteinstellung nötig (Uhr programmieren)
- Keine Fernsteuerung
- Puffer kühlt zwischen den Heizzeiten aus

---

## 📌 1. Komponenten & Kosten

### 1.1 **Benötigte Hardware**
| **Komponente**               | **Empfohlenes Modell**                          | **Preis** | **Funktion** | **Hinweis** |
|------------------------------|-----------------------------------------------|-----------|--------------|-------------|
| **Heizstab**                 | **Heizstab mit integriertem Thermostat + STB** (z. B. Stiebel Eltron DHB 3 kW, AEG EWH 3 kW) oder My-PV ELWA | 300–400 € | Heizung des Pufferspeichers + Temperaturschutz eingebaut | [My-PV](https://www.my-pv.com/) |
| **Zeitschaltuhr**            | **Hutschienen-Zeitschaltuhr 16A** (z. B. Theben TR 610, ABB AT1-R) – **keine** Steckdosen-Zeitschaltuhr (oft nur 10A)! | 30–50 € | Schaltet Heizstab zu festen Zeiten (im Sicherungskasten) | [Amazon](https://www.amazon.de/) |
| **FI-Schalter (30 mA, Typ A)** | Pflicht in Deutschland! | 50–100 € | Schutz vor Stromschlag | Baumarkt |
| **Leitungsschutzschalter (C16A, 1-polig)** | Für 3 kW Heizstab (1-phasig 230V) | 10–20 € | Überlastungsschutz | Baumarkt |
| **Kabel (NYM-J 3×1,5 mm²)** | 3-adrig, 1,5 mm², 5–10 m | 20–50 € | Stromanschluss | Baumarkt |
| **Dichtungsmaterial**         | Teflonband + Dichtungsring (für 2"-Gewinde) | 10–20 € | Abdichtung am Flansch | Baumarkt |

> ⚠️ **Wichtig:** Viele günstige Steckdosen-Zeitschaltuhren (z. B. einfache Brennenstuhl-Modelle) sind nur für **10 A (2300 W)** zugelassen. Ein 3-kW-Heizstab zieht **~13 A** – das überlastet die Uhr! Lösung: **Hutschienen-Zeitschaltuhr (16A)** im Sicherungskasten.

### 1.2 **Gesamtkosten**
| **Variante** | **Kosten (Selbsteinbau)** | **Kosten (Fremdeinbau)** |
|--------------|---------------------------|--------------------------|
| **Nur Material** | **~520 €** | **~520 €** |
| **+ Elektriker** | – | **+200–400 €** |
| **+ Heizungsbauer** | – | **+100–200 €** |
| **Gesamt** | **~520 €** | **~820–1120 €** |

---

## 🔍 2. Analyse: Passt das zu deiner Anlage?

### 2.1 **✅ Dein Pufferspeicher ist perfekt vorbereitet!**
- **Freier 2"-Flansch** auf dem linken Tank (1000L) ✅ (siehe Fotos in `./photos/`)
- **Flanschgröße:** ~50–60 mm Innendurchmesser (Standard für Heizstäbe) ✅
- **Position:** Zentrisch oben → optimale Wärmeverteilung ✅
- **Material:** Edelstahl → rostfrei und langlebig ✅

**👉 Fazit:** *Der Heizstab kann **direkt in den bestehenden Flansch** eingebaut werden – **keine Nachrüstung nötig!**

### 2.2 **✅ Deine ETA SH 20 ist kompatibel**
- Unterstützt externe Wärmequellen ✅
- Kein Konflikt mit Holzheizung ✅
- Kann parallel zum Heizstab betrieben werden ✅

---

## 🔥 3. Empfohlene Heizstab-Modelle

| **Modell** | **Leistung** | **Anschluss** | **Preis** | **Empfehlung** | **Hinweise** |
|------------|--------------|--------------|-----------|----------------|--------------|
| **Stiebel Eltron DHB 3 kW** (mit integriertem Thermostat + STB) | 3 kW | 2" (G2) | ~400 € | ⭐⭐⭐⭐⭐ | **Beste Wahl:** Thermostat + STB schon eingebaut |
| **AEG EWH 3 kW** (mit Thermostat + STB) | 3 kW | 2" (G2) | ~300 € | ⭐⭐⭐⭐ | Günstig, Thermostat integriert |
| **My-PV ELWA** (stufenlos 0–4,5 kW) | 0–4,5 kW | 1,5"–2" | ~450 € | ⭐⭐⭐⭐ | Teurer, aber stufenlos regelbar (für spätere PV-Nutzung ideal) |

**💡 Warum 3 kW?**
✅ **Reicht für Frostschutz** (2000L Pufferspeicher auf 10–15°C halten)
✅ **1-phasiger Anschluss möglich** (230V, ~13A – reicht für 16A-Sicherung)
✅ **Geringere Stromkosten** als 6–9 kW Modelle
✅ **Einfacherer Elektroanschluss** (kein 400V-Drehstrom nötig)

> 💡 **Tipp:** Wähle einen Heizstab mit **integriertem einstellbarem Thermostat** (meist 30–80°C) + **STB**. Dann brauchst du kein externes Thermostat extra zu kaufen und zu verkabeln!

---

## ⚙️ 4. Funktionsweise

### 4.1 **Grundprinzip**
```
Stromnetz (230V, L/N/PE)
   │
   ▼
FI-Schalter (30 mA, Typ A)
   │
   ▼
LS-Schalter (C16A, 1-polig)
   │
   ▼
Zeitschaltuhr (Hutschiene, 16A) ────┐
                                     ▼
                          Heizstab mit integriertem Thermostat
                          (schaltet intern bei Solltemperatur ab)
```

### 4.2 **Ablauf**
1. **Zeitschaltuhr schaltet Heizstab zu festen Zeiten ein** (z. B. 8:00–10:00 und 16:00–18:00).
2. **Thermostat misst Pufferspeicher-Temperatur** und schaltet Heizstab **ab, wenn die Zieltemperatur erreicht ist** (z. B. 50°C).
3. **FI-Schalter und LS-Schalter schützen** vor Stromschlag und Überlastung.

### 4.3 **Beispiel-Szenario (Frostschutz im Urlaub)**
| **Zeit** | **Heizstab** | **Pufferspeicher-Temperatur** | **Stromverbrauch** | **Kosten (0,30 €/kWh)** |
|----------|--------------|-------------------------------|--------------------|--------------------------|
| 8:00–10:00 | **EIN** | 10°C → 30°C | 3 kW × 2 h = 6 kWh | **1,80 €** |
| 10:00–16:00 | **AUS** | 30°C → 25°C (Abkühlung) | 0 kWh | **0 €** |
| 16:00–18:00 | **EIN** | 25°C → 40°C | 3 kW × 2 h = 6 kWh | **1,80 €** |
| 18:00–8:00 | **AUS** | 40°C → 30°C (langsame Abkühlung) | 0 kWh | **0 €** |

**👉 Tagesverbrauch:** **12 kWh** (Kosten: **~3,60 €/Tag**)

---

## 📌 5. Schritt-für-Schritt-Einbauplan

---

### **🔹 Phase 1: Vorbereitung (1 Woche)**
- [ ] **Heizstab mit integriertem Thermostat + STB bestellen** (z. B. Stiebel Eltron DHB 3 kW oder AEG EWH 3 kW)
- [ ] **Hutschienen-Zeitschaltuhr (16A) bestellen** (z. B. Theben TR 610, ABB AT1-R) – **für den Sicherungskasten!**
- [ ] **Elektriker kontaktieren** (für FI-Schalter, LS-Schalter, Zeitschaltuhr-Einbau, Kabel)
- [ ] **FI-Schalter (30 mA, Typ A) und LS-Schalter (C16A, 1-polig) besorgen**
- [ ] **Kabel (NYM-J 3×1,5 mm², 5–10 m) besorgen**

---

### **🔹 Phase 2: Heizstab einbauen (1 Tag)**
**📸 Dein Pufferspeicher hat einen freien 2"-Flansch – perfekt für den Heizstab!**

> ⚠️ **WICHTIG – SICHERHEIT:** Dein Pufferspeicher ist eine **geschlossene, druckbeaufschlagte Anlage** (Betriebsdruck typisch **1,0–2,5 bar**, max. lt. Typenschild meist 3 bar, Sicherheitsventil 3 bar). Der Flansch sitzt **ganz oben** – der Tank ist also **randvoll mit Wasser**. **Den Flansch NIEMALS einfach öffnen**, sonst läuft Wasser aus und es besteht Verletzungs-/Sachschaden-Gefahr!

#### **🔴 Schritt 0: Anlage sicher drucklos machen & entleeren (VOR dem Öffnen!)**
1. **Heizung ausschalten** (ETA SH 20 aus, alle Pumpen aus – am besten Hauptschalter Heizung AUS)
2. **Strom für Pufferspeicher-Heizstab** abdrehen (Sicherung raus)
3. **Druck ablassen:** Am Manometer prüfen, dann über **Entleerungshahn am tiefsten Punkt** (oder Ausdehnungsgefäß-Ablass) das System auf **0 bar** bringen (Manometer = 0,0 bar)
4. **Wasser ablassen bis unter den Flansch:** Da der Flansch **oben** sitzt, musst du den betroffenen 1000L-Tank **weitgehend entleeren** (Wasserstand sichtbar unter Flanschkante). Auffangwanne/Eimer bereithalten!
   - 💡 **Tipp:** Alternativ nur Druck ablassen (0 bar) und dann **schnell** arbeiten: Flansch öffnen, Heizstab rein, sofort wieder zu – Wasserverlust mit Eimer auffangen (Methode für erfahrene Handwerker)
5. **Restdruck kontrollieren:** Flanschschrauben nur lösen, wenn wirklich **kein Druck** mehr anliegt und Wasserpegel unter Flansch

#### **Benötigte Werkzeuge & Material:**
- Maulschlüssel (für die 8 Flansch-Schrauben)
- Teflonband (Gewindedichtung 2") oder Hanf + Dichtpaste
- **Neuer Dichtungsring** für den Flansch (alte ist platt – immer erneuern!)
- Auffangwanne / Eimer (mind. 20 L)
- Taschenlampe (um Wasserpegel im Tank zu sehen)

#### **Schritte (erst nach Schritt 0!):**
1. **Flansch-Schrauben lösen** (8 Schrauben, kreuzweise, gleichmäßig – letzter Rest Wasser auffangen)
2. Alten Blindflansch/Dichtung entfernen, Flanschfläche reinigen
3. **Dichtungsring erneuern** (muss neu sein!)
4. **Heizstab einschrauben:**
   - Gewinde mit **Teflonband** (5–8 Lagen, im Uhrzeigersinn) abdichten
   - Heizstab so einschrauben, dass er **vollständig im Wasser eintaucht** (mind. 30 cm – sonst Trockenlauf → Durchbrennen!)
   - Eintauchtiefe vorher messen (Meterstab durch Flanschloch stecken – siehe Foto `photos/puffer-top-schraube-meterstab.jpg`)
5. **Flansch wieder aufsetzen und festziehen:** Schrauben **kreuzweise gleichmäßig** anziehen (kein Verzug – sonst undicht!)
6. **Wiederbefüllen:** Über Füllhahn langsam Wasser einfüllen, **alle Entlüfter öffnen** (oben am Puffer, an Heizkörpern, an der Weiche), bis luftfrei Wasser kommt
7. **Druck auf Betriebsdruck bringen:** Kaltwasser auf **~1,0–1,5 bar** einstellen (Manometer), Ausdehnungsgefäß-Vordruck prüfen (sollte ~0,5 bar unter Kaltfülldruck sein)
8. **Dichtheitsprüfung:** Flansch 24h beobachten, Manometer kontrollieren (Druck darf nicht abfallen), mit Lecksuchspray oder Seifenwasser prüfen
9. **Erst JETZT Strom an den Heizstab** (nie trocken betreiben!)
10. Sicherheitsventil-Test (Hebel kurz anheben – muss Wasser austreten und wieder schließen)

**💰 Kosten für Heizungsbauer (falls nötig):** **~100–200 €** – lohnt sich, wenn du unsicher bist: Der Fachmann hat Befüllpumpe, prüft Ausdehnungsgefäß und macht die Druckprüfung professionell.

---

### **🔹 Phase 3: Elektroanschluss (1 Tag – Elektriker!)**
⚠️ **WICHTIG: Falls du keine Elektro-Erfahrung hast, MUSS ein Elektriker den Anschluss durchführen!**

#### **Benötigte Materialien:**
| **Komponente** | **Details** | **Kosten** |
|----------------|-------------|------------|
| FI-Schalter (30 mA, Typ A) | Pflicht in Deutschland! | 50–100 € |
| LS-Schalter (C16A, 1-polig, C-Charakteristik) | Für 3 kW Heizstab | 10–20 € |
| Hutschienen-Zeitschaltuhr (16A) | z. B. Theben TR 610 | 30–50 € |
| Kabel (NYM-J 3×1,5 mm²) | 3-adrig, 1,5 mm², 5–10 m (für 3 kW/1-phasig ausreichend) | 20–50 € |

#### **Schaltplan (im Sicherungskasten):**
```
Stromnetz (230V)
   │
   ▼
FI-Schalter (30 mA, Typ A)
   │
   ▼
LS-Schalter (C16A, 1-polig) ─── Zeitschaltuhr (Hutschiene, 16A) ─── Kabel zum Heizstab
                                                                        │
                                                                        ▼
                                                              Heizstab (3 kW, 230V)
                                                              mit integriertem Thermostat
                                                              (schaltet intern bei Solltemp ab)
```

#### **Schritte für den Elektriker:**
1. **FI-Schalter (30 mA, Typ A)** im Sicherungskasten installieren
2. **LS-Schalter (C16A)** für den Heizstab-Stromkreis setzen
3. **Hutschienen-Zeitschaltuhr (16A)** auf die Hutschiene klicken und verdrahten (nach LS-Schalter)
4. **Kabel verlegen** (NYM-J 3×1,5 mm² vom Sicherungskasten zum Pufferspeicher)
5. **Heizstab anschließen** (L an Zeitschaltuhr-Ausgang, N und PE direkt an Klemmen)
6. **Erdung prüfen** (PE muss am Heizstabgehäuse angeschlossen sein!)
7. **Funktionstest:** Zeitschaltuhr auf "Hand-EIN" stellen, Heizstab sollte heizen
8. **Thermostat-Test:** Bei erreichter Solltemperatur muss der Heizstab intern abschalten

**💰 Kosten für Elektriker:** **~200–400 €**

---

### **🔹 Phase 4: Zeitschaltuhr & Heizstab-Thermostat einstellen (30 Min)**

#### **Zeitschaltuhr (Hutschiene, z. B. Theben TR 610)**
1. **Uhrzeit einstellen** (aktuelle Zeit)
2. **Schaltzeiten programmieren:**
   - **Frostschutz-Modus (Urlaub):**
     - **EIN:** 8:00 Uhr / **AUS:** 10:00 Uhr
     - **EIN:** 16:00 Uhr / **AUS:** 18:00 Uhr
   - **Alternative (länger geheizt):**
     - **EIN:** 6:00 Uhr / **AUS:** 22:00 Uhr
3. **Modus wählen:** Wochentage oder täglich

#### **Heizstab-Thermostat (integriert im Heizstab)**
1. **Drehregler am Heizstab** auf gewünschte Temperatur stellen:
   - **Frostschutz-Urlaub:** **~30–40°C** (reicht, um Puffer auf 15–20°C zu halten)
   - **Max. Sicherheit:** nicht über **60–70°C** stellen (STB greift meist bei ~80–95°C)
2. **Test:** Heizstab einschalten (Zeitschaltuhr auf Hand), Temperatur am Puffer messen – bei Erreichen der eingestellten Temperatur muss der Heizstab hörbar abschalten.

---

### **🔹 Phase 5: Test & Inbetriebnahme (1 Tag)**
- [ ] **Strom einschalten** (FI-Schalter + LS-Schalter)
- [ ] **Zeitschaltuhr testen:** Heizstab geht zur eingestellten Zeit **EIN**, nach Ablauf **AUS**
- [ ] **Thermostat testen:** Bei Erreichen der Solltemperatur schaltet der Heizstab ab (Infrarot-Thermometer)
- [ ] **Dichtheit/Druck prüfen:** Nach 24h Manometer kontrollieren (darf nicht abfallen), Flansch trocken?

---

## 💰 6. Kostenübersicht im Detail

### 6.1 **Investitionskosten**
| **Posten** | **Selbsteinbau** | **Fremdeinbau** | **Hinweise** |
|------------|------------------|-----------------|--------------|
| Heizstab 3 kW mit Thermostat+STB (Stiebel DHB / AEG EWH) | 350 € | 350 € | Thermostat inklusive |
| Hutschienen-Zeitschaltuhr 16A (Theben/ABB) | 40 € | 40 € | **Nicht** Steckdosen-Uhr (10A)! |
| FI-Schalter (30 mA, Typ A) | 70 € | 70 € | Pflicht! |
| LS-Schalter (C16A, 1-polig) | 15 € | 15 € | |
| Kabel (NYM-J 3×1,5 mm²) | 30 € | 30 € | 5–10 m |
| Dichtungsmaterial | 15 € | 15 € | Teflonband + Dichtungsring |
| **Elektriker (Anschluss)** | – | **200–400 €** | |
| **Heizungsbauer (Flansch)** | – | **100–200 €** | Falls unsicher |
| **Gesamt** | **~520 €** | **~820–1120 €** | |

### 6.2 **Betriebskosten (Beispielrechnung, 0,30 €/kWh)**
| **Szenario** | **Stromverbrauch** | **Kosten** | **Hinweise** |
|--------------|--------------------|------------|--------------|
| Frostschutz (4 h/Tag) | 12 kWh/Tag | **3,60 €/Tag** | 3 kW × 4 h |
| 2 Wochen Urlaub | 168 kWh | **50,40 €** | 12 kWh × 14 Tage |
| 1 Monat | 360 kWh | **108 €** | 12 kWh × 30 Tage |

**📌 Vergleich:** [Variante B (Ultra-Minimal)](./heizstab-variante-b-ultra-minimal.md) kostet bei 2 Wochen ~30–40 € Strom (konstante 20°C), [PV-Lösung (OpenWB)](./heizstab-projekt-zusammenfassung.md) ~0 € (nur PV-Überschuss).

---

## 🎯 7. Wann ist diese Lösung sinnvoll?

### ✅ **Perfekt für dich, wenn:**
- Du **3+ Wochen Urlaub** planst (günstiger als 24/7-Betrieb)
- Du **nur Frostschutz** brauchst, keine PV-Nutzung
- Du **keine Lust auf Smart-Home** hast
- Du **manuell feste Heizzeiten** einstellen willst

### ❌ **Nicht sinnvoll, wenn:**
- Du **nur 1–3 Wochen weg bist** → nimm [Variante B](./heizstab-variante-b-ultra-minimal.md) (einfacher, ähnlich günstig)
- Du **PV-Überschuss nutzen** willst → [OpenWB-Lösung](./heizstab-projekt-zusammenfassung.md)
- Du **Fernsteuerung** brauchst

---

## ❓ 8. Häufige Fragen

### ❔ **Kann ich den Heizstab auch ohne Thermostat betreiben?**
⚠️ **Nein!** Ohne Thermostat läuft der Heizstab dauerhaft (nur durch die Uhr begrenzt) und kann den Puffer überhitzen (Dampf/Druckanstieg). **Thermostat ist Pflicht** – am besten Heizstab mit integriertem Thermostat wählen.

### ❔ **Reicht 3 kW für Frostschutz?**
✅ **Ja!** 2000L Pufferspeicher verliert bei 10°C Außentemperatur ca. 0,5–1 kW pro 10°C ΔT. Ein 3-kW-Heizstab hält den Puffer auf 10–15°C.

### ❔ **Kann ich die Zeitschaltuhr später durch eine PV-Steuerung ersetzen?**
✅ **Ja!** Später auf OpenWB/Shelly umrüsten (~200–500 €). Oder gleich **My-PV ELWA** (stufenlos) als Heizstab wählen – dann ist ein späterer PV-Umbau einfacher.

### ❔ **Brauche ich einen 3-Phasen-Anschluss?**
❌ **Nein!** 3 kW geht 1-phasig (230V, ~13A). Ab 4,5 kW wäre 400V-Drehstrom nötig.

### ❔ **Was passiert bei Stromausfall?**
Heizstab schaltet aus. Bei Ausfall >24–48h kann der Puffer auskühlen → Lösung: Notstromaggregat, Batteriespeicher oder Nachbar informieren (Holzheizung manuell).

### ❔ **Kann ich den Heizstab manuell einschalten?**
✅ Ja – Zeitschaltuhr auf "Dauer-EIN" stellen oder separaten Schalter einbauen lassen.

### ❔ **Welche Temperatur am Thermostat einstellen?**
| **Zweck** | **Sollwert** | **Hinweis** |
|-----------|-------------|-------------|
| Frostschutz Urlaub | 30–40°C | Puffer bleibt bei 15–20°C |
| Nie höher als | 60–70°C | STB schützt sowieso (~95°C) |

### ❔ **Parallel zur Holzheizung betreiben?**
✅ Ja, ETA SH 20 unterstützt externe Wärmequellen. Heizstab idealerweise nur laufen lassen, wenn Kessel aus (z. B. nachts per Zeitschaltuhr).

### ❔ **Wie lange hält der Heizstab?**
✅ 10–15 Jahre. Jährlich Kalk prüfen, alle 2–3 Jahre mit Zitronensäure entkalken.

---

## 🔗 9. Wichtige Links & Bestellmöglichkeiten

| **Komponente** | **Modell** | **Preis** | **Link** |
|----------------|-----------|-----------|----------|
| Heizstab | Stiebel Eltron DHB 3 kW (mit Thermostat+STB) | ~400 € | [Stiebel Eltron](https://www.stiebel-eltron.de/) |
| Heizstab | AEG EWH 3 kW | ~300 € | [AEG](https://www.aeg-haustechnik.de/) |
| Heizstab (stufenlos, für spätere PV) | My-PV ELWA 0–4,5 kW | ~450 € | [My-PV](https://www.my-pv.com/produkte/elwa-e/) |
| Zeitschaltuhr | Theben TR 610 top3 (Hutschiene, 16A) | ~45 € | [Amazon](https://www.amazon.de/) |
| Zeitschaltuhr | ABB AT1-R (Hutschiene, 16A) | ~40 € | [Amazon](https://www.amazon.de/) |
| ⚠️ Meiden | Steckdosen-Zeitschaltuhren (meist nur 10A) | – | Nicht für 3 kW! |

**Elektrokomponenten** (Baumarkt): FI-Schalter 30mA Typ A (50–100 €), LS C16A (10–20 €), NYM-J 3×1,5 mm² (20–50 €)

---

## ⚠️ 10. Wichtige Sicherheitshinweise

### 10.1 **Elektroinstallation**
❌ **NIEMALS selbst an der Elektroinstallation arbeiten ohne Fachkenntnisse!** Elektriker beauftragen für FI, LS, Kabel, Erdung.

### 10.2 **Heizstab-Einbau & Druck (KRITISCH!)**
- 🔴 **Puffer steht unter Druck** (1,0–2,5 bar, max. lt. Typenschild meist 3 bar) – Flansch **nie einfach öffnen**!
- 🔴 **Vor dem Öffnen:** Heizung+Pumpen AUS → Druck auf **0 bar** ablassen (Manometer!) → Wasser ablassen bis Pegel **unter Flansch** (Tank randvoll!)
- ✅ Heizstab vollständig im Wasser (mind. 30 cm Tauchtiefe, sonst Durchbrennen!)
- ✅ Neuer Dichtungsring, Flansch kreuzweise gleichmäßig anziehen
- ✅ Wiederbefüllen, entlüften, Kaltfülldruck **1,0–1,5 bar**, Ausdehnungsgefäß-Vordruck prüfen
- ✅ **Erst nach Befüllen Strom an** (nie trocken!)
- ✅ Druck-/Dichtheitsprüfung 24h (Manometer konstant?), Sicherheitsventil-Test

### 10.3 **Betrieb**
✅ Thermostat nie über 60–70°C stellen
✅ Regelmäßig Undichtigkeiten/Druck prüfen
✅ Thermostat-Funktion testen

---

## 📞 11. Kontakte

| **Hersteller** | **Kontakt** | **Website** |
|----------------|-------------|-------------|
| Stiebel Eltron | service@stiebel-eltron.de | [stiebel-eltron.de](https://www.stiebel-eltron.de/) |
| AEG Haustechnik | – | [aeg-haustechnik.de](https://www.aeg-haustechnik.de/) |
| My-PV | support@my-pv.com | [my-pv.com](https://www.my-pv.com/) |
| Theben (Zeitschaltuhr) | info@theben.de | [theben.de](https://www.theben.de/) |

- **Elektriker:** [elektriker-finden.de](https://www.elektriker-finden.de/)
- **Heizungsbauer:** [heizungsbauer-finden.de](https://www.heizungsbauer-finden.de/)

---

## 🎉 12. Fazit & Empfehlung

### ✅ **Deine Anlage ist perfekt vorbereitet!**
- **Freier 2"-Flansch** auf dem Pufferspeicher → Einbau ohne Nachrüstung ✅
- **ETA SH 20** kompatibel mit externen Wärmequellen ✅

### 🥇 **Variante A – mit Zeitschaltuhr:**
| **Komponente** | **Empfehlung** | **Kosten** |
|----------------|----------------|------------|
| Heizstab | 3 kW mit Thermostat+STB (Stiebel DHB 3 kW / AEG EWH 3 kW) | ~350 € |
| Zeitschaltuhr | Hutschienen-Uhr 16A (Theben TR 610) | ~40 € |
| Elektro | FI 30mA Typ A + LS C16A + Kabel | ~115 € |
| Einbau | Selbst (Flansch) + Elektriker | 0 / ~200–400 € |
| **Gesamt** | | **~520 € (Selbst) / ~820–1120 € (Fremd)** |

### 📌 **Handlungsempfehlung:**
1. **JETZT:** Heizstab + Zeitschaltuhr bestellen
2. **NÄCHSTE WOCHE:** Elektriker-Termin vereinbaren
3. **IN 2 WOCHEN:** Einbau & Inbetriebnahme (inkl. Druck ablassen!)
4. **VOR URLAUB:** Zeitschaltuhr auf Frostschutz-Modus (z. B. 8–10h, 16–18h), Thermostat auf 30–40°C

### 💡 **Zukunftsoption:**
- Später auf **PV-Integration (OpenWB)** umrüsten: Heizstab gegen **My-PV ELWA (stufenlos)** tauschen → siehe [heizstab-projekt-zusammenfassung.md](./heizstab-projekt-zusammenfassung.md)

---

**💬 Brauchst du Hilfe bei einem bestimmten Schritt?** Einfach Bescheid sagen! 😊
