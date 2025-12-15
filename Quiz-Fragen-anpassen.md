# Quiz Fragen anpassen

In der HTML-Datei des entsprechenden Chapters muss die Stelle gesucht werden, an der das Quiz eingefügt ist.

-> Das Quiz sieht im HTML beispielsweise wie folgt aus:
```html
<div class="npc-container">
  <img src="../images/NPC.png" alt="Prof. Qubitnik">
  <div class="speech-bubble">
    <p>
      Wenn das Qubit auf der Bloch-Kugel genau zwischen Nord- und Südpol liegt,
      also eine gleichmäßige Superposition aus |0⟩ und |1⟩ ist –
      was bedeutet das für die Messwahrscheinlichkeit?
    </p>
    <label>
      <select id="bloch-mid-equator">
        <option disabled selected>-- Wähle eine Antwort --</option>
        <option>Das Qubit wird immer als |0⟩ gemessen.</option>
        <option>Das Qubit wird immer als |1⟩ gemessen.</option>
        <option>Das Qubit wird zu 50 % als |0⟩ und zu 50 % als |1⟩ gemessen.</option>
        <option>Das Qubit kann nicht gemessen werden.</option>
      </select>
    </label>
  </div>
</div>
```
Tipp: Suche in der HTML-Datei bspw. nach **SELECT**, dann werden alle Stellen mit Quiz Abfragen markiert.

1. Passe den Text zwischen den _<option>_-Tags an.
2. **Wichtig: Dieser Schritt ist nötig, wenn die richtige Antwortmöglichkeit angepasst wurde!**
   Kopiere die ID im `<select>`-Tag und suche in der Datei /js/quizQuestions.js nach dieser ID. (Es muss einen Treffer geben.)
   Das sieht bspw. wie folgt aus:
   `setupQuiz("quiz-phase-flip", "Pauli-Z-Gatter");`
   Kopiere die veränderte richtige Antwort an die Stelle an der davor die alte richtige Antwort stand.
   `setupQuiz("<ID>", "<HIER MUSS DIE NEUE RICHTIGE ANTWORT STEHEN>");`

# Quiz Frage hinzufügen
Quizfragen sind wie im folgenden Codeabschnitt in das HTML eingebettet.
```html
<div class="npc-container">
  <img src="../images/NPC.png" alt="Prof. Qubitnik">
  <div class="speech-bubble">
    <p>
      Wenn das Qubit auf der Bloch-Kugel genau zwischen Nord- und Südpol liegt,
      also eine gleichmäßige Superposition aus |0⟩ und |1⟩ ist –
      was bedeutet das für die Messwahrscheinlichkeit?
    </p>
    <label>
      <select id="bloch-mid-equator">
        <option disabled selected>-- Wähle eine Antwort --</option>
        <option>Das Qubit wird immer als |0⟩ gemessen.</option>
        <option>Das Qubit wird immer als |1⟩ gemessen.</option>
        <option>Das Qubit wird zu 50 % als |0⟩ und zu 50 % als |1⟩ gemessen.</option>
        <option>Das Qubit kann nicht gemessen werden.</option>
      </select>
    </label>
  </div>
</div>
```

1. In dem `<p>`-Tag kann eine Nachricht verfasst werden, die in der Sprechblase von Prof. Qubitnik angezeigt wird.
2. Die id im `<select>`-Tag muss unbedingt auf einen beliebigen Text (der noch nicht als id verwendet wird) umgeändert werden. 
3. In den `<option>`-Tags werden die Fragen beschrieben. (Eine davon sollte richtig sein!)
4. Anschließend wird noch die richtige Antwort festgelegt. Dafür muss in der Datei /js/quizQuestions.js die Methode setupQuiz(); wie folgt verwendet werden:
  Gehe dazu in der Datei nach ganz unten und füge folgende Zeile ein, ergänze dabei `<ID>` mit der im Schritt 2 festgelegten ID und `<RICHTIGE ANTWORT>` mit der richtigen Antwort, die in Schritt 3 im entsprechenden `<option>`-Tag definiert ist.
`setupQuiz("<ID>", "<RICHTIGE ANTWORT>");`
5. Abschließend muss die Gesamtanzahl an Quizfragen in dem aktuellen Kapitel definiert werden.
Das wird im `<body>`-Tag des aktuellen Chapter-HTML-Files gemacht.Der Tag sieht beispielsweise wie folgt aus. Bei data-questionsnumber muss die Anzahl der Quizfragen, die in Chapter gesetzt werden, angegeben werden.
`<body data-key="chapter0"
        data-questionsnumber="2">`