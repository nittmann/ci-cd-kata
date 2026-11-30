# ci-cd-kata

**Refactoring der Ugly Trivia Kata (Java)**

Ziel war es, die Legacy-Klasse `Game` lesbarer und wartbarer zu machen, ohne das Verhalten zu ändern. Ich bin dabei in kleinen Schritten vorgegangen:

Jeder Schritt wurde commited, nachdem ein positiver Testlauf durchgeführt werden konnte.

1. **Magic Numbers entfernt:** Feste Werte wie Spielfeldgröße, benötigte Münzen zum Gewinnen und Anzahl der Kategorien habe ich durch Konstanten ersetzt. Den Spielerwechsel habe ich in die Methode `nextPlayer()` ausgelagert.
2. **Klasse `Player` extrahiert:** Statt der parallelen Arrays für Position, Münzen und Strafbank gibt es jetzt ein `Player`-Objekt mit `move()`, `addCoin()` und einem Penalty-Flag.
3. **Fragen zusammengefasst:** Die vier Fragenlisten liegen jetzt in einer Map mit der Kategorie als Schlüssel. Dadurch ersetzt in `currentCategory()` ein einfacher Lookup die lange if/else-Kette.
4. **`roll()` vereinfacht:** Die doppelten Zweige habe ich in der Methode `moveAndAsk()` zusammengeführt.
5. **`wasCorrectlyAnswered()` vereinfacht:** Die verschachtelten if/else-Blöcke habe ich reduziert und die gemeinsame Belohnungslogik in `rewardCurrentPlayer()` ausgelagert.
6. **Enum für Kategorien:** Ein `Category`-Enum (Pop, Science, Sports, Rock) statt String-Keys.
7. Cleanup: nicht mehr verwendete Code-Elemente wurden entfernt.

**Mögliche Verbesserungen**

- **Bekannte Bugs fixen:** Ein Spieler, der aus der Strafbank herauskommt, wird nie wirklich freigelassen, `inPenaltyBox` bleibt also `true`. Außerdem steht im Output noch der Tippfehler „corrent“, und die Gewinnprüfung ist immer noch invertiert. Ich würde jeden Bug einzeln mit einem eigenen Unit-Test beheben und danach den Golden Master bewusst neu aufnehmen.
- **Unit-Tests ergänzen:** Im Moment schützt nur der Golden-Master-Test den Code. Kleine Tests für `Player.move()`, `addCoin()`, die Kategorie-Zuordnung und die Strafbank-Regeln würden das Verhalten dokumentieren, und Fehler wären leichter zu finden.

- **Klasse `QuestionDeck` auslagern:** Sie würde die Fragen erzeugen und `nextQuestion(category)` bereitstellen. Dann kümmert sich `Game` nur noch um den Spielablauf.
- **Logik und Ausgabe trennen:** `Game` vermischt immer noch Spiellogik und Konsolenausgabe. Mit Domain Events oder einem Presenter könnte man die Regeln testen, ohne Text zu vergleichen.
- **Eingaben validieren:** Mindestens 2 Spieler voraussetzen, eventuell auch ein Maximum, und statt des `notAWinner`-Flags einen klaren Spielende-Zustand einführen.
- **Konfigurierbare Einstellungen:** Spielfeldgröße, Münzen zum Gewinnen und Anzahl der Kategorien könnten Parameter werden, um verschiedene Spielvarianten zu erlauben.
