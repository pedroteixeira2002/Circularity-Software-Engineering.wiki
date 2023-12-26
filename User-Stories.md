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
abstract class Process{
    -int id
    -String name

    +String setName(String name)
    +void getName()
}
class Flow{
    -String FlowName
    -FlowCategory Category
    -double quantity
    -Unit unit
    -double cost

    +String setFlowName(String name)
    +void getFlowName()

    +FlowCategory setCategory(FlowCategory category)
    +String getCategory()

    +double setQuantity(double quantity)
    +void getQuantity()

    +Unit setUnit(Unit unit)
    +void getUnit()

    +double setCost(double cost)
    +void getCost()

}
class UnitaryProcess{
    -List<Flow> output
    -List<Flow> input
    -int count

    +Flow addFlowOutput(Flow output)
    +Flow removeFlowOutput(String flowName)
    +Flow addFlowInput(Flow input)
    +Flow removeFlowInput(String flowName)
    +List<Flow> getInputFlows()
    +List<Flow> getOutputFlows()
    +int getCount()
    -int findInFlow(int id)
    -int findOutFlow(int id)

}
enum UnitTypeEnum{

}
enum FlowCategory{

}
class AggregatedProcess{
    -List<UnitaryProcess> container
    -int count


    +UnitaryProcess addUnitaryProcess(UnitaryProcess process)
    +UnitaryProcess removeUnitaryProcess(int id)
    +int getCount();
    +List<UnitaryProcess> getContainer();
    -findUnitaryProcess(int id)

}
class Product{
    -String name
    -int lifespan
    -int productUsefulness
    -Process process

     +String setName(String name)
     +void getName()

    +int setLifespan(int lifespan)
    +void getLifespan()

    +int setProductUsefulness (int productUsefulness)
    +void getProductUsefulness()

    +void getProcess()
    +Process setProcess(Process process)


}

class ProductList{
    -List<Product> list
    -String name
    -int count

    +String setName(String name)
    +void getName()
    +int getCount()
    +Product addProduct(Product product)
    +Product removeProduct(String productName)
    -int findProduct(String name)
}

interface CirculatityInfo{
    List<ProductList> sendList()
}
UnitaryProcess -down-|> Process
AggregatedProcess -down-|>Process
Flow  -down-> UnitTypeEnum
Flow -down-> FlowCategory


UnitaryProcess "1" *-down- "1..*" Flow
AggregatedProcess "1..*" --right--- "2..*" UnitaryProcess
Product "1" *-- "0..1" UnitaryProcess
Product "1" *-- "0..1" AggregatedProcess
ProductList   "1"   -->   "0*"   Product
ProductList .down.|>CirculatityInfo

@enduml


```