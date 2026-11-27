# Choosi

Finger auflegen – der Zufall entscheidet. Eine Web-App nach dem Vorbild von Chwazi/Choosy.

**Modi (Finger auf dem Bildschirm)**
- **Auswahl** – alle legen einen Finger auf, nach ~2 Sekunden Ruhe wird 1 (oder mehrere) Person(en) ausgewählt
- **Teams** – alle Finger werden zufällig in 2–8 gleich große, farbige Teams aufgeteilt
- **Reihenfolge** – jeder Finger bekommt eine zufällige Nummer

**Namen-Liste** (auch ohne Touchscreen, z. B. am Beamer)
- Person(en) ziehen – optional ohne Wiederholung
- Teams bilden
- Reihenfolge auslosen
- Ergebnis kopieren; die Liste bleibt im Browser gespeichert

Der Zufall nutzt `crypto.getRandomValues` (keine Verzerrung). Die App funktioniert offline und lässt sich über „Zum Home-Bildschirm“ wie eine App installieren.

## Veröffentlichen
Reine statische Seite (`index.html`) – GitHub Pages: *Settings → Pages → Branch `main` / root*.
