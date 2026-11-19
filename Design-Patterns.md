# Design Patterns Implemented

## Iterator
### Problem solved:
Each class listener provides a Data class containing three tree maps. The Iterator pattern simplifies the complex traversal process required for the individual tree maps. It forms the backbone of the getMetricValue method in TreeMapTraverser class, which locates and retrieves specific metrics within the final consolidated tree map that contains all tree maps from all class listeners. It does this by sequentially iterating through each nested tree map.

### Participants:
* **TreeMapTraverser (Client):** orchestrates the depth-first search across the consolidated tree map using the iterators.

* **DataContainer (Aggregate):** the interface that defines a standard method (getDataIterator()) which returns an iterator.

* **DataCollection (Concrete Aggregate):** a subclass that implements DataContainer and stores an adapter class with underlying tree maps.

* **DataIterator (Iterator):** an interface that defines the core iteration contracts (hasNext(), next()) for all subclasses.

* **ByKeyIterator (Concrete Iterator):** a subclass that implements DataIterator to traverse a tree map using its key set.

* **ByValueIterator (Concrete Iterator):** a subclass that implements DataIterator to traverse a tree map using its value set.

### How it works:
The ByKeyIterator and ByValueIterator accept an adapter class that wraps a specific tree map, providing standard iteration methods (hasNext() and next()) to identify and retrieve entries sequentially.
The TreeMapTraverser instantiates five DataCollection classes, each paired with a ByKeyIterator and ByValueIterator (10 iterators). These pairs facilitate traversal across every tier of the consolidated tree map (primary data class level, the Integer, Long, and Object tree map level, and the inner Long tree map level.
The traverser’s getMetricValue method performs a depth-first search across these levels, comparing a target key passed as a parameter against the keys of each tree map. If a match is found, it returns the respective value. If not, the method returns null.


### Benefits of the pattern:
* **Simplified Traversal Process:** The pattern greatly reduces the complexity of navigating the already complex multi-level nested tree structure.

* **Design Principles Compliance:** The pattern forces code to adhere to the Single Responsibility Principle (separating collection traversal logic from client logic) and the Open/Closed Principle (allows for new iteration strategies to be added without modifying existing traverser code).  

* **Dependency Inversion Principle:** Decouples the traversal tools from the complex implementations so changes to one structure do not break the other, making the system cleaner, more robust, and maintainable.

### Where to find code:
[Iterator classes](https://github.com/Rennatha778/comp3607_Group15/tree/main/src/main/java/plugin/Iterators/java)

## Adapter
### Problem solved:
Since ByKeyIterator and ByValueIterator classes cannot directly accept every specialized tree map type with varying value signatures, this design enables tree map instances with different value specifications to be passed cleanly into an iterator's constructor without violating type or syntax rules. Wrapping each TreeMap in a dedicated adapter allows the client and iterators to collaborate and share data safely.

## Participants:
* **TreeMapTraverser (Client):** This accepts the client interface so that it can receive and pass wrapped tree map instances for traversal.
* **AdapterInterface (Client Interface):** This interface defines the method that all subclasses must implement (getMap()).
* **DataAdapter (Concrete Adapter):** The concrete adapter that contains a specific tree map type which is accepted by the iterators.
* **IntAdapter (Concrete Adapter):** The concrete adapter that contains a specific tree map type which is accepted by the iterators.
* **LongAdapter (Concrete Adapter):** The concrete adapter that contains a specific tree map type which is accepted by the iterators.
* **TreeMapAdapter (Concrete Adapter):** The concrete adapter that contains a specific tree map type which is accepted by the iterators.

### How it works: 
Inside the TreeMapTraverser class, the getMetricValue method checks the consolidated tree map level by level. At each level, it instantiates the matching adapter class with that level's TreeMap. It then wraps the adapter in a concrete iterator and then uses that iterator to traverse through the entries.


### Benefits of the pattern:
* **Type-Safe Collaboration:** Allows distinct tree map types to be passed into an iterator's constructor safely without breaking syntax rules.
* **Open/Closed Principle & Scalability:** New adapter classes can be added to support additional tree map variations without altering existing class code or having to introduce a long parameter list and complex switch statement.

### Where to find code:
[Strategy classes](https://github.com/Rennatha778/comp3607_Group15/tree/main/src/main/java/plugin/Adapters/java)

## Strategy 
### Problem solved:
The Strategy pattern lets multiple report-generation approaches share a single invocation flow while abstracting away each format's implementation inside dedicated strategy classes for simplicity in the client and context classes.
### Participants:
* **MainExtensionPluginRunner (Client)**: This class instantiates the ReportGenerationContext class and passes in an intantiated concrete strategy.
* **ReportGenerationStrategy (Interface)**: This interface defines the report generation method that all implementing classes to inherit (generateReport()).
* **ReportGenerationContext (Context):** This context class stores a specific concrete strategy and inherits the createReport method which makes a call to the concrete stategy's generateReport method.
* **JSONFileGenerator (Concrete Strategy):** This concrete strategy implementations generates a JSON reports based on the tree map passed into it.
* **PDFFileGenerator (Concrete Strategy):** This concrete strategy implementations generates a PDF reports based on the tree map passed into.

### How it works:
The MainExtensionPluginRunner creates a ReportGenerationContext and passes in a concrete strategy (such as JSONFileGenerator or PDFFileGenerator). When the createReport method is called on the context class, with the consolidated tree map passed into it, the context delegates to its stored strategy's generateReport method which produces a report based on its internal logic and the tree map passed into it.

### Benefits:
* **Open/Closed Principle & Scalability:** New report formats can be added by creating a new ReportGenerationStrategy implementation without modifying existing context or client code.

* **Decoupling & Clarity:** Separates the logic for choosing and calling a specific report type from actual file specific formatting logic.


### Where to find code:
[Strategy classes](https://github.com/Rennatha778/comp3607_Group15/tree/main/src/main/java/plugin/FileGenerators/java)

## Facade 
### Problem solved:
Instead of cramming all plugin behavior into one large class with multiple responsibilities, the Facade pattern abstracts sub-functionality into dedicated classes and provides a single unified entry point. This is important as BlueJ interacts with main class intially. The MainExtensionPluginRunner implements BlueJ's Extension interface, making it BlueJ's first point of contact and the code's facade. It then delegates metric recording, analysis, and report generation to specialized subsystems.

### Participants:
* **MainExtensionPluginRunner (Facade):** This class serves as BlueJ's entry point to the extension and orchestrates program flow by calling subsystems when needed.
* **BlueJ Event Listener classes (Subsystem)**: These classes act as the subsystems that carry out specific metric recording and processing tasks.
* **ReportGenerators classes (Subsystem):** These classes act as the subsystems that carry out specific report generating and formating tasks. It also makes calls to other subsystems

### How it works:
BlueJ interacts with MainExtensionPluginRunner as the main extension entry point. As the session lifecycle persists, the facade initializes event listeners so that they can begin listening for events. At the end of the session, the facade gathers the tree maps populated with metric data from all the event listeners and passes them to the file generators in a createReport method call. The report generators may call other subsystems, as is the case with the PDFFileGenerator and TableGenerator classes.

### Benefits 
* **Modularity & Single Responsibility:** Splits distinct responsibilities across focused classes instead of concentrating everything in one bulky class.

* **Open/Closed Principle:** Allows additional subsystems to be introduced with minimal impact on existing subsystems, while the facade coordinates the new capabilities.

### Where to find code:
[Facade classes](https://github.com/Rennatha778/comp3607_Group15/tree/main/src/main/java/plugin)