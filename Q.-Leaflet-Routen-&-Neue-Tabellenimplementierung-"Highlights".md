
# Zusammenfassung – 25.12.2024

## 1. Überblick über die heutige Arbeit

Der Fokus des Tages lag auf der Integration und Optimierung interaktiver Leaflet-Karten, der Verbesserung der Benutzerfreundlichkeit sowie der dynamischen Anpassung von Modals und Karten-Interaktionen.

---

## 2. Aufgaben und Lösungen

### 2.1 Anpassung von Leaflet-Karten
- **Probleme**:
  - Routen Anzeigen & Mehrere Punkte.
  - Scrollen im Modal störte die Interaktion mit Leaflet.
  - Marker und Routen verschwanden unerwartet.

<img width="659" alt="Bildschirmfoto 2024-12-25 um 17 06 08" src="https://github.com/user-attachments/assets/019b8aed-f42a-41e8-8d59-fcfb92b43056" />


- **Lösungen**:
  - **Routenimplementierung**:
    - Integration der `leaflet-routing-machine`, um Routen basierend auf realen Straßen und Wegen zu berechnen.
    ```javascript
    Routing.control({
        waypoints: routeCoordinates.map(coord => L.latLng(coord.latitude, coord.longitude)),
        lineOptions: { styles: [{ color: "black", weight: 4, opacity: 1 }] },
    }).addTo(mapInstance.current);
    ```
  - **Scroll-Zoom Steuerung**:
    - Scrollen aktiviert sich erst, wenn der Nutzer die Karte anklickt, und deaktiviert sich bei einem Klick außerhalb der Karte.
    ```javascript
    mapInstance.current.on("click", () => {
        mapInstance.current.scrollWheelZoom.enable();
    });
    document.addEventListener("click", (e) => {
        if (!mapRef.current.contains(e.target)) {
            mapInstance.current.scrollWheelZoom.disable();
        }
    });
    ```
  - **Design-Konsistenz**:
    - Verbesserte Darstellung von Markern und Tooltips, um Informationen übersichtlicher darzustellen.

---

### 2.2 Modalanpassungen
- **Probleme**:
  - Karten nahmen zu viel Platz im Modal ein.
  - Benutzer konnten versehentlich die Karte statt den Modalinhalt scrollen.

- **Lösungen**:
  - **Schmälere Karten**:
    - Dynamische Anpassung der Kartenbreite innerhalb der Modals.
    ```css
    .leaflet-container {
        height: 300px;
        width: 90%; /* Schmäleres Design */
        margin: auto;
    }
    ```
  - **Besseres Scroll-Verhalten**:
    - Aktivierung von Scroll-Zoom nur bei Klick auf die Karte, mit automatischer Deaktivierung bei Klick außerhalb.

---

## 3. Herausforderungen und Erkenntnisse

- **Leaflet und UX**:
  - Die Kombination von Leaflet-Interaktionen und Modalfunktionen erforderte präzises Event-Handling und klare Trennung von Interaktionen.
- **Dynamisches Design**:
  - Responsive Anpassungen mussten sicherstellen, dass Leaflet-Karten sowohl in der Galerie als auch in den Modals optimal dargestellt werden.

---

## 4. Endergebnis

- **Leaflet-Karten**:
  - Karten zeigen nun realistische Laufwege zwischen Markern und sind in das Design integriert.
  - Markierungen und Tooltips bieten klare und intuitive Benutzerinteraktionen.
- **Modals**:
  - Interaktionen mit Karten wurden verbessert, und das Scrollen im Modal ist nun benutzerfreundlicher.

---

## 5. Ausblick

- Weitere Verbesserungen der Leaflet-Karten mit Unterstützung für dynamische Tooltips und umfangreichere Styling-Optionen.
- Performance-Optimierung bei großen Datenmengen und vielen Routenberechnungen.
- Erweiterung der Kartenfunktionen, wie z. B. Integration von Wander- oder Radwegen.
