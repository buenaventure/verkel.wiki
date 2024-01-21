Rezepte in Verkel kombinieren die Zutatenliste und das eigentliche Rezept in einem Fließtext. Dabei werden die Mengen für jede Kochgruppe direkt im Fließtext entsprechend hochgerechnet.

Formatiert wird mit Hilfe von [Markdown](https://www.markdownguide.org/basic-syntax/). Dabei wird jeder fett geschriebene Text (`**fett**`) als Zutat interpretiert. Das sieht dann z.B. so aus:

`Gib **20 g Butter** in die Pfanne.`

Die Zutat muss genau im Format
- Menge als Ziffern, optional deutsches Komma
- Leerzeichen
- Einheit, z.B. `g` oder `Stück`
- Leerzeichen
- Name der Zutat
- Verhalten bei Unverträglichkeiten in Klammern z.B.`(+vegan)`
angegeben werden.

Falls die Zutat richtig interpretiert wurde, erscheint sie nach dem Speichern des Rezepts oben in der Zutatenliste.
 
# Zutaten ersetzen

Zutaten können im Rezept so angegeben werden, dass sie entweder *nur* bei bestimmten Ernährungsweisen berechnet werden, oder auch bei bestimmten Ernährungsweisen wegfallen. Man kann z.B schreiben:

`Mit **20 g Reibekäse(-vegan)** bestreuen. Alternativ **5 g Hefeflocken(+vegan)** verwenden.` Dadurch werden bei veganer Ernährung Hefeflocken statt Reibekäse geplant. Man kann sogar Dinge wie `Zum Frühstück **100 ml Milch(-laktosefrei,-vegan)** oder **100 ml Milch, laktosefrei(-vegan,+laktosefrei) oder **100 ml Hafermilch(+vegan)**` formulieren.

Die Regel dahinter lautet, dass eine Zutat für eine Person genau dann geplant wird, wenn
- keines der angegeben Minusse zutrifft (bzw. die Zutat kein Minus `-` angegeben hat) **und**
- die Zutat kein Plus `+` angegeben hat *oder* mindestens eines der angegebene Plusse `+` zutrifft

## global ersetzen

Alternativ dazu, die Ersetzungen direkt im Rezept anzugeben, können diese auch global pro Zutat angelegt werden. Dazu müssen pro Zutat
die problematischen Ernährungsweisen angegeben werden. Falls diese dann zutreffen, werden wird die Zutat für die entsprechenden Personen automatisch nicht mitgeplant, ohne dass das explizit in jeden Rezept angegeben werden muss. Ein Ersatzprodukt kann man angeben, indem man in der Zutat unter "Neue Alternative anlegen" eine andere Zutat verknüpft. Das System nimmt die erstbeste Zutat aus den Alternativen (sortiert nach der Priorität), die nicht selbst auch problematisch ist.
Achtung, dadurch kann es vorkommen, dass es für manche gar keine passende Alternative gibt! Ob das ein Problem ist, kann man sich unter "Zutaten" -> "fehlende Alternativen" in einer Übersicht anschauen. Je nach Anzahl der Personen und Wichtigkeit der Zutat kann man dann entscheiden, ob man für einen Fall noch ein Ersatzprodukt finden muss.

### Beispiel
- Milch ist problematisch bei vegan und laktosefrei, Alternativen sind Sojamilch und Hafermilch
- Sojamilch ist problematisch bei Sojaunverträglichkeit
- Hafermilch ist problematisch bei Glutenunverträglichkeit

Falls jetzt jemand vegan ist und weder Soja noch Gluten veträgt, gibt es keinen passenden Milchersatz. Ob das bei euch ein Problem ist, müsst ihr selbst entscheiden.