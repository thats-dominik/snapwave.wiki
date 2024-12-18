
## 1. **Neue Spalten für `season` und `year` in der `posts` Tabelle**
### Problem
Vorher wurde eine separate Tabelle `menue` verwendet, um Jahreszeiten und Jahre für die Einträge zu speichern. Diese Lösung führte zu komplexen Abfragen und Dateninkonsistenzen.

### Lösung
- Die Tabelle `menue` wurde gelöscht.
- Zwei neue Spalten `season` (varchar) und `year` (int4) wurden zur Tabelle `posts` hinzugefügt.
- Mit einer SQL-Query und einer Hilfsfunktion wurde die Jahreszeit (Frühling, Sommer, Herbst, Winter) und das Jahr automatisch aus dem `created_at`-Datum extrahiert und eingetragen.

**SQL-Beispiel für die automatische Extraktion:**
```sql
UPDATE posts
SET year = EXTRACT(YEAR FROM created_at),
    season = CASE
        WHEN EXTRACT(MONTH FROM created_at) BETWEEN 3 AND 5 THEN 'Frühling'
        WHEN EXTRACT(MONTH FROM created_at) BETWEEN 6 AND 8 THEN 'Sommer'
        WHEN EXTRACT(MONTH FROM created_at) BETWEEN 9 AND 11 THEN 'Herbst'
        ELSE 'Winter'
    END;
```

---

## 2. **Fix: Dynamische Jahreszeiten-Buttons im Menü**
### Problem
Es wurden zu viele Duplikate von Buttons angezeigt, und beim Klicken wurden keine korrekten Einträge geladen.

### Lösung
- Das Menü wurde angepasst, um die neuen `season`- und `year`-Spalten aus der `posts`-Tabelle zu nutzen.
- Alle Buttons werden jetzt dynamisch und ohne Duplikate generiert.
- Beim Klicken auf einen Button werden die Einträge gefiltert, die zur gewählten Jahreszeit und Jahr gehören.

**Anpassungen in `Menu.js`:**
```javascript
const handleMenuClick = async (season, year) => {
  const { data, error } = await supabase
    .from("posts")
    .select("*")
    .eq("season", season)
    .eq("year", year);

  if (error) {
    console.error("Fehler beim Filtern der Daten:", error);
    return;
  }

  onSelect(data); // Zeigt die gefilterten Einträge an
};
```

---

## 3. **Optimierung der Performance für Bilder und Videos**
### Problem
Bilder und Videos im Modal sowie in der Galerie waren zu groß, was die Ladezeiten verlängerte.

### Lösung
- Die Funktion `getOptimizedImageUrl` wurde implementiert, um die Bilder in verschiedenen Größen und Qualitätsstufen abhängig von der Bildschirmbreite zu laden.
- Für Videos wurde ein `poster_url` als Vorschaubild hinzugefügt, um schnelles Rendering zu ermöglichen.

**Codebeispiel für optimierte Bild-URLs:**
```javascript
const getOptimizedImageUrl = (url) => {
  const screenWidth = window.innerWidth;
  const width = screenWidth > 1200 ? 800 : screenWidth > 768 ? 500 : 300;
  return `${url}?width=${width}&quality=50`;
};
```

---

## 4. **Fehlerbehebung im Modal und Gallery**
### Problem
- Beim Öffnen eines Modals wurde der Hintergrund gescrollt.
- Videos im Modal luden nicht richtig.
- Titel in der Galerie und Highlights hatten falsche Darstellungen.

### Lösung
1. **Scrollen deaktiviert:**
   ```javascript
   useEffect(() => {
     document.body.style.overflow = selectedItem ? "hidden" : "auto";
   }, [selectedItem]);
   ```

2. **Poster für Videos verwendet:**
   Videos im Modal verwenden jetzt das Vorschaubild (`poster_url`), falls vorhanden.

3. **Markdown-Titel angepasst:**
   Titel wie **"Der Vlog"** wurden mithilfe von `ReactMarkdown` korrekt formatiert und Links integriert.

---

## 5. **Automatischer Datenimport und Debugging**
### Problem
Das Filtern der Einträge führte zu Fehlern, weil die SQL-Abfragen nicht alle Spalten und Filter korrekt nutzten.

### Lösung
- Datenbankabfragen wurden überarbeitet, um alle relevanten Felder abzurufen.
- Debugging für `Menu.js` und die Filter-Logik in `page.js` implementiert.
- Alle Jahreszeiten und Jahre werden jetzt korrekt angezeigt und Einträge geladen.

**Debugging-Logik in `Menu.js`:**
```javascript
console.log("Gefilterte Einträge:", data);
if (error) {
  console.error("Fehler beim Filtern der Daten:", error);
}
```

---

## **Fazit**
### Zusammenfassung der erreichten Ergebnisse:
1. Die separate Tabelle `menue` wurde überflüssig gemacht, indem `season` und `year` in der `posts`-Tabelle integriert wurden.
2. Automatische Extraktion der Jahreszeiten und Jahre aus dem `created_at`-Datum hat die Datenpflege erheblich erleichtert.
3. Das Menü zeigt jetzt korrekt alle Jahreszeiten und Jahre ohne Duplikate an.
4. Performance-Optimierungen für Bilder und Videos führen zu schnelleren Ladezeiten.
5. Fehler im Modal und in der Galerie wurden behoben, was die Benutzererfahrung verbessert hat.

### Nächste Schritte:
- Weitere Optimierung der SQL-Queries für große Datenmengen.
- Hinzufügen eines Filters für mehrere Jahreszeiten gleichzeitig.
- Testen der Performance in einer Produktionsumgebung.
