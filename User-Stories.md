## Product System

### Requesitos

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

    -Flow in\[\]

    -Flow out\[\]

    -double mci

    +String setName(String name)

    +void getName()

    +double setMci(double mci)

    +double getMci(double mci)

    +Flow setIn(Flow in)

    +void getIn()

    +Flow setOut(Flow out)

    +void getOut()

}

class Flow{

    -String flowName

    -FlowCategory category

    -double qtd

    -Unity unity

    -double cost

    +String setFlowName(String name)

    +void getFlowName()

    +FlowCategory setCategory(FlowCategory category)

    +void getFlowCategory()

    +double setQtd(double qtd)

    +void setQtd()

    +Unity setUnity(Unity unity)

    +void getUnity()

    +double setCost(double cost)

    +void getCost()

    +String toString()

}

enum Unity{

}

enum FlowCategory{

}

class AglomeratedProcess{

    -String name

    -Process list\[\]

    -double mci

    +String setName(String name)

    +void getName()

    +Process addProcess(Process process)

    +Process removeProcess(Process process)

    +Process editProcess(Process process)

    -int findProcess(Process process)

    +Process seeProcess(Process process)

    +String toString()

}

class ProcessList{

    -Process list\[\]

    +Process addProcess(Process process)

    +Process removeProcess(Process process)

    +Process editProcess(Process process)

    -int findProcess(Process process)

    +Process seeProcess(Process process)

    +String toString()

}

interface CirculatityInfo{

    +void sendList();

}

Process "1" o-- "1..\*" Flow

AglomeratedProcess "1" o-- "2..\*" Process

ProcessList "1" o-- "\*" Process

ProcessList "1" o-- "\*" AglomeratedProcess

Process --\>Unity

Process --\>FlowCategory

ProcessList --|\> CirculatityInfo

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

#### Calculadora de circularidade

* Nome do requisito: Resposta
  * ID: RF-3.1
  * Descrição: O sistema irá efetuar o cálculo do índice de circularidade para cada fluxo de input.
  * Prioridade: Essencial
  * Restrições: Deverá existir fluxos para concretização dos cálculos
  * Estado: Fixo
  * Verificação: Realizados os cálculos, os mesmos serão disponibilizados para a secção do Product System.
* Nome do requisito: Envio
  * ID: RF-3.2
  * Descrição: O sistema irá enviar os dados relativos aos resultados do cálculo da circularidade para a componente responsável pelo tratamento de dados.
  * Prioridade: Essencial
  * Restrições: Deverá existir cálculos
  * Estado: Fixo
  * Verificação: Verificando-se a existência de resultados, estes serão disponibilizados
* Nome do Requisito: Performance
  * ID: RNF-3.1
  * Descrição: Tempo de resposta no cálculo do índice de circularidade e envio dos resultados é realizado em menos de 1 segundo.
  * Prioridade: Essencial
  * Restrições:
  * Estado: Fixo
  * Verificação: