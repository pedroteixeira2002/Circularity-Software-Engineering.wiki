# Diagrama de Classes

```plantuml
@startuml diagrama classes

class Process{
    -int id
    -FlowCategory Lista[]
    -double lfi

    +double setlfi(double lfi);
    +doube getlfi(double lfi);
    + createProcess(id: int, lista: FlowCategory[], unity: UnityType, lfi: double): void


}
class FlowCategories{
-String inputFlowName
-String outputFlowName
-String outputCategory
-String outputCategory
-double inputQtd
-double outputQtd
-String inputUnit
-String outputUnit
-double inputPrice
-double outputPrice
-UnityType unity


  +UnityType setUnity(UnityType type);
  +UnityType getUnity();
  + getInputFlowName()
  + setInputFlowName(String inputFlowName)
  + getOutputFlowName()
  + setOutputFlowName(String outputFlowName)
  + getInputCategory()
  + setInputCategory(String inputCategory)
  + getOutputCategory()
  + setOutputCategory(String outputCategory)
  + getInputQtd()
  + setInputQtd(double inputQtd)
  + getOutputQtd()
  + setOutputQtd(double outputQtd)
  + getInputUnit():
  + setInputUnit(String inputUnit)
  + getOutputUnit()
  + setOutputUnit(String outputUnit)
  + getInputPrice()
  + setInputPrice(double inputPrice)
  + getOutputPrice()
  + setOutputPrice(double outputPrice)
}
/'isto e por exemplo o que e dado no encunciado ao receber de input cascalho 
    que e de categoria Recurso/solo tem de dar um output de Material Virgem
    e o mesmo para os restantes campos'/

class AgregatedProcess{
    -int id
     -processArray: Process[]
      
    +AggregatedProcess(processArray)
    +getProcessArray():
    +addProcess(process);
    +removeProcess(process);
    +findProcess(process);
    +editProcess(process);

}
/' A classe AgregatedProcess e para o caso de processos agregados em que por 
exemplo tem processo de producao e transporte assim eles ficam juntos como
um unico process agregado'/

class ProcessList{
    -process: Process[]

    +addProcess(process);
    +removeProcess(process);
    +findProcess(process);
    +editProcess(process);
}


class CSVParser{
    String csvFile;
    +createProcess(ProcessList,csvFile);
}
/'A classe ProcessList e CsvParser e para ler o ficheiro Csv criar os processos
adicionar a lista de processos para depois conseguirmos usa-los e classe AgregatedProcessList
para armazenar os processos agregados'/


class CalculateCircularity{

    -calculateFX(Process process);
    -calculateLFI(Process process);
    +calculateMCI(Process process);
    -calculateFX(AgregatedProcess process);
    -calculateLFI(AgregatedProcess process);
    +calculateMCI(AgregatedProcess process);
}

/'esta parte nao tenho muita certeza mas na minha cabeca o que eu percebi é
que ou calculamos a circularidade de um processo ou de um aglomerado de processos,
como nao tenho certeza fica aqui a questao,de qql maneira usamos esta class para
defenir a circularidade ou de um processo ou de um aglomerado'/

class relatorio{

    +showAllProcess(ProcessList);
    +showProcess(Process);
    +showAgregatedProcess(AgregatedProcess process);
    +showAllAgregatedProcess(AgregatedProcessList);
}

class ExportToCsv{
    +exportAllProcess(ProcessList list)
    +exportALLAgregatedProcess(AgregatedProcess List);
    +exportProcess(Process process);
    +exportAgregatedProcess(AgregatedProcess process);
}


/'A classe relatorio mostra os resultados na consolo e a Export cria um ficheiro com 
os dados'/

AgregatedProcess "1" <|.."2..*" Process
ProcessList "1" o-- "1" CSVParser
ProcessList "1" o--"0..*" AgregatedProcess
ProcessList "1" o--"0.1" Process
relatorio --> ProcessList
CalculateCircularity --> Process
Process "1" o-- "1..*" FlowCategories
ExportToCsv --> ProcessList

@enduml
```

# Diagrama de Componentes

teste