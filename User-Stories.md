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
  * Verificação: Após a criação, os processos conservados serão apresentados em uma lista para fácil consulta.Design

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
    -String inFlowName
    -FlowCategory inCategory
    -double inQtd
    -Unity inUnity
    -double inCost

    -String outFlowName
    -FlowCategory outCategory
    -double outQtd
    -Unity outUnity
    -double outCost

    +String setInFlowName(String name)
    +String setOutFlowName(String name)
    +void getInFlowName()
    +void getOutFlowName()

    +FlowCategory setInCategory(FlowCategory category)
    +FlowCategory setOutCategory(FlowCategory category)
    +String getInCategory()
    +String getOutCategory()

    +double setInQtd(double qtd)
    +double setOutQtd(double qtd)
    +void getInQtd()
    +void getOutQtd()

    +Unity setInUnity(Unity unity)
    +Unity setOutUnity(Unity unity)
    +void getInUnity()
    +void getOutUnity()

    +double setInCost(double cost)
    +double setOutCost(double cost)
    +void getInCost()
    +void getOutCost()
    
}


class Unitary{
    -Flow[] flow
    -int count

    +Flow addFlow(Flow flow)
    +Flow removeFlow(Flow flow)
    +Flow[] getFlows()
}


enum Unity{

}

enum FlowCategory{

}

class Aglomerated{
    -Unitary[] container
    -private int count


    +Process addProcess(Process process)
    +Process removeProcess(Process process)
    +int getNProcesses();
    +Process[] getContainer();

}

class ProcessList{
    -Process[] list
    -String name
    -int count
    
    +String setName(String name)
    +void getName()
    +Process addProcess(Process process)
    +Process removeProcess(Process process)
    +int getCount()


}

interface CirculatityInfo{
    +Process[] sendList();
}



Unitary --left--|> Process
Aglomerated --left--|>Process
Flow  -up-> Unity
Flow -up-> FlowCategory
ProcessList .down.|>CirculatityInfo

Unitary "1" --left--> "1..*"Flow
Aglomerated "1" *-- "2..*" Unitary
ProcessList "1" --> "0..*" Unitary
ProcessList "1" --left--> "0..*" Aglomerated


@enduml
```

#### Data Persistence

* Nome do requisito: Importação de dados
  * ID: RF-2.1
  * Descrição: Sistema deverá permitir a importação de processos a partir de um ficheiro .csv.
  * Prioridade: Essencial
  * Restrições: Ficheiro deverá ser do tipo .csv
  * Estado: Fixo
  * Verificação: Após importação, a informação importada deverá ser apresentada ao utilizador.
* Nome do requisito: Exportação de relatório
  * ID: RF-2.2
  * Descrição: Sistema deverá permitir exportar um relatório com todos os processos, fluxos e cálculo de circularidade associados a um produto ou serviço.
  * Prioridade: Essencial
  * Restrições: Só importa se o cálculo da circularidade estiver correto.
  * Estado: Fixo
  * Verificação: Após exportação, um ficheiro deverá ser criado com o relatório pretendido.

### Design

```plantuml
@startuml

class DataPersistence {
    -csvParser : CsvParser
    -yamlExporter : YamlExporter
    +setDataParser(csvParser : CsvParser) : void
    +setDataExporter(yamlExporter : YamlExporter) : void
    +processData(filePath: String) : void
    +exportData(externalData: List<String[]> : void
}


class CsvParser{
    -filePath : String
    +CsvParser(filePath: String)
    +getFilePath()
    +setFilePath(filePath : String)
    +parse() : List<String[]>
}

class YamlExporter {
    +YamlExporter(filePath: String)
    +getFilePath() : String
    +setFilePath(filePath : String)
    +export(data : List<String[]>:void)
}


DataPersistence ..> CsvParser
DataPersistence ..> YamlExporter

@enduml
```

#### Calculadora de circularidade

* Nome do requisito: Cálculo da Circularidade
  * ID: RF-3.1
  * Descrição: O sistema deverá efetuar o cálculo do índice de circularidade para cada fluxo de circularidade.
  * Prioridade: Essencial
  * Restrições: Deverá existir fluxos para concretização dos cálculos
  * Estado: Fixo
  * Verificação: Realizados os cálculos, eles serão disponibilizados para a secção do Product System.

### Design

```plantuml
@startuml
 class CircularityCalculator{
    - virginMaterials: double
    - recycledMaterials: double
    - recoveredRecycledMaterials: double
    - wasteToObliterate: double
    - wasteOnRecycling: double
    - wasteOnSecondLife: double
    - energyNeededForMainMaterials: double
    - energyNeededForSecondaryMaterials: double
    - lifespan: double
    - productUsefulness: double
    - recycledMaterialsTotal: double
    - massOfProduct: double
    - averageUsefulnessOfProduct: double
    - averageLifespanOfProduct: double
    +getVirginMaterials(): double
    +setVirginMaterials(virginMaterials: double): void
    +getRecycledMaterials(): double
    +setRecycledMaterials(recycledMaterials: double): void
    +getRecoveredRecycledMaterials(): double
    +setRecoveredRecycledMaterials(recoveredRecycledMaterials: double): void
    +getWasteToObliterate(): double
    +setWasteToObliterate(virginMaterials: double, recoveredRecycledMaterials: double): void
    +getWasteOnRecycling(): double
    +setWasteOnRecycling(wasteOnRecycling: double): void
    +getWasteOnSecondLife(): double
    +setWasteOnSecondLife(wasteOnSecondLife: double): void
    +getEnergyNeededForMainMaterials(): double
    +setEnergyNeededForMainMaterials(energyNeededForMainMaterials: double): void
    +getEnergyNeededForSecondaryMaterials(): double
    +setEnergyNeededForSecondaryMaterials(energyNeededForSecondaryMaterials: double): void
    +getLifespan(): double
    +setLifespan(lifespan: double): void 
    +getProductUsefulness(): double
    +setProductUsefulness(productUsefulness: double): void
    +getRecycledMaterialsTotal(): double
    +setRecycledMaterialsTotal(recoveredRecycledMaterials: double, recycledMaterials: double): void
    +getMassOfProduct(): double
    +setMassOfProduct(virginMaterials: double, recycledMaterialsTotal: double): void
    +getAverageUsefulnessOfProduct(): double
    +setAverageUsefulnessOfProduct(averageUsefulnessOfProduct: double): void
    +getAverageLifespanOfProduct(): double
    +setAverageLifespanOfProduct(averageLifespanOfProduct: double): void
    +{static}calculateCircularity(): double
    -linearFlowIndex(virginMaterials: double, recoveredRecycledMaterials:double,massOfProduct: double, wasteOnSecondLife: double, wasteOnRecycling: double): double
    -usefulnessFactor(averageUsefulnessOfProduct: double, averageLifespanOfProduct: double,lifespan: double, productUsefulness: double): double

}
interface Calculator {
    calculateCircularity(): double
}
CircularityCalculator <|.. Calculator: realization
@enduml
```