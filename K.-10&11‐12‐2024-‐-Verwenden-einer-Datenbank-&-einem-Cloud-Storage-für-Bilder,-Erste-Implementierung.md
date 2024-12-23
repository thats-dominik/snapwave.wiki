## Tag 1: Einführung und erste Entscheidungen

### 1. **Projektstart und erste Anforderungen**
- Ziel: Erstellung einer Webanwendung mit einer dynamischen Galerie, die Bilder und Videos anzeigt.
- **Anforderung**: Speicherplatz für Medieninhalte (Bilder und Videos), Datenbankintegration für Metadaten (Titel, Beschreibung, URLs).
- **Technologien evaluiert**:
  - **Firebase**: Wegen einfacher Integration und bekanntem Ökosystem in Betracht gezogen.
  - **Cloudinary**: Spezialisiert auf die Verarbeitung und Speicherung von Medien.
  - **Supabase**: Open-Source-Alternative mit Datenbank und Storage-Funktionalität.

---

### 2. **Firebase-Test und Abbruch**
- Firebase wurde zuerst evaluiert.
  - Problem: **Kosten** für Storage und andere Premium-Features im "Blaze"-Tarif.
  - Entscheidung: Firebase wird verworfen.

---

### 3. **Test mit Cloudinary**
- Cloudinary für Bilder getestet.
  - **Setup**: Konto erstellt, Bilder hochgeladen, API-Key integriert.
  - **Probleme**:
    - Videospeicherung war kostenintensiv.
    - Zusätzliche Integration für Metadaten wie Titel und Beschreibung wäre nötig gewesen.

---

### 4. **Erster Wechsel zu Supabase**
- **Entscheidung**: Supabase wird aufgrund folgender Vorteile gewählt:
  - Kostenfrei im Grundtarif.
  - Unterstützt relationale Datenbanken (PostgreSQL).
  - Bietet "Buckets" für Medien-Storage.
- **Erste Einrichtung**:
  - Supabase-Projekt erstellt.
  - Verbindung zur Datenbank hergestellt.

---

## Tag 2: Vertiefung und Implementierung

### 1. **Initiale Datenbankeinrichtung**
- **Datenbank-Tabelle `posts`**:
  - Felder: `id`, `title`, `description`, `image_url`, `created_at`, `updated_at`.
  - Beispiel-Datensatz manuell hinzugefügt:
    - Titel: "AMG Lichter auf der Seite des Autos".
    - Beschreibung: "Die AMG Lichter auf der Seite der Tür entdeckt man häufig bei neueren AMG Modelle".
    - Bild-URL: Supabase Bucket-Link.

---

### 2. **Probleme mit Datenzugriff**
- API-Routen erstellt, um Daten aus der Tabelle `posts` zu lesen:
  - **Datei `route.js`**:
    - Funktion `GET` implementiert, um Inhalte von Supabase abzurufen.
    - Fehler: Rückgabe war `[]`, obwohl Daten vorhanden waren.
- **Lösung**:
  - Supabase-Policy: Öffentliche Leserechte für die Tabelle `posts` aktiviert.
  - Nach der Anpassung wurden Daten erfolgreich angezeigt.

---

### 3. **Integration von Supabase Buckets**
- **Bucket `snapwave-media`** erstellt:
  - Zweck: Speicherung und Abruf von Medieninhalten direkt aus Supabase.
- Ein Bild hochgeladen und in der Datenbank verlinkt.

---

### 4. **Tests und Debugging**
- Fehler: `.env.local` wurde nicht korrekt erkannt.
  - Lösung: Pfad und Variablen überprüft. Korrekt:
    ```env
    NEXT_PUBLIC_SUPABASE_URL=<deine-url>
    NEXT_PUBLIC_SUPABASE_ANON_KEY=<dein-key>
    ```
- Nach dem Fix wurde die Verbindung erfolgreich hergestellt.
- API `/api/test` lieferte korrekt:
  ```json
  [
    {
      "id": 1,
      "title": "AMG Lichter auf der Seite des Autos",
      "description": "Die AMG Lichter auf der Seite der Tür entdeckt man häufig bei neueren AMG Modelle",
      "image_url": "https://<bucket-url>/snapwave-media/amg.jpg",
      "created_at": "2023-08-08T20:41:42",
      "updated_at": null
    }
  ]
  ```

---

### 5. **Zusammenführung und erste Ausgabe**
- Frontend:
  - Galerie-Sektion in `page.js` so erweitert, dass Daten aus der API `/api/test` angezeigt werden:
    - Bilder und Metadaten (Titel, Beschreibung) dynamisch gerendert.
- **Fehler**:
  - API-Daten wurden anfangs nicht korrekt gerendert, da kein Zustand (`state`) im Frontend genutzt wurde.
- **Lösung**:
  - Zustand (`useState`) und Effekt-Hooks (`useEffect`) integriert:
    ```javascript
    import { useState, useEffect } from 'react';

    function Gallery() {
      const [posts, setPosts] = useState([]);

      useEffect(() => {
        fetch('/api/test')
          .then((response) => response.json())
          .then((data) => setPosts(data));
      }, []);

      return (
        <div className="gallery">
          {posts.map((post) => (
            <div key={post.id}>
              <img src={post.image_url} alt={post.title} />
              <h3>{post.title}</h3>
              <p>{post.description}</p>
            </div>
          ))}
        </div>
      );
    }
    ```

---

## Zusammenfassung der Fortschritte
1. **Supabase erfolgreich integriert**:
   - Datenbank und Buckets eingerichtet.
   - API-Routen für Datenzugriff erstellt.
   - Policies zur öffentlichen Nutzung konfiguriert.

2. **Cloudinary reduziert auf Videos**:
   - Entscheidung: Bilder werden über Supabase verwaltet.

3. **Dynamische Galerie**:
   - Frontend aktualisiert, um Daten aus der Supabase-Datenbank zu rendern.

---

## Nächste Schritte
1. **Erweiterung der Galerie**:
   - Unterstützung für Videos (über Cloudinary).
   - Filter- und Sortierfunktionen für Inhalte.

2. **Post-Formular**:
   - Upload-Formular für neue Beiträge (Titel, Beschreibung, Bild/Video).

3. **Styling**:
   - Galerie und Bilder besser mit TailwindCSS gestalten.

4. **Fehlerbehandlung**:
   - Verbesserte Logs und Fehleranzeigen im Frontend.
