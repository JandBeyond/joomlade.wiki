## Grundsätzliches

Auf unserer [Video Seite](https://www.joomla.de/wissen/joomla-event-videos) haben wir die JAB, JDD & JDAT Videos eingebunden. Hier erkläre ich kurz was zu beachten ist wenn man das ganze machen möchte.

## Vorbereitungen

Den Benutzer Editor auf "Editor - None" setzen (wichtig)

## Technische Umsetzung

Die ganze Anwendung basiert auf com_content und dem Plugin plg_content_kickvlog. Das Plugin sorgt dafür das im Backend ein neuer Reiter `Youtube Vlog Params` angezeigt wird, wo die benötigen Infos eingetragen werden. 

### Kategorien

Es gibt 3 Beitrags Kategorien für jedes Event eine eigene:
- JoomlaDay Deutschland
- JandBeyond
- JoomlaDay Österreich 

### Frontend

Im Frontend werden die Videos in einem Kategorie Blog dargestellt.

## Ablauf

1. Wenn neue Videos veröffentlicht werden wird in der Regel auch eine "Alle Videos" Playlist angelegt. Alternativ einfach in die [zuletzt hinzugefügten Videos](https://www.youtube.com/user/jandbeyondev/videos) gucken.

2. Nun wird das erste Video geöffnet. Im URL sieht man den Parameter ?v= hinter diesem steht die eindeutige Video ID, diese kopieren

3. Einen neuen Beitrag anlegen und den Wert in das Feld `Youtube ID` (Tab: `Youtube Vlog Params`) einfügen.

3. Über dem Eingabefeld `Youtube ID` gibt es einen grünen Knopf `Hole Youtube Daten` den einmal drücken. Damit werden alle benötigten Daten von Youtube ausgelesen und eingefügt.

4. Jetzt das ganze noch eine Farbe geben bzw. eine Kategorisierung nach `Anfänger`, `Fortgeschrittener`, `Profi` und `Designer` geben. Diese Einstellung ist nur für die Farbwahl relevant damit man sich ein bisschen daran orientieren kann.

5. Als letzten schritt muss nur noch die Kategorie für den Beitrag hinzugefügt werden.

6. `Speichern & Neu` -> siehe 2.