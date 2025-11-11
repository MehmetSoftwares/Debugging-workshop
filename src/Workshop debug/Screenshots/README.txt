README

Før jeg overhovedet kunne begynde på workshoppen, måtte jeg installere JDK 17 og få IntelliJ til at bruge den rigtige version. Det lyder simpelt, men det føltes som en workshop i sig selv. Jeg lærte at skifte Java-version og justere Gradle JVM — noget jeg aldrig har prøvet før, men nu ved jeg præcis hvordan man gør.
I selve debug-delen brugte jeg flere teknikker:
1. Breakpoint + Debug: Sat et breakpoint og startede debugging (screenshot 1).
2. Step over / Step into: Navigerede rundt i koden og gik ind i metoder for at se hvad der skete (screenshot 2).
3. Evaluate Expression: Testede små dele af koden for at se hvad de returnerede. Jeg forventede at få 0 og 1, men fik kun 0 (screenshot 3).
4. Efter at tilføje +1 returnerede den korrekt både 0 og 1. Brugte derefter Step out til at hoppe tilbage.
5. Conditional breakpoint: Sat på linje 25, så programmet kun stopper når skibet er blevet ramt 3 gange, og så vises beskeden "Ship sunk!".
6. Exception breakpoint: Til sidst anvendte jeg et exception breakpoint for at fange en ArrayIndexOutOfBoundsException, hvilket gjorde det meget lettere at finde fejlen.
