Behavioural Design Patterns:

- Strategy design pattern: MainActivity, SettingsActivity and WidgetConfigureActivity are subclasses of the SimpleActivity and part of a Strategy pattern design.

- State design pattern: MainActivity, SettingsActivity and WidgetConfigureActivity, MyWidgetProvider,  all share the State design pattern as they contain state functions such as onCreate(), onResume(), onPause(), on*[certain state]*.

Creational Design Patterns:

- Factory Method design pattern: All operation classes in the operation package override the same function from the Operation interface. They are used by the OperationFactory class. They don't contain constructor. These factory methods are useful because there are many operations and they can be used at any given time as the type of the operation is only determined at run-time.

Structural Design Patterns:

- Bridge design pattern: The bridge pattern is used for the class Calculator by the CalculatorImpl and MyWidgetProvider class which overrides its functions.

Anti patterns:

- Constant interface pattern in helpers package