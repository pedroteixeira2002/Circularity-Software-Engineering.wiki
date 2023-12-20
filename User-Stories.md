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

class Process{
    -int id
    -String name
    -double mci

    +String setName(String name)
    +void getName()
    +double setMci(double mci)
    +double getMci(double mci)
}
class Flow{
    -String FlowName
    -FlowCategory Category
    -double qtd
    -Unit unit
    -double cost

    +String setFlowName(String name)
    +void getFlowName()

    +FlowCategory setCategory(FlowCategory category)
    +String getCategory()

    +double setQtd(double qtd)
    +void getQtd()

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
    +Flow removeFlowOutput(Flow output)
    +Flow addFlowInput(Flow input)
    +Flow removeFlowInput(Flow input)
    +output[] getFlows()
    +input[] getFlows()
}


enum UnitTypeEnum{

}

enum FlowCategory{

}

class AglomeratedProcess{
    -UnitaryProcess[] container
    -int count


    +Process addProcess(Process process)
    +Process removeProcess(Process process)
    +int getNProcesses();
    +Process[] getContainer();

}
class Product{
    -String name
    -int lifespan
    -int productUsefulness
    -Process[] process

     +String setName(String name)
     +void getName()

    +int setLifespan(int tempoVida)
    +void getLifespan()

    +int setProductUsefulness (int utilidadeProd)
     +void getProductUsefulness()

    +Process addProcess(Process process)
    +Process removeProcess(Process process)
}

class ProductList{
    -Product[] list
    -String name
    -int count

    +String setName(String name)
    +void getName()
    +int getCount()
    +Product addProduct(Product list)
    +Product removeProduct(Product list)


}





UnitaryProcess --left--|> Process
AglomeratedProcess --left--|>Process
Flow  -up-> Unit
Flow -up-> FlowCategory


UnitaryProcess "1" --left--> "1..*"Flow
AglomeratedProcess "1" *-- "2..*" UnitaryProcess
Product "1" --> "0..*" Unitary
Product "1" --left--> "0..*" AglomeratedProcess
ProductList "1" -up-> "0..*" Product

@enduml

```