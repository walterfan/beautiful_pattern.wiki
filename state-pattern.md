
# Example

```
@startuml
hide empty description
[*] --> Initialized
Initialized --> Planned: Plan
Initialized --> Started: Start
Initialized --> Initialized: Stop

Planned --> Planned: Plan
Planned --> Started: Start
Planned --> Initialized: Stop

Started --> Started: Plan
Started --> Started: Start
Started --> Stopped: Stop


Stopped --> Planned: Plan
Stopped --> Started: Start
Stopped --> Stopped: Stop


Stopped --> [*]
@enduml
```