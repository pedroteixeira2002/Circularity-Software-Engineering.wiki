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
<td>Importação de produtos,processos e flows</td>
<td>Data Persistance</td>
<td>RF-3.1</td>
<td>Sistema deverá permitir a Importação de produtos, processos e flows</td>
<td>Essencial</td>
<td>Fixo</td>
<td>

---
</td>
<td>Todos os dados podem ser verficados no produto correspondente</td>
</tr>
<tr>
<td>Exportação de dados</td>
<td>Data Persistance</td>
<td>RF-3.2</td>
<td>Sistema deve permitir a exportação de dados para um ficheiro csv</td>
<td>Essencial</td>
<td>Fixo</td>
<td>

---
</td>
<td>A criação do ficheiro csv</td>
</tr>
</table>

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

ImportCsv -left->Row
ExportCsv -right->Row

@enduml
```