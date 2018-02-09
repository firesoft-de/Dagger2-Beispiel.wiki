
# Was ist Dependency Injection (DI)?

Dependency Injeciton oder kurz DI bezeichnet den Vorgang Abhängigkeiten in Klassen einzuspeisen. Als Beispiel lässt sich der folgende Fall anführen:

Für die Durchführung einer Aufgabe benötigt die Klasse `Manager` die Methode `doImportantWork()` der Klasse `SupportClass`. Weil diese Methode allerdings einen internen Zähler besitzt, welcher die Aufrufe der Methode loggt, kann diese Methode nicht als statisch definiert werden. Denkbar ist auch jede andere Form von internen Variablen wie Pfade, URL's oder ähnlichem. 

Es wäre jetzt möglich die Abhängigkeiten manuell zu verwalten. Dies kann jedoch schnell sehr aufwendig und unübersichtlich werden. Ein gutes Negativbeispiel ist in einem anderen Repository von mir enthalten (siehe [SettingsFragment.java](https://github.com/firesoft-de/Digitale-Taschenkarte-Fahrzeugbeladung/blob/2a04b83b467afc22db50ebfbbc75a5d79cc80b54/DiTaKa/app/src/main/java/dresden/de/digitaleTaschenkarteBeladung/fragments/SettingsFragment.java)). Dort wird die benötigte Variable 

(42) `PreferencesManager preferencesManager` 

manuell über die MainActivity abgerufen 

(56) `preferencesManager = activity.pManager`.

Einfacher ist es, die Abhängigkeiten mittels Dagger2 durchzuführen.

# Was macht Dagger?

Mithilfe der Informationen, welche der Programmierer Dagger zur Verfügung stellen muss, generiert es Code. Dieser übernimmt komplett das Einsetzen von Abhängigkeiten (also bspw. Klasseninstanzen) in eine andere Klasse. 

Als Programmierer muss ich mir dann keine Gedanken mehr machen, wie ich bspw. eine Instanz von `SupportClass` in meine `Manager` Klasse einbringen kann.

# Wie macht Dagger das?

Dagger braucht grundsätzlich nur eine Klasse und ein Interface sowie die Annotation `@Inject` für die DI. 

## Component Interface

## Module Klasse

## Eigene Application Klasse

Um das entstehende Dagger Gebilde aber vernünftigt in allen Subklassen (die Zugriff auf `getApplication` habe) instanzieren zu können, braucht es noch eine weitere Klasse. Diese erweitert die `Application` Klasse von Android mit einer Instanzierung der, von Dagger erstellten, Implementierung auf Basis unserers Component Interface. Zusätzlich wird noch eine Methode benötigt um diese Instanz an alle weiteren Klassen zu verteilen, damit diese für sich eine Injection "beantragen" können.


https://github.com/firesoft-de/Dagger2-Beispiel/blob/e4f4434b93c4d8ee481ff2eb294e778a58438c56/app/src/main/java/dagger2/firesoft/de/dagger_DI/ApplicationDI.java#L9-L46