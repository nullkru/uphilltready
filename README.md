# Uphill → Flat Pace Converter

Rechnet Laufband-Steigungsläufe in ein flaches Äquivalent um, ausgehend von Dauer, Distanz oder Ziel-Höhenmetern: Flach-Pace, Flach-Distanz, Höhenmeter, VAM, Energie und wie viel weniger Aufprall-Belastung entsteht als bei einem flachen Strassenlauf mit gleichem Aufwand.

**App:** https://nullkru.github.io/uphilltready/
Auf dem Smartphone öffnen und «Zum Home-Bildschirm» (iPhone) bzw. «App installieren» (Android) wählen. Funktioniert danach auch offline.

## Formeln

- **Flach-Pace:** ACSM-Laufgleichung, Faktor = 1 + 4.5·i
- **Vergleich und Energie:** Energiekosten nach Minetti et al. (2002)
  `C(i) = 155.4i⁵ − 30.4i⁴ − 43.3i³ + 46.3i² + 19.5i + 3.6` (J·kg⁻¹·m⁻¹), Faktor = C(i)/C(0)
- **Aufprall:** Vertical Loading Rate nach Lemire et al. (2022)
  `VLR = 24.69·v + 16.15·s − 2.704·v·s + 73.21` (v in km/h, s in %)
- **Strasse vs. Laufband:** optional 1 % Laufband = flach draussen (Jones & Doust 1996)

## Quellen

- Minetti AE et al. (2002) J Appl Physiol 93:1039–1046
- Lemire M et al. (2022) Sports Med Open 8:114
- Jones AM & Doust JH (1996) J Sports Sci 14:321–327
- Gottschall JS & Kram R (2005) J Biomech
- Roberts TJ & Belliveau RA (2005) J Exp Biol
- Vernillo G et al. (2017) Sports Med

Schätzwerte für Trainingszwecke, keine medizinische Beratung.

---

## English

Converts treadmill incline runs into a flat-ground equivalent: flat pace, flat distance, elevation gain, VAM, energy, and how much less impact loading you get than running flat on the road at the same effort. Start from a duration, a distance or a climb goal.

The page follows your browser language (German or English) and switches to miles, feet and pounds for US browsers. Units can be switched right above the inputs, the language at the bottom of the page. Formulas and sources are listed above; all maths runs in metric units internally.

Estimates for training purposes, not medical advice.
