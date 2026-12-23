# ⚡ Feature-Übersicht & Leistungsspektrum (Features & Specifications)

Der SVA-Fencing-Tester (Revision 4.0) ist ein ultrakompaktes, proprietäres Prüf- und Diagnosegerät für den Fechtsport. Die Firmware wird als Closed-Source-Binary bereitgestellt. Es kombiniert multimodale Echtzeit-Messtechnik mit intuitiver visueller Analyse und industrieller Ausfallsicherheit.

---

### 🔬 Messtechnik & Diagnose-Performance
* **Schnelle Messwerterfassung:** Der ADC arbeitet mit bis zu 860 Wandlungen pro Sekunde. Die tatsächliche Aktualisierungsrate eines Messpfads hängt vom Messmodus und den abgefragten Pfaden ab; Ereignisse zwischen Messungen werden nicht garantiert erfasst.
* **Durchgangs- und Isolationsprüfung:** Niederohmige Durchgangsprüfung und hochohmige Isolationsüberwachung in einer einzigen Matrix. Die Widerstandsanzeige reicht bis 2 MΩ.
* **Abgestufte Isolationsanzeige:** Ab 10 kΩ wird die Anzeigeauflösung schrittweise gröber; ab 1 MΩ beträgt die Anzeigeschrittweite 100 kΩ. So steht bei der Isolationsprüfung eine gut ablesbare Einschätzung im Vordergrund.
* **Präzise Widerstandsmessung:** Ratiometrische Messung mit 0,1-%-Referenzwiderständen bei Rev4 und individueller R0-Kalibrierung der Messpfade. Die interne ADC-Auflösung ist im niederohmigen Bereich feiner als 0,1 Ω; Messauflösung und absolute Genauigkeit sind unterschiedliche Eigenschaften.
* **N-zu-N-Messmatrix:** Die Matrix prüft die Verbindungen zwischen den Anschlüssen und stellt Widerstandswerte dar. Dadurch lassen sich Durchgang, Isolation und Querverbindungen anhand ihrer gemessenen Widerstände beurteilen; die Anzeigeauflösung passt sich dem Widerstandsbereich an.
* **Prädiktiver Matrix-Scan:** Graphentheoretische Transitivitäts-Reduktion zur drastischen Verkürzung der physischen Abfragezyklen der N-zu-N-Kreuzmatrix.
* **Sub-Matrix-Paarprüfung:** Gezielte Messung eines einzelnen Adernpaars (z. B. A1–A2). Im Schnellmodus kann nach der Bereichswahl eine Wandlung je Messwert ausreichen: Die zweite Spannung wird aus einer zuvor erfassten Gesamtspannung berechnet. Der ADC ist auf 860 Wandlungen pro Sekunde eingestellt; der tatsächliche Durchsatz hängt vom Messablauf ab.
* **Flankengesteuerte Trigger-Engine:** Speicheroszilloskop-Modus für Waffenspitzen (Öffner/Schließer) mit frei einstellbarem Pre- und Post-Trigger-Verhältnis ($X\,\%$) im Live-Chart.

---

### 🎨 Visuelle UI/UX & Bedienkomfort
* **Hold und Fading:** Erkannte kurzzeitige Zustände bleiben je nach Einstellung länger sichtbar und klingen anschließend aus. Das erleichtert die Fehlersuche bei bewegten Kabeln und Kontakten.
* **Topologie-identische Netz-Matrix:** 1:1 grafisches Abbild der physischen Buchsen auf dem Display. Kurzschlüsse und Adernvertauschungen werden als dynamische, farbcodierte Spline-Bögen direkt visualisiert.
* **Duale Skalierungs-Balken mit Peak-Hold:** Lineare Anzeige für Durchgang und logarithmische, invers gefüllte Darstellung für Isolation inklusive dauerhafter Schlechtwert-Markierung.
* **Flow-Free Gestensteuerung:** Intuitive Navigation in einer horizontalen UI-Landschaft via Wischen, Touch-Bereichen und Long-Clicks – optimiert für die Bedienung in der Halle.
* **FIE-Preset-Transparenz:** Anzeige des aktiven Regelwerks im Display. Das Gerät prüft die Authentizität des FIE-Presets.

Die Netzansicht gibt zunächst einen Überblick über die Anschlüsse und ihre Verbindungen. Für die gezielte Fehlersuche lässt sich im Kabeltest ein einzelnes Paar auswählen und sein Verlauf betrachten. Bei Florett und Degen unterstützt die Triggeransicht die Untersuchung des Schaltverhaltens vor und nach einem erkannten Zustandswechsel. Die Live-Ansicht im Browser bietet ebenfalls den Einzelpaar- und den Trigger-Modus.

---

### 🔌 Konnektivität & Flottenmanagement
* **Dual-WiFi-Modus (AP & Client):** Autarker Access Point für die Planche und Client-Mode zur komfortablen Einbindung ins Vereins-Netzwerk.
* **Dynamische QR-Code-Kopplung:** Knopflose Verbindung per Scan direkt im Display (WiFi-AP-Connect, Webapp-Redirect via mDNS, Direktlink zum Public GitHub-Repo).
* **JSON-Parameter-Klonen:** Vollständiger Export und Import aller Einstellungen zur sekundenschnellen Flottenprovisionierung. Granulare Auswahl der Datenklassen via Checkbox-Filter beim Import.
* **Konfigurationsexport:** WLAN- und Administratorpasswörter werden in neuen JSON-Exporten authentifiziert mit AES verschlüsselt. Der Import akzeptiert auch Klartext-Profile und ältere XOR-Exporte. Für verschlüsselte Exporte benötigen die Geräte denselben Flotten-Exportschlüssel.
* **FIE-Preset-Import:** Signierte FIE-Presets können über die authentifizierte Weboberfläche importiert werden.

---

### 🛡️ Hardware-Härtung, Power & Ausfallsicherheit
* **Echtes Zero-Power-Standby (0 Watt):** Automatische Abschaltung der 5V-Hauptschiene bei Inaktivität via Last-Unterschreitung des PMICs. Knopfloses Aufwecken rein über transienten Kondensator-Einschaltstrom (Inrush Current) durch kurzes Betätigen des Netzschalters ($< 1\,\text{s}$).
* **Peripherie-Trennung via LDO-Enable:** Vollständige physische und spannungslose Trennung der analogen +4V-Messstrecke im Deep-Sleep zur Eliminierung von Kriechströmen und Verhinderung von Akku-Restentladung.
* **Wartungsfreie RTC-Zeithaltung:** Direktes Akku-Backup der Echtzeituhr im Nanoampere-Bereich (weit unter der LiPo-Selbstentladung). Keine separate Knopfzelle nötig.
* **Temperaturkompensierte Batterie-Überwachung:** Silizium-Diode mit Gegenlauf-Kennlinie gleicht thermische Effekte des LiPos im Feld autark aus. Inhärente Fail-Safe-Sicherung gegen Überspannung bei Pfad-Unterbrechung.
* **Thermodynamisches Sandwich-Design:** Plangepresster 1800-mAh-LiPo-Akku wirkt als massive thermische Kapazität, dämpft Umgebungsschwankungen auf der Platine und eliminiert ADC-Rauschen. Schonende Laderate ($400\,\text{mA} \approx 0,22\,\text{C}$) schützt das TFT-Display vor Hitze.
* **Bulletproof Recovery-Kaskade:** Bei korruptem Filesystem startet die Firmware automatisch einen integrierten HTML-Notfall-Webserver zur Systemrettung im Browser. Zusätzlicher, autarker Offline-Flashpfad über integrierten SD-Kartenslot ($J4$).
* **Designed for Manufacturing & Repair:** Kompakte Eurokarten-Geometrie ($100 \times 60\,\text{mm}$) passend für Standard-Aluminium-Strangpressprofile ohne Platinenüberhang (keine Kollision mit tiefen 4-mm Frontbuchsen). Striktes Einseiten-SMD-Layout (Bottom) für kostengünstigen Single-Reflow-Nutzen inklusive Stencil-Schablone, vollständig handlötbar (Zero BGA/QFN) und mechanisch entkoppelte Anschlussbuchsen.
