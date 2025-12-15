Die Kapitel sind im Projekt unter /chapters/* zu finden.

# Neues Kapitel hinzufügen / löschen  
## Datei anlegen

Neue HTML Datei im Verzeichnis /chapters/ anlegen.

<img width="165" height="116" alt="image-2025-11-10_12-52-45" src="https://github.com/user-attachments/assets/ba9e0c8c-b14b-430d-b325-3ae761e143ba" />

Die HTML Datei nach dem Schema "chapter<ZAHL>.html" benennen.  
Ersetze <ZAHL> mit der nächsten aufsteigenden Zahl.

Folgende Variablen müssen bei Verwendung des Templates gesetzt werden:

Text | mit Wert ersetzen
-----|------------------
<CHAPTER_ZAHL> | Zahl des Kapitels einfügen e.g. 5
<ANZAHL_DER_QUIZZES_IM_KAPITEL> | Anzahl der Quizzes in dem Kapitel einfügen e.g. 3
<VORHERIGES_KAPITEL> | Name des vorherigen Kapitels e.g. chapter2.html
<NACHFOLGENDES_KAPITEL> | Name des nachfolgenden Kapitels e.g. chapter4.html

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TITEL</title>
  <link rel="stylesheet" href="../styles.css" />
</head>
<body data-key="<CHAPTER_ZAHL>"
        data-questionsnumber="<ANZAHL_DER_QUIZZES_IM_KAPITEL>">

<div class="side-menu" id="sideMenu">
  <button class="burger">☰</button>
  <a href="../index.html">🏠 Landing Page</a>
    <a id="level0" class="unlocked" href="../chapters/chapter0.html">Relevanz</a>
    <a id="level1" class="locked" href="#">Was ist ein Qubit?</a>
    <a id="level2" class="locked" href="#">Quantenschaltkreise</a>
    <a id="level3" class="locked" href="#">Anwendungsbeispiel Quantenschaltkreise</a>
    <a id="level4" class="locked" href="#">Level 4</a>
    <a id="level5" class="locked" href="#">Level 5</a>
</div>

<header>
  <button class="burger">☰</button>
  <h1>TITEL</h1>
    <div class="progress-header" id="progressHeader">
        <progress id="xp-bar" value="0" max="100"></progress>
        <span id="xp-text">0 / 100 XP</span>
    </div>
</header>

<main>
  


    <div class="chapter-nav">
        <a class="chapter-btn prev" href="../chapters/<VORHERIGES_KAPITEL>">
            ← Vorheriges Kapitel
        </a>
        <a class="chapter-btn next disabled"
           data-target="../chapters/<NACHFOLGENDES_KAPITEL>">
            Nächstes Kapitel →
        </a>
    </div>
</main>


<footer>
  &copy; 2025 Quantenreise · Erstellt für Bildungszwecke
</footer>

<script type="module">
    import { setupBurgerMenu } from "../js/burgerMenu.js";
    setupBurgerMenu();
</script>

<script type="module" src="../js/chapter1Quiz.js"></script>
<script type="module" src="../js/progressStorage.js"></script>
<script type="module">
    import { guardAccess } from "../js/levelLock.js";

    guardAccess("", "chapter0", 0);
</script>
<script type="module" src="../js/stickyHeaderProgressBar.js"></script>
<script type="module" src="../js/chapterNavigation.js"></script>

</body>
</html>
```


## LevelLock.js Logik verwenden

Damit das Kapitel automatisch durch levelLock.js geschützt ist, müssen folgende Schritte vorgenommen werden.

**LevelLock.js ist die JavaScript-Datei, die die Freischaltlogik der Kapitel beinhaltet.**
**Benutzende müssen erst ein Kapitel vollständig richtig bearbeiten, bevor das nächste Kapitel freigeschaltet wird.**

1. In der Datei levelLock.js (zu finden unter /js/levelLock.js) muss die Variable totalLevels um 1 erhöht werden.
2. In der Datei overallProgressBar.js (zu finden unter /js/overallProgressBar.js) muss die Variable chapters angepasst werden.  
   Füge nach dem gleichen Schema einen neuen Eintrag an:  
   { key: "chapter<ZAHL>", questions: <Anzahl der Quizfragen> }  
   Key beschreibt ist lediglich für die JavaScript Logik wichtig. Dieser sollte nach dem gleichen Schema wie die bestehenden gewählt werden (→ chapter<nächst höhere Zahl>). Questions ist die Anzahl der Quizfragen im Kapitel.  

   > Beispiel für das Hinzufügen von Kapitel 4 mit 3 Quizfragen
    Code vorher:
```js
    const chapters = [
        { key: "chapter0", questions: 2 },
        { key: "chapter1", questions: 5 },
        { key: "chapter2", questions: 5 },
        { key: "chapter3", questions: 4 }
    ];

```

     Code hinterher (in Zeile 5 wurde ein Komma am Ende hinzugefügt! In Zeile 6 wurde der neue Key und Questions definiert!):

```js
    const chapters = [
        { key: "chapter0", questions: 2 },
        { key: "chapter1", questions: 5 },
        { key: "chapter2", questions: 5 },
        { key: "chapter3", questions: 4 },
        { key: "chapter4", questions: 3}
     ];
```
3. Auf der neu erstellten HTML Seite muss guardAccess("", "", 0); angepasst werden.  
   Schreibe bei guardAccess("<vorheriges Kapitel>", "<aktuelles Kapitel>", <Anzahl der benötigten XP, standard ist 100>);  
   Beispiel für das Hinzufügen von Kapitel 5: guardAccess("chapter4", "chapter5", 100);

4. Auf der neu erstellten HTML Seite müssen die Metadaten die die HTML beschreiben angepasst werden.  
   Im body (sehr weit oben in der HTML Datei) steht folgendes:  
   `<body data-key="<Kapitel Key>", data-questionsnumber="<Anzahl der Quizfragen>">`  
   Ersetze die Werte <Kapitel Name> durch den Kapitel Key (den Key haben wir in Schritt 2 angelegt → er steht in overallProgressBar.js in dem neuen Eintrag hinter key:) und <Anzahl der Quizfragen> durch die Anzahl der Quizzes im Kapitel.  
   Beispiel für das Hinzufügen von Kapitel 5 auf dem bspw. 3 Quizzes sind:  
   `<body data-key="chapter5" data-questionsnumber="3">`

## Kapitelinhalt anpassen

Kapitelinhalte können im entsprechenden Kapitel unter /chapters/* angepasst werden.

Wenn Bilder hinzugefügt / entfernt werden, dann muss service-worker.js angepasst werden. Siehe dazu → [Service Worker](https://github.com/nadine-koch/QuBit/wiki/Service-Worker)

Für das entfernen / hinzufügen von Quizzes müssen folgende Schritte durchlaufen werden.
1. Auf der HTML Seite des Kapitels müssen die Metadaten angepasst werden.
   Passe dazu im Body Tag (e.g. `<body data-key="chapter<Zahl>" data-questionsnumber="<Zahl>">`) die Zahl hinter data-questionsnumber so an, dass sie die                  Anzahl der Quizfragen widerspiegelt. 
2. Öffne die Datei overallProgressBar.js (/js/overallProgressBar.js) und suche dort den Abschnitt, in dem alle Kapitel eingetragen sind:
```js
    const chapters = [
        { key: "chapter0", questions: 2 },
        { key: "chapter1", questions: 5 },
        { key: "chapter2", questions: 5 },
        { key: "chapter3", questions: 4 }
    ];
```

    Dort musst du bei dem Kapitel, das du bearbeitet hast, den Wert hinter questions: anpassen, damit er der neuen Anzahl an Quizfragen entspricht.
    Achte darauf, dass der key dem data-key des HTML-Body entspricht (siehe vorherigen Schritt), damit die Fortschrittsanzeige korrekt funktioniert