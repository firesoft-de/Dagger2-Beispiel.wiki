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

Dagger braucht grundsätzlich nur eine Klasse (das Module) und ein Interface (die/das? Component) sowie die Annotation `@Inject` für die DI. 
 
## Component Interface

Dieses Interface sagt Dagger in welchen Klassen nach den @Inject Annotations gesucht werden soll. 

Im Beispiel wird dies durch die `ComponentDI` durchgeführt ([siehe ComponentDI.java](Dagger2-Beispiel/app/src/main/java/dagger2/firesoft/de/dagger_DI/ComponentDI.java )).

```java 
/**
 * In diesem Interface wird für den Dagger Pre-Prozessor definiert für welche Klassen er Methoden für die DI bereistellen soll.
 */
@Component(modules = {ModuleDI.class})
public interface ComponentDI {

    //Bedeutung: Implementiere eine Methode, die die in der Klasse ModuleDI bereitgestellten Elemente in die Klasse MainActivity injecten kann.
    void inject(MainActivity mainActivity);

    // Wir möchten auch etwas in ein Fragment injecten können
    void inject(SecondFragment secondFragment);

    // Und in einem anderen Fragment soll das auch möglich sein
    void inject(FirstFragment firstFragment);

    // Und wir werden wahrscheinlich in der Applicationklasse eine Injection brauchen
    void inject(ApplicationDI applicationDi);

}
```

Jetzt kann Dagger nach Codezeilen suchen in denen eine Injection vorgenommen werden muss. Um diese durchzuführen braucht Dagger allerdings eine Instanz des angefragten Objektes. Bis jetzt weiß Dagger aber noch nicht wirklich von wo es diese beziehen kann.

Um Dagger zu erklären woher die Objekte bezogen werden, wird die folgende Zeile benötigt:

```java 
@Component(modules = {ModuleDI.class})
```

Mit dieser Annotation weiß Dagger nun, dass die Objektinstanzen in der Klasse `ModuleDI` zu finden sind.

## Module Klasse

## Eigene Application Klasse

Um das entstehende Dagger Gebilde aber vernünftigt in allen Subklassen (die Zugriff auf `getApplication` habe) instanzieren zu können, braucht es noch eine weitere Klasse. Diese erweitert die `Application` Klasse von Android mit einer Instanzierung der, von Dagger erstellten, Implementierung auf Basis unserers Component Interface. Zusätzlich wird noch eine Methode benötigt um diese Instanz an alle weiteren Klassen zu verteilen, damit diese für sich eine Injection "beantragen" können.

Im Beispiel wird dies durch die `ApplicationDI` durchgeführt ([siehe ApplicationDI.java](Dagger2-Beispiel/app/src/main/java/dagger2/firesoft/de/dagger_DI/ApplicationDI.java)).

```java
/**
 * Eigene Application Klasse welche zusätzliche Methoden für die DI bereitstellt.
 * Dies ist notwendig, damit die getComponent Methode in den Activity und Fragment Klassen abgerufen werden kann
 */
public class ApplicationDI extends Application {

    // Um überhaupt erst etwas für die Injection zu haben, wird eine Instanz der ComponentDI benötigt. Den dort werden alle Dependencies definiert.
    private ComponentDI mComponent;

    /**
     * Beim Erstellen der Application wird diese Methode aufgerufen und die von Dagger implementierte Component wird initalisiert
     */
    @Override
    public void onCreate() {
        super.onCreate();

        mComponent = DaggerComponentDI
                .builder()
                .moduleDI(new ModuleDI(this))
                .build();

    }

    /**
     * Führt die Instanzierung der Component durch
     * @return Die Component
     */
    public ComponentDI getComponent() {

        // Falls noch keine Instanz vorhanden ist (was eigentlich der Fall sein sollte), muss diese erstellt werden
        if (mComponent == null) {

            // Component instanzieren
            mComponent = DaggerComponentDI.builder()
                    // Das Modul implementieren und mit den Basisabhängigkeiten versorgen (MainActivity)
                    .moduleDI(new ModuleDI(this))
                    .build();
        }

        return  mComponent;
    }
}
```