# 📋 Heizstab-Projekt: Variante B – Ultra-Minimal (nur Heizstab + Thermostat, 24/7)
**Ziel:** Denkbar einfachster Heizstab-Einbau **ohne Zeitschaltuhr, ohne Smart-Home** – der Heizstab regelt sich per integriertem Thermostat selbst
**Standort:** Einfamilienhaus mit ETA SH 20 Holzheizung, 2000L-Pufferspeicher, SUNGROW SG10RT PV-Anlage

> 🔀 Alternative: [Variante A – mit Zeitschaltuhr](./heizstab-variante-a-zeitschaltuhr.md) | Übersicht: [README.md](./README.md) | PV-Lösung: [heizstab-projekt-zusammenfassung.md](./heizstab-projekt-zusammenfassung.md)

> **Die denkbar einfachste Lösung:** Heizstab einbauen, Strom an, Thermostat auf **20°C** stellen – fertig. Kein zusätzliches Gerät außer FI/LS-Schalter.

---

## 🎯 Was ist das?
Der Heizstab läuft **rund um die Uhr (24/7) am Strom**, schaltet sich aber **automatisch per integriertem Thermostat ab**, sobald der Pufferspeicher die eingestellte Temperatur (z. B. 20°C) erreicht hat. Keine Zeitschaltuhr, keine Steuerung, kein Smart-Home – der Thermostat im Heizstab ist die einzige Regelung.

---

## ✅ Vorteile
| Vorteil | Erklärung |
|---------|-----------|
| **Absolut einfachste Lösung** | Nur Heizstab + Stromanschluss – keine weiteren Geräte (~465 € statt ~520 €) |
| **Konstante Temperatur** | Puffer bleibt dauerhaft auf 20°C, kein Auskühlen/Aufheizen |
| **Weniger Fehlerquellen** | Keine Zeitschaltuhr, die falsch eingestellt sein kann |
| **Sofort einsatzbereit** | Kein Programmieren, keine Konfiguration |
| **Günstig bei kurzen Urlauben** | 1–3 Wochen Urlaub: nur ~30–40 € Strom (bei Thermostat 20°C) |

## ❌ Nachteile
| Nachteil | Erklärung |
|----------|-----------|
| **Höherer Verbrauch bei langem Urlaub** | Puffer konstant warm → ~80–250 €/Monat (je nach Außentemperatur) |
| **Heizstab im Dauerbetrieb** | Mehr Verschleiß (aber Heizstäbe halten trotzdem 10–15 Jahre) |
| **Abhängig vom Thermostat** | Bei Defekt läuft Stab durch → **STB (Sicherheitstemperaturbegrenzer) ist Pflicht!** |
| **Keine PV-Nutzung** | Läuft nicht gezielt bei PV-Überschuss |

---

## 🔍 Passt das zu deiner Anlage?
- ✅ **Freier 2"-Flansch** auf dem linken 1000L-Tank (siehe Fotos in `./photos/`) – Heizstab passt direkt rein
- ✅ **ETA SH 20** unterstützt externe Wärmequellen, Parallelbetrieb möglich
- ✅ 3 kW reichen für Frostschutz (Puffer auf 10–15°C halten)

---

## 🔥 Empfohlener Heizstab (mit Thermostat + STB!)
| **Modell** | **Leistung** | **Anschluss** | **Preis** | **Hinweis** |
|------------|--------------|--------------|-----------|-------------|
| **Stiebel Eltron DHB 3 kW** | 3 kW | 2" (G2) | ~400 € | Thermostat + STB integriert – **beste Wahl** |
| **AEG EWH 3 kW** | 3 kW | 2" (G2) | ~300 € | Günstiger, Thermostat + STB integriert |
| My-PV ELWA (stufenlos 0–4,5 kW) | 0–4,5 kW | 1,5"–2" | ~450 € | Für spätere PV-Integration (OpenWB) ideal |

> ⚠️ **Wichtig für 24/7-Betrieb:** Unbedingt einen Heizstab mit **Sicherheitstemperaturbegrenzer (STB)** wählen – der schaltet bei ~95°C **dauerhaft** ab, falls der Thermostat klebt. Stiebel DHB und AEG EWH haben das integriert.

---

## 🔌 Komponenten & Kosten

| **Komponente** | **Modell** | **Preis** | **Hinweis** |
|----------------|-----------|-----------|-------------|
| **Heizstab 3 kW mit Thermostat + STB** | Stiebel Eltron DHB 3 kW oder AEG EWH 3 kW | 300–400 € | STB nicht rückstellbar, ~95°C |
| FI-Schalter (30 mA, Typ A) | – | 50–100 € | Pflicht in Deutschland! |
| LS-Schalter (C16A, 1-polig) | – | 10–20 € | Schaltet Heizstab direkt (3 kW = 13A < 16A) |
| Kabel (NYM-J 3×1,5 mm², 5–10 m) | – | 20–50 € | 1-phasig ausreichend |
| Dichtungsmaterial | Teflonband + Dichtring 2" | 10–20 € | |
| **Gesamt (Selbsteinbau)** | | **~465 €** | |
| **+ Elektriker** | | **+200–400 €** | |
| **+ Heizungsbauer** | | **+100–200 €** | |
| **Gesamt (Fremdeinbau)** | | **~765–1065 €** | |

> 💸 **Gespart gegenüber Variante A:** ~40–55 € (keine Zeitschaltuhr nötig)

---

## ⚙️ Schaltplan (denkbar einfach)
```
Stromnetz (230V, L/N/PE)
   │
   ▼
FI-Schalter (30 mA, Typ A)
   │
   ▼
LS-Schalter (C16A, 1-polig) ───────────────┐
                                            ▼
                              Heizstab 3 kW (230V)
                              mit integriertem Thermostat (20–80°C einstellbar)
                              + STB (~95°C, nicht rückstellbar)
```
**Das war's.** Kein weiteres Gerät.

---

## 🌡️ Thermostat-Einstellung (wichtig!)
| **Szenario** | **Thermostat-Sollwert** | **Effekt** |
|--------------|------------------------|------------|
| **Kurzer Urlaub (1–3 Wochen), Frostschutz** | **20°C** | ⭐ Optimal: Puffer bleibt über 10–15°C, geringer Verbrauch |
| Mittlerer Urlaub (3–6 Wochen) | 20°C | ~80 €/Monat – [Variante A](./heizstab-variante-a-zeitschaltuhr.md) wäre günstiger |
| Langer Aufenthalt (Monate) | – | ❌ Nicht empfohlen – Variante A oder PV-Lösung wählen |
| Maximale Sicherheit | 30–40°C | Mehr Reserve gegen Frost, aber höherer Verbrauch |

> ⚠️ **Nie höher als 40°C stellen** für reinen Frostschutz – spart Strom und schont den Heizstab!

---

## 💰 Stromkosten (realistisch, 0,30 €/kWh, Puffer-Soll 20°C)

| **Außentemperatur** | **Wärmeverlust Puffer** | **Heizstab-Laufzeit/Tag** | **Verbrauch/Tag** | **Kosten/Tag** | **Kosten/14 Tage** | **Kosten/Monat** |
|---------------------|--------------------------|---------------------------|-------------------|----------------|--------------------|------------------|
| **+10°C (mild)** | ~3 kWh/Tag | ~1 h | 3 kWh | 0,90 € | 12,60 € | ~27 € |
| **0°C** | ~6 kWh/Tag | ~2 h | 6 kWh | 1,80 € | 25,20 € | ~54 € |
| **-10°C (hart)** | ~9–10 kWh/Tag | ~3 h | 9–10 kWh | 2,70–3,00 € | 38–42 € | ~81–90 € |

**👉 Fazit:** Bei 1–3 Wochen Urlaub zahlst du **~30–40 € Strom** – kaum mehr als Variante A (~50 €)! Dafür bekommst du die **einfachste Installation** und **konstante Temperatur**.

---

## ⚠️ Sicherheit bei 24/7-Betrieb (sehr wichtig!)
Da der Heizstab dauerhaft am Strom hängt, ist der Thermostat die **einzige Regelung**:

| Maßnahme | Pflicht? | Erklärung |
|----------|----------|-----------|
| Heizstab mit **integriertem einstellbarem Thermostat** | ✅ Ja | Schaltet bei Solltemperatur ab |
| Heizstab mit **STB (Sicherheitstemperaturbegrenzer)** | ✅ **Unbedingt!** | Falls Thermostat klebt, schaltet STB bei ~95°C **dauerhaft** ab – verhindert Siedepunkt/Druckanstieg |
| FI-Schalter 30 mA Typ A | ✅ Pflicht | Personenschutz |
| Thermostat auf **max. 30–40°C** | ✅ Empfohlen | Spart Strom, schont Gerät |
| **Jährlicher STB-Test** (Test-Taste am Heizstab) | ✅ Empfohlen | Funktionsprüfung |
| Heizstab vollständig im Wasser (mind. 30 cm) | ✅ Pflicht | Sonst Überhitzung/Durchbrennen |

> ⚠️ **Nie einen Heizstab ohne STB im Dauerbetrieb (24/7) betreiben!** Stiebel Eltron DHB und AEG EWH haben beides integriert und sind dafür zugelassen.

---

## 🔧 Einbau – 4 Phasen

### Phase 1: Vorbereitung
- [ ] Heizstab 3 kW **mit Thermostat + STB** bestellen (Stiebel DHB 3 kW / AEG EWH 3 kW)
- [ ] FI-Schalter (30 mA Typ A) + LS-Schalter (C16A) + Kabel (NYM-J 3×1,5 mm²) besorgen
- [ ] Elektriker kontaktieren

### Phase 2: Heizstab einbauen (inkl. Druck ablassen!)
> ⚠️ **Puffer steht unter Druck** (1,0–2,5 bar) und ist randvoll – Flansch oben **nie einfach öffnen!**
1. 🔴 **Heizung+Pumpen AUS, Strom Heizstab AUS, Druck auf 0 bar ablassen** (Manometer!), Wasser ablassen bis Pegel **unter Flansch**
2. Flansch öffnen (8 Schrauben, kreuzweise), Blindflansch raus, **neuer Dichtungsring**
3. Heizstab mit Teflonband eindrehen, **mind. 30 cm eintauchen** (Tauchtiefe vorher mit Meterstab messen – Foto `photos/puffer-top-schraube-meterstab.jpg`)
4. Flansch kreuzweise gleichmäßig festziehen
5. Wiederbefüllen, entlüften, auf **1,0–1,5 bar** bringen, Ausdehnungsgefäß-Vordruck prüfen
6. Dichtheit/Druck 24h prüfen (Manometer konstant?), Sicherheitsventil-Test
7. **Erst dann Strom an** (nie trocken!)

### Phase 3: Elektroanschluss (Elektriker)
1. FI (30 mA Typ A) + LS (C16A) im Sicherungskasten
2. Kabel NYM-J 3×1,5 mm² zum Puffer verlegen
3. Heizstab direkt an LS-Ausgang anschließen (L/N/PE) – **kein weiteres Gerät!**

### Phase 4: Inbetriebnahme (5 Minuten)
1. Strom einschalten
2. Thermostat am Heizstab auf **20°C** stellen
3. Test: Puffer-Temperatur messen – bei 20°C muss der Heizstab abschalten
4. STB-Test durchführen (Test-Taste am Heizstab)

---

## 📊 Vergleich mit den anderen Lösungen

| **Kriterium** | **Variante B (Ultra-Minimal)** | [Variante A (Zeitschaltuhr)](./heizstab-variante-a-zeitschaltuhr.md) | [PV (OpenWB)](./heizstab-projekt-zusammenfassung.md) |
|---------------|-------------------------------|---------------------------|--------------------------|
| **Kosten Material** | **~465 €** | ~520 € | ~820 € |
| **Geräte** | **Nur Heizstab** | Heizstab + Zeitschaltuhr | Pi + RS485 + Schütz + Shelly |
| **Aufwand** | ⭐ einfachst | ⭐ | ⭐⭐⭐ |
| **Urlaub 1–3 Wochen** | **~30–40 € Strom** ✅ | ~50 € | ~0 € |
| **Urlaub 1–3 Monate** | ~80–250 €/Monat ⚠️ | ~108–324 € | ~0 € |
| **Temperaturverlauf** | **Konstant** ✅ | Schwankt | Nach PV-Überschuss |
| **Sicherheit** | FI + Thermostat + **STB Pflicht** | FI + Thermostat | FI + Thermostat + Schütz |
| **PV-Nutzung** | ❌ | ❌ | ✅✅✅✅✅ |
| **Empfehlung** | **Kurze Urlaube (1–3 Wo), einfachst** ✅ | Längere Urlaube, günstigster Betrieb | Maximale PV-Nutzung |

---

## ❓ Häufige Fragen

### ❔ **Brauche ich wirklich keinen weiteren Schalter außer FI/LS?**
✅ Richtig – bei 3 kW (13A) schaltet der LS-Schalter (C16A) den Heizstab direkt. Der Thermostat im Heizstab regelt die Temperatur. Fertig.

### ❔ **Was ist, wenn der Thermostat defekt ist (Kontakt klebt)?**
Dann läuft der Heizstab durch – **deshalb STB Pflicht!** Der STB (Sicherheitstemperaturbegrenzer) im Heizstab schaltet bei ~95°C **dauerhaft** ab (muss dann manuell zurückgesetzt oder Stab getauscht werden). Ohne STB: Siedepunkt, Druckanstieg, Gefahr!

### ❔ **Welche Temperatur stelle ich am Thermostat ein?**
**20°C** für Frostschutz-Urlaub (1–3 Wochen). Nie höher als 40°C – spart Strom.

### ❔ **Wie lange hält der Heizstab im 24/7-Betrieb?**
10–15 Jahre – Heizstäbe sind für Dauerbetrieb ausgelegt. Wartung: jährlich Kalk prüfen, alle 2–3 Jahre entkalken (Zitronensäure).

### ❔ **Was bei Stromausfall?**
Heizstab schaltet aus. Bei >24–48h Ausfall kann der Puffer auskühlen → Notstromaggregat oder Nachbar informieren (Holzheizung manuell nachlegen).

### ❔ **Kann ich später auf PV-Nutzung umrüsten?**
✅ Ja – Heizstab gegen **My-PV ELWA (stufenlos)** tauschen und OpenWB nachrüsten → siehe [PV-Lösung](./heizstab-projekt-zusammenfassung.md).

---

## 🔗 Links

| **Komponente** | **Link** |
|----------------|----------|
| Stiebel Eltron DHB 3 kW | [stiebel-eltron.de](https://www.stiebel-eltron.de/) |
| AEG EWH 3 kW | [aeg-haustechnik.de](https://www.aeg-haustechnik.de/) |
| My-PV ELWA (für spätere PV) | [my-pv.com](https://www.my-pv.com/produkte/elwa-e/) |
| Elektriker-Suche | [elektriker-finden.de](https://www.elektriker-finden.de/) |
| Heizungsbauer-Suche | [heizungsbauer-finden.de](https://www.heizungsbauer-finden.de/) |

---

## 🎉 Fazit

### ✅ **Variante B ist ideal für dich, wenn:**
- Du **1–3 Wochen Urlaub** planst
- Du die **einfachstmögliche Lösung** willst (nur Heizstab, nichts programmieren)
- Dir **~30–40 € Strom** für 2 Wochen egal sind
- Du eine **konstante Puffertemperatur** bevorzugst

### 📌 **Handlungsempfehlung:**
1. **JETZT:** Stiebel DHB 3 kW oder AEG EWH 3 kW bestellen (mit Thermostat + STB!)
2. **NÄCHSTE WOCHE:** Elektriker-Termin (FI + LS + Kabel)
3. **IN 2 WOCHEN:** Einbau (Druck ablassen nicht vergessen!)
4. **VOR URLAUB:** Thermostat auf **20°C**, STB-Test

---

**💬 Brauchst du Hilfe bei einem bestimmten Schritt?** Einfach Bescheid sagen! 😊
