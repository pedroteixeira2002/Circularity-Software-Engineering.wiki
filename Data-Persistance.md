```plantuml
@startuml


class Row{
    -String product
    -String processo
    -String flowType
    -String flow
    -String category
    -double quantity
    -String unity
    -double cost;

    acess_methods();
}
class ImportCsv{
    -String filePath
    -List<Row> list

    +importRowsFromCSV(String name):List<Row> 
    +getProcessNames():List<String> 
    +createProcess(List<String> names):Product 
    +createUnitaryProcess(Product product):void 
    +createAggregatedProcess(Product product):void 
    +sendProduct():Product 

}
class ExportCsv{
    -Product product
    -List<Materials> list

    +writeToCsv(String fileName):void 

}
ImportCsv -left->Row
ExportCsv -right->Row




@enduml
```