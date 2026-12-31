# Herkunft und Drittlizenzen · embedded_projekt

[Projektlizenz](LICENSE) · [Nutzungsrechte](docs/nutzungsrechte.md) · Stand 31.12.2026

## Dashboard und HTML-Dokumentation

Das [Lockfile-Verzeichnis](LICENSES/npm.tsv) erfasst 267 Einträge. Die geprüfte Vite-Ausgabe enthält React und React DOM 18.3.1, React Router 7.12.0 und Scheduler. Tailwind CSS 4.1.18 erzeugt Styles. Die [Copyright- und MIT-Texte](apps/dashboard/public/DRITTLIZENZEN.txt) gehören zur weitergegebenen Ausgabe. Die Werkzeugliste umfasst zusätzlich reine Entwicklungsabhängigkeiten.

Der [Konverter](scripts/md_to_html_converter.py) und die erzeugten Seiten unter `doc/html/_site` laden [MathJax 3.2.2](https://github.com/mathjax/MathJax/tree/3.2.2) unter [Apache 2.0](LICENSES/Apache-2.0.txt) und bei Bedarf [Mermaid 11.12.0](https://github.com/mermaid-js/mermaid/tree/mermaid%4011.12.0) unter [MIT](LICENSES/Mermaid-MIT.txt) über jsDelivr. Die HTML-Dateien sind für diese Funktionen auf den externen Abruf angewiesen.

## Historische Bilder

Die Herstellerabbildung `firmware/docs/Seeed Studio XIAO ESP32-S3.png` aus `9859829` wurde mit `733cf36` entfernt. Keine eigene Freigabe. Für die Pinbelegung auf das [Seeed-Wiki](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) verweisen. Die Abbildung kann in älteren Revisionen weiterhin enthalten sein.

## Gemeinsame Panel-Bilder

Bei `prototyp-v1-front.png`, `prototyp-v1-back.png`, `prototyp-v2-front.png` und `prototyp-v2-back.png` stimmen die Dateien in `selection_panel/docs/latex/images` und `embedded_projekt/doc/latex/images` byteweise überein. `prototyp-10x.png` und `web-dashboard*.png` liegen in unterschiedlichen Fassungen vor. Für die eigenen Aufnahmen des Aufbaus und der Projektoberfläche gilt CC BY 4.0, fremde UI-Elemente sind ausgenommen. Die frühere MIT-Erlaubnis bleibt wirksam.

`CD4021-timing.svg` ist ein neu gezeichnetes Prinzipschema für Parallelübernahme und Schiebetakt. Beide Projekte enthalten dasselbe gerenderte PNG und dasselbe neutrale `video-thumbnail.png`. Für diese neuen Grafiken gilt CC BY 4.0. Daraus folgen keine Nutzungsrechte an den privaten Urlaubsbildern.

## KiCad-Bibliotheken

Für übernommene Standardbibliotheken des KiCad Library Teams gelten [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) und die [KiCad-Ausnahme](LICENSES/KiCad-Ausnahme.txt) für Entwürfe. Der Einsatz in einer Schaltung überträgt die Bibliothekslizenz nicht auf die ganze Schaltung. Bei eigenständiger Weitergabe von Bibliotheksteilen die [Quelle](https://www.kicad.org/libraries/license/), Lizenz und Änderungen angeben und die Bedingungen für Bearbeitungen beachten.

Die Platine in `hardware/kicad/selection-panel-prototyp` enthält Standardbauformen aus Button_Switch_THT (SW_PUSH_6mm), Capacitor_THT (C_Disc_D3.0mm_W1.6mm_P2.50mm), Connector_PinSocket, LED_THT (LED_D5.0mm), Package_DIP (DIP-16_W7.62mm) und Resistor_THT als Teil des Entwurfs.

## KI-Mitwirkung

Im Projektverlauf nennt der Commit [`1bf0df7`](https://github.com/unger-robotics/embedded_projekt/commit/1bf0df7) Claude in seiner Mitwirkungszeile. Dieser Nachweis gilt für den betreffenden Beitrag. Am 31.12.2026 unterstützte OpenAI Codex die Arbeiten im Bereich Zeitdiagramm, Vorschaubild und Abhängigkeitsverzeichnis. Die Zuordnung fremder Inhalte richtet sich weiterhin nach ihrer Quelle.
