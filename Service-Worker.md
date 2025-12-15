# Offlinefähigkeit
Um zu gewährleisten das die Applikation offlinefähig ist, müssen alle Ressourcen (die offline verfügbar sein müssen) im service worker enthalten sein.
Der Service Worker wird in einer JavaScript Datei unter /service-worker.js definiert.

Die Variable _FILES_TO_CACHE_ enthält dabei alle nötigen Ressourcen als Link.

Als Ressourcen zählen: HTML Files, JavaScript Files, CSS Files, Bilder, externe Libraries. 

Wenn neue **Ressourcen hinzu kommen**, sich der **Name ändert** oder alte **gelöscht werden**, dann muss dies entsprechend hier **angepasst werden**.

