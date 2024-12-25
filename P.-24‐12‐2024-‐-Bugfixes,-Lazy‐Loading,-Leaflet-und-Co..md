## 1. Überblick über die heutige Arbeit

Der heutige Fokus lag auf der Integration und Optimierung interaktiver Leaflet-Karten in die Galerie-Seite sowie der Verbesserung der Benutzerinteraktion durch ein verbessertes Floating Action Button (FAB)-Menü. Die Arbeit war technisch anspruchsvoll, da sowohl Funktionalität als auch Design nahtlos ineinandergreifen mussten.

---

## 2. Problemanalyse und Lösungen

### 2.1 Integration von Leaflet-Karten
- **Problem**:
  Leaflet-Karten haben standardmäßig ein eigenes Styling, das oft nicht mit den restlichen Design-Richtlinien übereinstimmt. Das CSS der Karten-Container (z. B. `leaflet-container`) verursachte Probleme, insbesondere bei der Skalierung und Anpassung an das responsive Layout der Galerie.

<img width="538" alt="Bildschirmfoto 2024-12-25 um 01 29 18" src="https://github.com/user-attachments/assets/07270092-11e4-4cd1-8f53-e37cdf8b0ff1" />

- **Lösung**:
  - **Anpassung des Leaflet-CSS**:
    - Überschreiben von Standard-Leaflet-Klassen, um sicherzustellen, dass die Karten in das bestehende Design passen:
      ```css
      .leaflet-container {
          height: 300px; /* Einheitliche Höhe für alle Karten */
          border-radius: 8px; /* Konsistenter Look mit anderen UI-Elementen */
          box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1); /* Weicher Schatten für bessere Optik */
      }
      ```
  - **Problem beim Layer-Rendering**:
    - Die Standard-Tile-Layer von Leaflet hatten eine geringe Auflösung und passten nicht zum minimalistischen Design.
    - **Lösung**: Umstellung auf den `Stadia.StamenTonerLite`-Layer für klare, hochauflösende Karten:
      ```javascript
      L.tileLayer('https://tiles.stadiamaps.com/tiles/stamen_toner_lite/{z}/{x}/{y}{r}.{ext}', {
          attribution: '&copy; <a href="https://stadiamaps.com/">Stadia Maps</a>',
          maxZoom: 20,
          ext: 'png',
      }).addTo(map);
      ```

---

### 2.2 Erweiterungen am FAB-Menü
- **Problem**:
  Das FAB-Menü sollte interaktiv und leicht bedienbar sein, dabei aber nicht überladen wirken. Eine der Herausforderungen war das Hinzufügen eines Sortier-Menüs, das sich sauber ein- und ausblendet, ohne dass es zu Rucklern kommt.
  
<img width="362" alt="Bildschirmfoto 2024-12-25 um 01 29 46" src="https://github.com/user-attachments/assets/310d9a73-3cc1-48b3-95d2-9fb64887990b" />

- **Lösung**:
  - **Transitions und Animationslogik**:
    - Einführung von `opacity` und `visibility`, um ein smoothes Öffnen und Schließen des Sortier-Menüs zu gewährleisten:
      ```css
      .sort-menu {
          position: fixed;
          bottom: 5rem;
          right: 13.75rem;
          display: flex;
          flex-direction: column;
          gap: 0.625rem;
          z-index: 999;
          opacity: 0; /* Unsichtbar im Standardzustand */
          visibility: hidden; /* Klicks verhindern */
          transition: opacity 0.3s ease; /* Smooth Transition */
      }

      .sort-menu.open {
          opacity: 1; /* Sichtbar */
          visibility: visible; /* Klicks erlauben */
      }
      ```
  - **Logik im JavaScript**:
    - Die Steuerung des Menüs erfolgt über die Zustände `isSortMenuOpen` und `isSortMenuVisible`, um sicherzustellen, dass das Menü nur sichtbar wird, wenn die Animation abgeschlossen ist:
      ```javascript
      const handleSortMenuToggle = () => {
          if (!isSortMenuOpen) {
              setIsSortMenuVisible(true); // Sichtbarkeit aktivieren
              setTimeout(() => setIsSortMenuOpen(true), 10); // Animation starten
          } else {
              setIsSortMenuOpen(false); // Animation zurücksetzen
              setTimeout(() => setIsSortMenuVisible(false), 300); // Sichtbarkeit deaktivieren
          }
      };
      ```

- **Ergebnis**:
  - Das FAB-Menü bietet jetzt die Möglichkeit, die Galerie nach verschiedenen Kriterien (Neu → Alt, Alt → Neu, Alphabetisch) zu sortieren. 
  - Die Animationen des Sortier-Menüs sind flüssig und beeinträchtigen die Benutzererfahrung nicht.

---

## 3. Herausforderungen und Erkenntnisse

- **Leaflet-Styling**:
  - Die größte Herausforderung war, das Standard-Leaflet-Design mit den bestehenden Stilen der Galerie abzustimmen. Hierbei war es wichtig, das CSS selektiv zu überschreiben, um die Funktionalität nicht zu beeinträchtigen.
- **FAB-Integration**:
  - Die Abstimmung zwischen der Funktionalität des FAB und den Sortier-Optionen erforderte präzise Übergänge und eine klare Trennung zwischen Sichtbarkeit (`visibility`) und Animation (`opacity`).

---

## 4. Endergebnis

- **Interaktive Leaflet-Karten**:
  - Karten fügen sich jetzt nahtlos in die Galerie ein und haben ein modernes Design mit klaren Layern und interaktiven Buttons.
- **FAB-Menü mit Sortier-Optionen**:
  - Das FAB-Menü bietet eine intuitive Benutzererfahrung, mit flüssigen Animationen und klar strukturierten Optionen.

---

## 5. Ausblick

- Weitere Verbesserungen an der Leaflet-Karten-Integration, z. B. Unterstützung für Routenplanung und dynamische Tooltips.
- Erweiterung des FAB-Menüs um zusätzliche Optionen wie das Filtern nach Kategorien oder Tags.
- Performance-Tests bei einer großen Anzahl von Karten und Galerie-Elementen.
