# ETERNAL REALMS – Entwicklungsstand 3.6
12.12.2026

Stabile, vom Nutzer getestete Version: 3.6 Navigation, vampirsiedlung-3d.html, Commit 76f4eede6f64ba71cd8eb869818ee0e07e173ec1. Spiel: https://markusburg27-cell.github.io/eternal-realms/vampirsiedlung-3d.html?v=36

Schnellreise und Karten funktionieren, FPS bleiben laut Nutzer stabil. Schlossinnenräume in 3.5 mit 60 FPS getestet. Gehgeschwindigkeit 3.0, Rennen 5.8. Keine Kämpfe in der 3D-Erkundungswelt. Hauptspiel index.html unverändert lassen.

## Nächster Schritt am Rechner: 4.0 Character Animation
- Originale Urvampirin-GLB-Datei aus Tripo (29.922 Dreiecke, statisch) bereithalten. Sie ist lokal auf dem iPhone via IndexedDB gespeichert, nicht im Repository. Originaldatei auf Rechner übertragen.
- Blender: Modell importieren, Texturen sichern, humanoides Skelett/Rig und Gewichte erstellen; gegebenenfalls Mixamo prüfen.
- Gesicht, Körperform, Rüstung, Haare und Texturen erhalten.
- Idle, Walk, Run erstellen, Animationen als GLB exportieren und getrennt testen.
- Three.js AnimationMixer und Übergänge in separater Entwicklungsfassung integrieren. Stabile 3.6 nicht überschreiben, bis getestet.

## Später
Individuelle Gebäude, gescannte Naturmodelle, hochwertige Möbel, weitere Gebiete. Zunächst Rigging priorisieren.
