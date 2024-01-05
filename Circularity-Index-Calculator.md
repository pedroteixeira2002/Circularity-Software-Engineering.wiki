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
<td>Sistema deverá permitir a criação de materiais e o cálculo das variáveis necessárias para MCI </td>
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
<td>Sistema deverá para cada material calcular o seu MCI e o MCI total do processo</td>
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

    -nameMaterial:String
    -virginMaterial:double
    -recoveredMaterial:double
    -wasteOnRecycling:double
    -wasteTotal:double
    -wasteRadioactive:double
    -recycledMaterial:double
    -energyMain:double
    -energySecondary:double
    -wasteProduction:double
    -lifespan:double
    -usefulness:double
    -averageUsefulness:double
    -averageLifespan:double

    + access_methods()
    +getTotalWaste():double
    +getMass():double
    +getInputRecycled():double
    +getLifespan():double
    +getUsefulness():double
    +getfX():double
    +getLinearFlowIndex():double
    +getCircularityIndexP():double

}

class MaterialList{
    - Material:<List>
    - Process process

    -getMaterialName(Process p):List<String>
    -getVirginMaterial(String name,Process p):double
    -getRecoveredMaterial(String name,Process p):double
    -getRecycledWaste(String name,Process p):double
    -getRadioactiveWaste(String name,Process p):double
    -getRecycledMaterial(String name,Process p):double
    -getMainEnergy(String name,Process p):double
    -getSecondaryEnergy(String name,Process p):double
    -getWasteProduction(String name,Process p):double
    -Material createMaterial(String name,Process p):Material
    -createAllMaterials(Process p):Void
    +getMaterials():List<Material>
}

class ProductMci{
    -mciTotal(MaterialList materials):double
    +productmciTotal(Product product):void
    +ProductListMciTotal(ProductList productList):void
}


MaterialList -left-> ProductMci
MaterialList -right-> Material
@enduml

```