## Circularity Index Calculator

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
<td>Criação de Materiais</td>
<td>Circularity Index Calculator</td>
<td>RF-2.1</td>
<td>Sistema deverá permitir a criação de materiais</td>
<td>Essencial</td>
<td>Fixo</td>
<td>

---
</td>
<td>Depois de criado será possível ver numa lista</td>
</tr>
<tr>
<td>Criação de listas de materiais</td>
<td>Circularity Index Calculator</td>
<td>RF-2.2</td>
<td>Sistema deverá permitir a criação de listas de materiais que por sua vez deverão armazenar os materiais de cada processo</td>
<td>Essencial</td>
<td>Fixo</td>
<td>

---
</td>
<td>

---
</td>
</tr>
<tr>
<td>Criação do cálculo</td>
<td>Circularity Index Calculator</td>
<td>RF-2.3</td>
<td>Sistema deverá para cada material calcular o seu LFI e MCI e o MCI total do processo</td>
<td>Essencial</td>
<td>Fixo</td>
<td>É necessário existir materiais</td>
<td>Os resultados serão associados aos produtos</td>
</tr>
</table>

### Design

```plantuml
@startuml

class Material{
 - nameMaterial: String
 - virginMaterial: double
 - recycledMaterial: double
 - recoveredRecycledMaterial: double
 - wasteToObliterate: double
 - wasteOnRecycling: double
 - wasteOnSecondLife: double
 - energyNeededForMainMaterial: double
 - energyNeededForSecondaryMaterial: double
 - productLifespan: double
 - productUsefulness: double
 - recycledMaterialsTotal: double
 - massOfProduct: double
 - averageUsefulnessOfProduct: double
 - averageLifespanOfProduct: double
 - usefulnessFactor: final double
 - linearFlowIndex: double
 - circularityIndex: double
 + access_methods()

}
class MaterialCalculator{
    - Material:<List>

    +getFlows(Product product):<List>
    +createMaterial():Material
    +addMaterial(Material material): boolean
    +calculateCircularity(List<Material> list) : void
}

class Calculations{
    +calculateCicularityIndexTotal(List<Material> list):double
    +calculateLinearFlowIndex(List<Material> list):double
    +calculateCircularityIndex(List<Material> list):double
}


MaterialCalculator -left-> Calculations
MaterialCalculator -right-> Material
@enduml
```