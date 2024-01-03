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

    -materialName:String
    -materialVirgem:double
    -materialRecuperado:double
    -wasteReciclagem:double
    -wasteTotal:double
    -wasteRadiotivo:double
    -materialReciclado:double
    -energiaPrincipal:double
    -energiaSecundaria:double
    -wasteProducao:double
    -inputReciclado:double
    -massa:double
    -tempoVida:double
    -utilidade:double
    -x:final double
    -fx:final double
    -lfi:double
    -mcip:double
    -mciTotal:double

    + access_methods()

}
class MaterialCalculator{
    - Material:<List>

    +addMaterial(Material material):Material
    +removeMaterial(Material material):Material
    +getFlows(Produto prod):<List>
    +createMaterials(FlowsList flowList):void
    +calculateCircularity():void
}

class Calculate{
    +calculteMciTotal(ListaMaterial lista):double
    +calculateLfi(ListaMaterial lista):double
    +calculateMcip(ListaMaterial lista):double
}


MaterialCalculator -left-> Calculate
MaterialCalculator -right-> Material
@enduml
```