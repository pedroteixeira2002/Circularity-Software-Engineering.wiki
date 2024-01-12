## Product System

### Requisitos

<table>
<tr>
<th>Nome Requisito</th>
<th>Categoria</th>
<th>ID</th>
<th>Descrição</th>
<th>Prioridade</th>
<th>Estado</th>
<th>Restrições</th>
<th>Verificação</th>
</tr>
<tr>
<td>Criação de flows</td>
<td>Product System</td>
<td>RF-1.1</td>
<td>Sistema deverá permitir a criação de fluxos</td>
<td>Essencial</td>
<td>Fixo</td>
<td>

---
</td>
<td>Depois de criado será possível ver numa lista</td>
</tr>
<tr>
<td>Criação de processo unitários</td>
<td>Product System</td>
<td>RF-1.2</td>
<td>Sistema deverá permitir a criação de Processos unitários que por sua vez deverá armazenar o fluxo input e output</td>
<td>Essencial</td>
<td>Fixo</td>
<td>Para cada fluxo de input deverá existir pelo menos 1 output</td>
<td>Depois de criado será possível ver numa lista</td>
</tr>
<tr>
<td>Criação de processo aglomerados</td>
<td>Product System</td>
<td>RF-1.3</td>
<td>Sistema deverá permitir a criação de Processos aglomerados</td>
<td>Essencial</td>
<td>Fixo</td>
<td>Para ser um processos aglomerado tem de existir pelo menos 2 unitários</td>
<td>Depois de criado será possível ver numa lista</td>
</tr>
<tr>
<td>Criação de produtos</td>
<td>Product System</td>
<td>RF-1.4</td>
<td>Sistema deverá permitir a criação de Produtos que deve armazenar os respetivos processos</td>
<td>Essencial</td>
<td>Fixo</td>
<td>É necessário ter um processo associado</td>
<td>Depois de criado será possível ver numa lista</td>
</tr>
<tr>
<td>Criação de uma lista de produtos</td>
<td>Product System</td>
<td>RF-1.5</td>
<td>Sistema deverá permitir a criação de uma lista de Produtos que irá armazenar 1 ou mais produtos</td>
<td>Essencial</td>
<td>Fixo</td>
<td>

---
</td>
<td>Deve ser possível exportar a lista</td>
</tr>
</table>

### Design

```plantuml
@startuml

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
MJ
}

class AggregatedProcess{
    -container : List<UnitaryProcess>
    +findUnitaryProcess(int id) : int
    +addUnitaryProcess(UnitaryProcess un) : UnitaryProcess
    +removeUnitaryProcess(int id) : UnitaryProcess
    +getContainer() : List<UnitaryProcess>
}

UnitaryProcess -down-|> Process
AggregatedProcess -down-|>Process
Flow --> UnitType


UnitaryProcess "1" *-down- "1..*" Flow
AggregatedProcess "1..*" --right--- "2..*" UnitaryProcess
Product "1" *-- "0..1" UnitaryProcess
Product "1" *-- "0..1" AggregatedProcess
ProductList   "1"   -->   "0*"   Product

@enduml


```