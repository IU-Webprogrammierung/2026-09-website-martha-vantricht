# Rootworx Portfolio

## Projektbeschreibung

Gestaltung und Entwicklung eines persönlichen Portfolios im Rahmen des Moduls „Web-Programmierung“ (DLBUXPWP01) im Studiengang Medieninformatik an der IU Internationalen Hochschule. 
Die Webseite enthält ausgewählte, persönliche Arbeiten aus den Bereichen Webdesign, Grafikdesign, Printdesign und Fotografie.

## Informationsarchitektur & Sektionen

Die Webseite ist als One-Pager mit mehreren Bereichen sowie zusätzlichen Unterseiten aufgebaut.

-  **Header**: Logo und Hauptnavigation
-  **Hero/Home**: kurzer Einstieg und zentrale Aussage
-  **Über mich**: persönliche Vorstellung und gestalterischer Hintergrund
-  **Arbeiten**: Übersicht der ausgewählten Arbeiten, Besuch der Projektseite bzw. externen Webseite möglich
-  **Fotografien**: fotografische Inhalte als Bildersammlung
-  **Kontakt**: Kontaktinformationen inklusive Kontaktformular
-  **Footer**: ergänzende Links sowie Copyright- und Projektinformationen

Die Bereiche werden semantisch mit HTML5-Elementen wie `<header>`, `<nav>`, `<main>`, `<section>` und `<footer>` strukturiert.


## Projektstruktur

- `index.html` – Startseite
- `impressum.html` – Impressum
- `datenschutz.html` – Datenschutzerklärung
- `404.html` – 404-Fehlerseite
- `projekt01.html` – Unterseite für Details zu einem Einzelprojekt
- `assets/` – Enthält sämtliche projektbezogenen  Dateien in den jeweiligen Unterordnern 
- `assets/favicon/` - Enthält die Favicons in mehreren Größen und Dateiarten für versch. Geräte/Betriebssysteme
- `assets/fonts/` - Enthält  lokal eingebundene Schriftarten
- `assets/fotos/` - Bilder zum Bereich "Fotografie"
- `assets/images/` - Enthält die zur Gestaltung der Seite erforderlichen Bilder
- `assets/works/` - Bilder zum Bereich "Arbeiten"
- `assets/style.css` - Reguläres Stylesheet inkl. Regeln für Barrierefreiheit
- `assets/mobile.css` - Stylesheet für Responsives Layout (Tablet und Smartphone)
- `assets/projekt.css` - Stylesheet für die Gestaltung der Seite für Einzelprojekte
- `assets/dark-theme.css` - Stylesheet für das Dunkle Layout
- `components/` - Enthält die Komponenten `header.html` und `footer.html`, welche mittels JavaScript in die Webseite eingebunden werden
- `script/lightbox.js` - Enthält den JavaScript-Code für die Funktion der Lightbox
- `script/loader.js` - Enthält den JavaScript-Code zur Einbindung der Komponenten sowie des responsiven Toogle-Menüs
- `scrollReveal.js` - Enthält den JavaScript-Code für den Animationseffekt "Scroll Reveal"
- `themeToggle.js` - Enthält den JavaScript-Code, um zwischen Hellem und Dunklem Modus zu wechseln

## Eingesetzte Technologien

- HTML5 für die semantische Seitenstruktur
- CSS3 für Farben, Typografie, Abstände und Layout (Details sh. unten)
- Flexbox für eindimensionale Anordnungen, z. B. Header und Navigation, Hero-Bereich
- CSS Grid für zweidimensionale Layouts, z. B. Bereich der Arbeiten und Fotografien sowie Kontaktbereich;  Keine grundlegende Grid-Struktur im body. Jeder Bereich erhält sein eigenes, passendes Layout.
- JavaScript - für Web Components, Änderung des Dark/Light-Modes, Aufruf der Lightbox-Funktion bei Bildern sowie das Toggle-Menü im responsiven Layout. Die Scroll Animation "Scroll-Reveal" wird ebenfalls über eine JS-Funktion aufgerufen.
- Code-Kommentare in den jeweiligen JavaScript Funktionen
- Git und Github - Versionskontrolle mit Commits sowie Anlage vereinzelter Feature Branches
- GoogleFonts - ausgewählte Schriftarten werden lokal eingebunden und nicht extern aus der Bibliothek geladen
- WebP Format bei Bildern für optimierte Performance
- SVG-Format bei Icons, entweder als .svg-Datei eingebunden oder direkt als Pfad an der Stelle "berechnet"
- Bei kleinerer Ansicht (Smartphone, Breite max. 767px) wechselt die Hauptnavigation zum Hamburger-Menü
- Externe Projektlinks öffnen sich mit `target='blank'` und `rel='noopener noreferrer'` in einem neuen Tab innerhalb des Browsers


### Details zum Einsatz von CSS

- CSS-Variablen zur globalen Anpassung von Farben und Schriften
- Schriftgrößen über **rem** angegeben
- responsive Anpassung der Schriftgrößen über **clamp**
- CSS-Nesting für moderne Verschachtelung
- Effekt "Scroll-Reveal": Animationen mit CSS-Transitions und `IntersectionObserver`
- Aufteilung auf mehrere CSS-Dateien
- Hover-Effekt und Änderung des Mauszeigers bei Buttons, Navigation und Bildern
- CSS-Regeln für den Dark-Mode werden über eine eigene CSS-Datei aufgerufen. Über die Pseudoklasse `:root[data-theme='dark]` werden die Regeln für das dunkle Layout erkannt und angewendet.
- Unterstützung der Barrierefreiheit über CSS: Reduzierung von Animationen und Tastaturfokus



## Responsives Design

- Smartphone: bis 767 px mit einspaltigem Layout
- Tablet: ab 768 px mit zweispaltigem Layout
- Desktop: ab 1025 px
- Geräte bis 622 px Breite: Zusätzlich wird das Hero-Bild für sehr kleine Breiten nochmals angepasst 



##  Barrierefreiheit nach WCAG / WAI-ARIA

- Verwendung semantischer HTML5-Elemente
- Kennzeichnung der Navigationen mit "aria-Label"
- Kennzeichnung eingebundener Bilder mit alt-Attribut und passender Beschreibung 
- Formularfelder werden mittels `<label>`-Elementen eindeutig beschriftet
- Einsatz kontrastreicher Farben und gut lesbarer Schriften
- Links heben sich deutlich vom Text ab
- Reduzierung von Animationen über `prefers-reduced-motion` und Tastaturfokus mit `:focus-visible`


## Funktionalitäten

Folgende Funktionen wurden im Laufe der Projektphasen integriert:

| Funktion       |      Kurzbeschreibung       |  Phase    |
|----------------|-----------------------------|-----------|
| Back-to-top     |  Scrollabhängiger Button mit JavaScript, welcher dauerhaft am rechten unteren Rand sichtbar bleibt. Des Weiteren ist über den Schriftzug im Header ein Sprung möglich.     | Phase 1-2   |
| Responsive Webseite | Die Webseite passt sich an den verfügbaren Viewport an (Desktop, Tablet und Smartphone)      | Phase 2-3   |
| Responsive Navigation | Bei kleinerem Viewport, vor allem Smartphone erscheint ein Hamburger-Menü      | Phase 2   |
| Web-Components | Einsatz von JavaScript, um Header u. Footer als Komponente in Unterseiten einzubinden     | Phase 2   |
| Sticky Header | Header inkl. Navigation bleiben oben fixiert, um einfacher zu den Bereichen zu navigieren. Der Schriftzug auf der linken Seite ist klickbar und der dahinterliegende Link führt wieder zur index.html      | Phase 2   |
| Lightbox | Zum Öffnen und Betrachten der vergrößteren Bilder aus "Arbeiten" und "Fotografie" | Phase 2 |
| Bild-Animationen | Beim Hover oder Klick auf Projekte/Fotos erscheint eine Animation      | Phase 2-3   |
| Scroll-Animation "Scroll-Reveal" | Integration einfacher Effekte während Scrollen, um Seite interaktiver zu gestalten    | Phase 3   |
| Smooth Scrolling | Angenehmes Scroll-Verhalten der Seite      | Phase 3   |
| Favicon | Die Webseite erhält ein eigenes, passendes Favicon in verschiedenen Größen bzw. für unterschiedliche Geräte     | Phase 3   |
| Dark-Mode | Manueller Theme-Wechsel, CSS-Variablen und Speicherung über `localStorage`. Der Wechsel ist über ein Icon im Hauptmenü steuerbar. | Phase 3|

Die geplante Funktionalität "Scroll-Snap" (Einrasten bei bestimmten Sektionen) wurde aus dem Projekt entfernt, da dies beim Scrollen durch die kleineren Bereiche als störend empfunden wurde. Des Weiteren hat sich dies mit dem später eingefügten Scroll-Reveal-Effekt überlagert, wodurch ein unruhiges Scrollen entstand.



## Testing

- Test der Funktionalität der Seite mittels "Entwicklertools" in unterschiedlichen Browsern (Chrome, Firefox und Edge)
- Test des responsiven Verhaltens mithilfe der "Entwicklertools" im Browser (Desktop, Tablet und Smartphones)
- Einsatz der Lighthouse-Funktion (über Entwicklertools im Chrome-Browser) mit folgendem Ergebnis:
   - Best Practices: 100/100 im hellen und dunklen Modus
   - Accessibility: 96/100 im hellen und dunklen Modus
   - Performance: 100/100 im hellen und dunklen Modus
- Bedienung über Tastatur (Tab-Taste) wurde getestet; die natürliche Reihenfolge der Links, Buttons und Inputfeldern wird eingehalten. Des Weiteren wird ein farbiger Rahmen um die aktuelle Auswahl angezeigt
- Tests auf Barrierefreiheit über Online-Tool "WAVE" sowie Screenreader-App "NVDA" (Windows 11)

### Verwendete Browser unter Windows 11

#### Desktop
- Google Chrome, Version 158.0.8127.89 (Offizieller Build) (64-Bit)
- Mozilla Firefox, Version 160.0.1 (64-Bit)
- Microsoft Edge, Version 158.0.4370.45 (Offizielles Build) (64-Bit)

#### Smartphone  (Samsung Galaxy A52)
- Google Chrome, Version 158.0.8127.44
- Samsung Browser, Version 31.0.0.81

#### Tablet (Samsung Galaxy Tab A8)
- Google Chrome, Version 158.0.8127.42
- Samsung Browser, Version 31.0.0.81


## Git-Workflow / Projektphasen

### 1. Workflow
- Commits, Push, Pull Requests und Merge
- Commit-Messages mit englischem Präfix (feat, fix, refactor, style, merge) und deutschem Betreff inkl. Kurzbeschreibung zu den Änderungen
- Feature Branches: `feature/projekt-gartenbauverein`,  `feature/dark-mode`, `feature/scroll-reveal`, welche nach Abschluss zum main-Branch zusammengeführt wurden


### 2. Projektphasen

- Phase 1: Konzeption der Webseite inkl. Erstellung der semantischen HTML-Struktur. Aufbau der Seite  Festlegung der Inhalte, Bilder. (Commit-Tag: "v1.0.0-Konzept")

- Phase 2: Erarbeitung des Aussehens mittels CSS, Grid, Flexbox usw. Überarbeitung des bestehenden Konzepts, sofern neue Funktionen hinzukommen bzw. geplante Funktionen verworfen werden. (Commit-Tag: "v2.0.0-Erarbeitung")

- Phase 3: Finalisierungsphase - Integration zusätzlicher Funktionen bzw. Einsatz von CSS-Frameworks möglich. Optimierung von Design, Performance und Benutzerfreundlichkeit. (Commit-Tag: "v3.0.0-Finalisierung")



## Herausforderungen und Learnings

**1. JavaScript und asynchrones Laden von Komponenten**
- Herausforderung: Funktionen wurden ausgeführt, bevor Header oder Footer durch `fetch()` geladen waren.
- Learning: `defer` wartet nicht auf nachgeladene HTML-Komponenten.
- Lösung: Funktionen erst nach dem Einfügen der jeweiligen Komponente initialisieren.

**2. Event Listener und Funktionsaufrufe**
- Herausforderung: Das Hamburger-Menü funktionierte nach der Dark-Mode-Erweiterung nicht mehr richtig.
- Learning: Eine doppelte Initialisierung kann dazu führen, dass Event Listener mehrfach ausgelöst werden.
- Lösung: Initialisierung wurde bereinigt und die Funktionen nur einmal aufgerufen.

**3. Dark Mode**
- Herausforderung: Theme-Wechsel, CSS-Farbvariablen und dynamisch geladener Header mussten zusammenspielen.
- Learning: CSS-Variablen ermöglichen eine zentrale Anpassung der Farbpalette. localStorage speichert die Nutzereinstellung dauerhaft.

**4. Scroll-Verhalten und Animationen**
- Herausforderung: Die Animationen Scroll-Snap und Scroll-Reveal haben sich gegenseitig gestört.
- Learning: Nicht jede technisch mögliche Funktion verbessert automatisch die User Experience.
- Entscheidung: Scroll-Snap entfernt und den dezenten Scroll-Reveal-Effekt beibehalten. In der mobilen Variante die Effekte weitgehend

**5. Bildgestaltung**
- Herausforderung: Hintergrundbilder bzw. Bilder von Projekten/Fotos waren über die Projektphasen zu groß, was zu langen Ladezeiten führen kann.
- Learning: Bildausschnitt, Auflösung und Dateigröße sind unterschiedliche Aspekte der responsiven Bildgestaltung. Daher wurden die Bilder in der Auflösung und Qualität reduziert und im WebP-Format gespeichert. Jedes Bild hat damit max. 200KB Dateigröße.
- Weiteres Learning: Für künftige Projekte werden u.a. srcset, sizes, <picture> und Thumbnails zur Optimierung der Ladezeiten verwendet.

**6. Responsives Design**
- Herausforderung: Anpassung des Layouts an die verschiedenen Breakpoints, um eine saubere und fehlerfreie Darstellung im Hoch- und Querformat der verschiedenen Geräte inkl. Desktop zu ermöglichen.
- Learning: Künftig mit dem Mobile-First-Ansatz starten und erst später den Desktop-Ansatz verfolgen. 
- Weitere Herausforderung:  Darstellung der Seite in verschiedenen Größen in der Live-Preview von VS-Code war anders als letztendlich in den Browsern 
- Learning: Weiterhin die verschiedenen Testmöglichkeiten wie Entwicklertools der Browser etc. nutzen und nicht nur auf einen beschränken.

**7. Git und GitHub**
- Learning: Änderungen nicht nur in **main** entwickeln, sondern eigene Feature-Branches verwenden.
- Learning: Als "github-Neuling" wurde der Workflow für Feature-Branches erst später verfolgt, da keine großen Features geplant waren. Dies hat jedoch die Arbeit eher erleichtert.

**8. Sonstiges**
- Durch umfangreiche Recherchen im Internet wurde Wissen über HTML5, CSS3, Konzeption, Barrierefreiheit erneut aufgebaut bzw. ausgeweitet


## Autor

2026 Martha van Tricht // Erstellt im Rahmen des Studiums.