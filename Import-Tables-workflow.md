```mermaid
graph TD
    List[Tables list] --> Unimported[Unimported tables]
    List --> Imported[Imported tables with blue tick]
    Unimported --> |Drag unimported to workspace| Import[show import form]
    Import --> I{Import}
    I --> |yes| Add[Added to workspace]
    I --> |no| D[Do not add]
    Add --> Imported
```