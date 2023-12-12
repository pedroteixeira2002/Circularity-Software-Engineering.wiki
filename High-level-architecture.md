
# Diagrama de Componentes

```plantuml
@startuml

component "Data Persistence" {

[CSVParser] --0)- [DataImport] : CSV Info

port " " as P1
[DataImport] --0)- P1 : FileData
port " " as P2
[DataExport] --(0- P2 : ChooseFilters

}

P1 --0)- [ProductSystem] : FileData
[ProductSystem]  --0)-- [CircularityIndexCalculator] : CircularityInfo

[ProductSystem] --0)-- [Filters] : ProductData
P2 --(0- [Filters] : ChooseFilters

artifact CSVFile 

[CSVParser] ..> CSVFile : use
[DataExport] ..> CSVFile : creates

[ProductSystem] -right-( UserInput

@enduml
```