## Product System

### Requisitos

* Nome do requisito: Criação de um formulário para o user
  * Categoria: Product System
  * ID: RF-1.1
  * Descrição: Criar um formulário para que o user consiga registar processos, também vai permitir descrever os fluxos de entrada e saída
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: Para cada fluxo de entrada tem de haver pelo menos 1 fluxo de saída
  * Verificação: Depois do formulário ser preenchido verificasse que o processo foi criado
* Nome do requisito: Criação de processo e processos aglomerados
  * Categoria: Product System
  * ID: RF-1.2
  * Descrição: Sistema deverá permitir a criação de processos unitários e processos aglomerados.
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: -------
  * Verificação: Depois de ser criado será possível ver numa lista
* Nome do requisito: Criação de fluxos
  * Categoria: Product System
  * ID: RF-1.3
  * Descrição: Sistema deverá permitir a criação de fluxos e conseguir também anexá-los a processo.
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: -------
  * Verificação: Depois de ser criado será possível ver numa lista
* Nome do requisito: Sistema de Conservação de Processos
  * Categoria: Product System
  * ID: RF-1.4
  * Descrição: Sistema deverá permitir guardar os processos criados num ficheiro
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: -------
  * Verificação: Após a criação, os processos conservados serão apresentados em uma lista para fácil consulta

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
    -Flow[] output
    -Flow[] input
    -int count

    +Flow addFlowOutput(Flow output)
    +Flow removeFlowOutput(String flowName)
    +Flow addFlowInput(Flow input)
    +Flow removeFlowInput(String flowName)
    +output[] getInputFlows()
    +input[] getOutputFlows()
    -expandCapacity()
    +int getCount()
    -int findInFlow(String flowName)
    -int findOutFlow(String flowName)

}
enum UnitTypeEnum{

}
enum FlowCategory{

}
class AggregatedProcess{
    -UnitaryProcess[] container
    -int count


    +Process addUnitaryProcess(UnitaryProcess process)
    +Process removeUnitaryProcess(String unitaryName)
    +int getNProcesses();
    +Process[] getContainer();
    -expandCapacity()
    -findUnitaryProcess(String name)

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
    -Product[] list
    -String name
    -int count

    +String setName(String name)
    +void getName()
    +int getCount()
    +Product addProduct(Product product)
    +Product removeProduct(String productName)
    -expandCapacity()
    -int findProduct(String name)
}

interface CirculatityInfo{
    ProductList[] sendList()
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