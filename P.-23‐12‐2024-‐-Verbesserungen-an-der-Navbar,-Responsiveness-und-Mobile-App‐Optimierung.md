## 1. Dynamische Anpassung der Navbar

### Ziel:

Die Navbar so gestalten, dass sich der Schriftzug (navbar-logo) und die Menüpunkte (navbar-right) immer dynamisch anpassen, unabhängig von der Fenstergrösse.

### Schriftzug (Logo):

- Der Schriftzug wurde aus ****SVG-Dateien**** zusammengesetzt, wobei jeder Buchstabe eine eigene Datei darstellt.

- Dies ermöglicht eine präzise Kontrolle über die Abstände und Skalierung der Buchstaben.

- Durch **flexbox**-Techniken und dynamische Berechnung des ***letter-spacing*** passt sich der Schriftzug automatisch an den verfügbaren Platz an.

- Je kleiner das Fenster, desto enger wird das **letter-spacing***, um sicherzustellen, dass der `navbar-left`- und `navbar-right`-Container sich immer berühren.

- Berechnung erfolgt dynamisch mit **calc()** in CSS:

```css
letter-spacing: calc((100% - 200px) / 25);
```


**Menüpunkte:**

• Die Menüpunkte (navbar-right) bleiben rechtsbündig und behalten dynamische Abstände (**gap**), die sich je nach Fensterbreite reduzieren.

  

## 2. Responsives Design

### Flexibles Layout:

• Die Navbar verwendet **display: flex**, um eine gleichmässige Verteilung von navbar-left und navbar-right sicherzustellen.

• Bei kleineren Bildschirmen (unter 1200px und 768px) wird das Design automatisch angepasst:

• Schriftgrösse (**font-size**) und **letter-spacing** werden reduziert.

• Der Abstand (**gap**) zwischen den Menüpunkten wird enger.

• Auf mobilen Geräten werden die SVG-Buchstaben automatisch enger aneinander gereiht, sodass der Platz optimal genutzt wird.
### Media Queries:
  
```css
@media (max-width: 1200px) {
    .navbar-logo {
        font-size: 2.5rem;
        letter-spacing: calc((100% - 150px) / 30);
    }
    .navbar-right {
        gap: 0.75rem;
    }
}

@media (max-width: 768px) {

    .navbar-logo {
        font-size: 2rem;
        letter-spacing: calc((100% - 100px) / 35);
    }
    
    .navbar-right {
		gap: 0.5rem;
    }
}
```
  

## 3. Debugging und Fehlerbehebungen

### Probleme mit SVG-Dateien:

• Einige SVG-Buchstaben hatten falsche **viewBox**-Einstellungen, was zu falschen Proportionen führte.

• Dies wurde korrigiert, indem jeder Buchstabe individuell angepasst wurde.


### Probleme mit Überschneidungen:

• Korrigiert, dass der Schriftzug nie in den Bereich der Menüpunkte überlappt.

• Dynamische Anpassungen stellen sicher, dass der navbar-left- und navbar-right-Container sich immer berühren.
### Fehlerhafte Stile entfernt:

• Rücksetzung aller unnötigen Farben und Debugging-Stile (z. B. rote und blaue Hintergrundfarben).

## 4. Optimierungen für mobile Geräte

### SVG-Integration:

• Jeder Buchstabe des Logos wurde als einzelne **SVG-Datei** eingebunden, was eine pixelgenaue Darstellung und Skalierung ermöglicht.
<img width="653" alt="Bildschirmfoto 2024-12-23 um 23 16 44" src="https://github.com/user-attachments/assets/15c56d3c-9446-450e-8ef6-c0587e597cde" />

• Die Buchstaben skalieren dynamisch basierend auf der verfügbaren Breite des Bildschirms.
### Verbesserungen für mobile Nutzung:

• **Media Queries** wurden hinzugefügt, um sicherzustellen, dass die Navbar auf mobilen Geräten immer korrekt angezeigt wird.
<img width="400" alt="Bildschirmfoto 2024-12-23 um 23 17 27" src="https://github.com/user-attachments/assets/cb84c555-73cd-4242-bade-cb049af3c75f" />


• Schriftgrösse, Abstände und SVG-Anpassungen sorgen für eine optimale Lesbarkeit und Benutzererfahrung.

## 5. Endergebnis

### Dynamische Navbar:

• Schriftzug und Menüpunkte passen sich nahtlos an jede Fenstergrösse an.
### Flexibles, modernes Layout:

• Klare Trennung zwischen Logo und Menüpunkten.

### Benutzerfreundlichkeit:

• Sanfte Übergänge (**transition**) sorgen für eine ansprechende visuelle Erfahrung.

• Vollständig responsive für Mobilgeräte, Tablets und Desktops.

## Zusammenfassung der Schritte

#### 1. Initiales Setup: Flexbox-Layout für die Navbar erstellt.

#### 2. Dynamisches Letter-Spacing: Schriftzug passt sich mit CSS-Formeln (**calc()**) an den verfügbaren Platz an.

#### 3. Responsive Anpassungen: Media Queries für unterschiedliche Bildschirmgrössen hinzugefügt.

#### 4. SVG-Optimierungen: Einzelne Buchstaben als SVG-Dateien eingebunden und skaliert.

#### 5. Debugging: Korrektur von Überschneidungen und fehlerhaften Abständen.

#### 6. Endgültiges Design: Clean Code und optimale Benutzererfahrung sichergestellt.

## Fazit:
  
Das Endergebnis ist eine vollständig responsive, dynamische Navbar, die sich nahtlos in das Gesamtdesign der Seite einfügt. Die Integration von SVG-Dateien für das Logo hat eine präzise Anpassung ermöglicht, während die Media Queries eine hervorragende mobile Benutzererfahrung sicherstellen.