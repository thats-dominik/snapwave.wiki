## Tagesverlauf und Fortschritte

### 1. Scrambled Layout der Galerie
Am heutigen Tag wurde das ursprüngliche Ziel, die Galerie in ein **rechts-querformatiges und links-quadratisches** Layout aufzuteilen, überarbeitet. Stattdessen wurde eine **scrambled Version** implementiert, in der die Bilder in zufälliger und gemischter Reihenfolge dargestellt werden. Diese Änderungen führten zu einer dynamischeren und moderneren Ästhetik für die Galerie. 

<img width="20%" alt="Bildschirmfoto 2024-12-12 um 22 41 29" src="https://github.com/user-attachments/assets/7ba1de81-efaf-41c6-a24c-eb3f1e6e0efc" />



### 2. Fokus auf zukünftige Integration von Media Storage
Ein neues Ziel wurde formuliert: **Eigene Server für Media Storage** zu evaluieren. Dies dient dazu, mehr über Serverbetrieb und -konzepte zu lernen und die Effizienz im Projekt langfristig zu erhöhen. Es wurde entschieden, zukünftig:

- **Videos und hochauflösende Bilder** über den eigenen Server zu testen.
- Sich mit den technischen Grundlagen eines Servers wie Speicherverwaltung, Upload-Raten und Netzwerkoptimierung auseinanderzusetzen.

### 3. Anpassung der Galerie
Die Galerie wurde in ihrer Darstellung verbessert:
- Ein Scrambled Layout wurde eingeführt, das für ein zufälliges und dennoch ästhetisches Bildlayout sorgt.
- Abstände zwischen den Bildern wurden automatisch angepasst, um sicherzustellen, dass die Galerie unabhängig von der Bildgröße oder Textlänge sauber bleibt.

### 4. Erweiterung für zukünftige Funktionen
Es wurde eine Strategie entwickelt, Videos in das bestehende Design der Galerie zu integrieren. Hierfür werden Tests vorbereitet, die sowohl auf **Supabase Buckets** als auch auf einem zukünftigen eigenen Server durchgeführt werden sollen. 

### 5. Herausforderung: Dynamische Grössen
Die Herausforderung lag darin, das Scrambled Layout so zu gestalten, dass die Bildgrößen konsistent bleiben und dennoch der Eindruck einer zufälligen Anordnung erhalten bleibt. Nach einigen Iterationen wurde dieses Problem durch Anpassung der **CSS-Grid-Einstellungen** und des **Object-Fit**-Verhaltens der Bilder gelöst.

### 6. Integrieren eines Smoothen Fonts
Ich habe von Google-Fonts API eine tolle Schrift ausgewählt namens `Raleway` und habe die Titel "Bold" und die Texte mit "Light" signiert.

---

## Entscheidungen und Erkenntnisse

- **Scrambled Layout statt Layout-Trennung:** Das dynamische, zufällige Layout bringt mehr Flexibilität und visuelle Attraktivität in die Galerie.
- **Fokus auf eigenen Server:** Zukünftig sollen Videos und Bilder lokal gehostet werden, um Kosten zu sparen und die Kontrolle über die Daten zu verbessern.
- **Supabase bleibt für Prototyping:** Für die aktuelle Implementierung bleibt Supabase die Hauptlösung für Media Storage, bis die Servertests abgeschlossen sind.

---

## Nächste Schritte

- **Integration von Videos:** Tests zur nahtlosen Einbindung von Videos in die Galerie.
- **Eigener Server:** Einrichtung eines Servers zu Hause für Media Storage, um mehr über Serverarchitekturen zu lernen.
- **Performance-Optimierung:** Weiteres Tuning des Scrambled Layouts, um die Ladezeiten bei größeren Datenmengen zu optimieren.
