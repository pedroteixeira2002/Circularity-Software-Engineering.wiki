# Diagrama de Componentes

Diagrama de Componentes

```plantuml
@startuml

component "Data Persistence" {

[CSVParser] --left0)-- [DataImport] : CSV Info

port " " as P1
port " " as P2
port " " as P3
[DataImport] -left0)- P1 : FileData
[DataExport] -up(0- P2 : ProductData
[DataExport] -left(0- P3 : ProductData
}

P1 -up0)- [ProductSystem] : FileData
P2 -up(0- [CircularityIndexCalculator]  : ProductData
P3 -up(0- [ProductSystem] : ProductData

artifact CSVFileImport 
artifact CSVFileExport 

[CSVParser] ..> CSVFileImport : "uses"
[DataExport] --> CSVFileExport : "creates"

@enduml
```

# Diagrama de classes

Diagrama de classes

```plantuml
@startuml

class Row{
    -product : String
    -process : String
    -type : String 
    -flow : String
    -category : String
    -quantity : double
    -unity : String
    -cost : double
    acess_methods()
}
class ImportCsv{
    -filePath : String
    -list : List<Row>
    +importFlowsFromCSV(String filePath) : List<Row> 
    +getProcessNames() : List<String> 
    +createProcess(List<String> lista) : Product 
    +createUnitaryProcess(Product product) : void 
    +createAggregatedProcess(Product product) : void 
    +sendProduct() : Product 
}
class ExportCsv{
    -product : Product
    -materials : List<Material>
    -createMaterials : CreateMaterials
    -fileName : String
    +writeToCsv() : boolean
}

class ProductList{
    -list : List<Product>
    -name : String
    +setName(String name) : void
    +getName() : String
    +addProduct(Product product) : Product
    +getList() : Lis<Product>
    +removeProduct(String name) : Product
    +findProduct(String name) : int
}

class Product{
    -name : String
    -process : Process
    -mci : double
    +setName(String name) : void
    +getName() : String
    +getProcess() : Process
    +setProcess(Process process) : void
    +getMci() : double
    +setMci(double mci) : void
    }


abstract class Process{
    -{static} nextId : int
    -id : int
    -name : String
    +setName(String name) : void
    +getName() : String
    +getId() : int
    +{static}getNextId : int 
}
class Flow{
    -flowName : String
    -category : String 
    -quantity : quantity
    -unit : UnitType
    -cost : double
    +setFlowName(String flowName) : void
    +getFlowName() : String
    +setCategory(String category) : void
    +getCategory() : double
    +setQuantity(double quantity) : void
    +getQuantity() : double
    +setUnit(UnitType unit) : void
    +getUnit() : UnitType
    +setCost(double cost) : void
    +getCost() : double
}
class UnitaryProcess{
    -output : List<Flow>
    -input : List<Flow>  
    +addFlowOutput(Flow output) : Flow 
    +removeFlowOutput(String flowName) : Flow 
    +addFlowInput(Flow input) : Flow 
    +removeFlowInput(String flowName) : Flow
    +getInput() : List<Flow> 
    +getOutput() : List<Flow>  
    +int getCount()
    +findInFlow(String flowName) : int 
    +findOutFlow(String flowName) : int
}

enum UnitType{
KG
M J
}

class AggregatedProcess{
    -container : List<UnitaryProcess>
    +findUnitaryProcess(int id) : int
    +addUnitaryProcess(UnitaryProcess un) : UnitaryProcess
    +removeUnitaryProcess(int id) : UnitaryProcess
    +getContainer() : List<UnitaryProcess>
}

class Material{
    -nameMaterial : String
    -virginMaterial : double
    -recoveredMaterial : double
    -wasteOnRecycling : double
    -wasteTotal : double
    -wasteRadioactive : double
    -recycledMaterial : double
    -energyMain : double
    -energySecondary : double
    -wasteProduction : double
    -lifespan : double
    -usefulness : double
    -averageUsefulness : double
    -averageLifespan : double

    +access_methods()
    +getMass() : double
    +getInputRecycled() : double
    +getfX() : double
    +getLinearFlowIndex() : double
    +circularityIndex() : double
}

class MaterialList{
    #Material:<List>
    #Process process

    +getMaterialName(Process p) : List<String>
    #getVirginMaterial(String name,Process p) : double
    #getRecoveredMaterial(String name,Process p) : double
    #getRecycledWaste(String name,Process p) : double
    #getRadioactiveWaste(String name,Process p) : double
    #getRecycledMaterial(String name,Process p) : double
    #getMainEnergy(String name,Process p) : double
    #getSecondaryEnergy(String name,Process p) : double
    #getWasteProduction(String name,Process p) : double
}

class ProductMci{
    +{static}mciTotal(CreateMaterial materials) : double
    +{static}productmciTotal(Product product) : void
    +{static}productListMciTotal(ProductList products) : void
}

class CreateMaterial {
    #createMaterial(String name, Process p): Material
    #createAllMaterial(Process p): void
    +getMaterials(): List<Material>
}

ProductMci --> CreateMaterial
CreateMaterial --|> MaterialList
CreateMaterial -down-> Material

UnitaryProcess --|> Process
AggregatedProcess --|>Process
Flow --> UnitType
UnitaryProcess "1" *-- "1..*" Flow
AggregatedProcess "1..*" -- "2..*" UnitaryProcess
Product "1" *-- "0..1" UnitaryProcess
Product "1" *-- "0..1" AggregatedProcess
ProductList   "1"   -right->   "0*"   Product

ImportCsv -->Row
ImportCsv -- Process


Process "1" *--"1" MaterialList
MaterialList "1" *--left-- "1.." Material

@enduml
```