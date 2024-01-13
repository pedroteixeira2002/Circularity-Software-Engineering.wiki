# Diagrama de Componentes

```plantuml
Diagrama de Componentes
@startuml

component "Data Persistence" {

[CSVParser] -right0)- [DataImport] : CSV Info

port " " as P1
port " " as P2
[DataImport] --0)- P1 : FileData
[DataExport] -right(0- P2 : ProductData
}

P1 -up0)- [ProductSystem] : FileData
P2 -up(0- [CircularityIndexCalculator]  : ProductData
[ProductSystem]  -right0)- [CircularityIndexCalculator] : CircularityInfo




artifact CSVFile 
artifact newCSVFile

[CSVParser] ..> CSVFile : "uses"
[DataExport] --> CSVFile : "creates"

[ProductSystem] -up-( UserInput


@enduml
```