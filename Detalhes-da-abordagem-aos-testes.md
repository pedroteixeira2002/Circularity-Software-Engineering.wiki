# UnitaryProcess

#### addFlowOutput/addFlowInput

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Flow !=null` | `Flow = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Flow` | `!Flow` |
| Restrições | `-` | `-` |
| Resultado | `Flow adicionado a lista` | `Flow não adicionado a lista` |

#### removeFlowInput/removeFlowOutput

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Flow !=null` | `Flow = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Flow` | `!Flow` |
| Restrições | `Flow tem de existir` | `- - - - - - - - -` |
| Resultado | `Flow removido da lista` | `Flow não removido da lista` |

#### findInFlow/findOutFlow

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `flowName != null` | `flowName = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `String` | `!String` |
| Restrições | `Flow tem de existir` | `-` |
| Resultado | `Retorna a posiçao do flow` | `Não encontra a posição do flow` |

# AglomeratedProcess

#### addUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Unitary != null` | `Unitary = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Unitary` | `!Unitary` |
| Restrições | `-` | `-` |
| Resultado | `Unitary adicionado a lista` | `Unitary não adicionado a lista` |

#### removeUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Unitary != null` | `Unitary = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Unitary` | `!Unitary` |
| Restrições | `Unitary tem de existir` | `-` |
| Resultado | `Unitary removido da lista` | `unitary não removido do array` |

#### findUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `id != null` | `id = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `int` | `!int` |
| Restrições | `Unitary tem de existir` | `-` |
| Resultado | `Retorna a posiçao do processo unitario` | `Não encontra a posição do processo unitario` |

# Productlist

#### addProduct

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Product != null` | `Product = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Product` | `!Product` |
| Restrições | `-` | `-` |
| Resultado | `Product adicionado a lista` | `Product não adicionado a lista` |

#### removeProduct

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Product != null` | `Product = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Product` | `!Product` |
| Restrições | `-` | `-` |
| Resultado | `Product removido da lista` | `Product não removido da lista` |

#### findProduct

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `productName != null` | `productName = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `String` | `!String` |
| Restrições | `Product tem de existir` | `-` |
| Resultado | `Retorna a posiçao do processo produto` | `Não encontra a posição do produto` |

# MaterialCalculator

#### createMaterial

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | `0` | `!0` |
| Tipo input | `Material` | `! Material` |
| Restrições | `-` | `-` |
| Resultado | Material adicionado à lista | Material não adicionado à lista |

#### getFlows

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

Existe `Product`
</td>
<td>

Não existe `Product`
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`1`
</td>
<td>

`!= 1`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`Product`
</td>
<td>

`!= Product`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`product.getInputFlows != (empty || null)`

`product.getOutputFlow != (empty || null)`
</td>
<td>

`product.getInputFlows == (empty || null)`

`product.getOutputFlow == (empty || null)`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>É criada uma lista com todos os Flows do Produto</td>
<td>É apresentado erro ao executar esta tarefa</td>
</tr>
</table>

# Calculations

#### calculateCicularityIndexTotal

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

Existe `List<Material>`
</td>
<td>

Não existe  `List<Material>`
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`1`
</td>
<td>

`!= 1`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`List<Material>`
</td>
<td>

`List<Material>`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`List != null`

`List != empty`

`0<circularityIndex<1`
</td>
<td>

`List == null`

`List == empty`

`circularityIndex>1`

`circularityIndex<0`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Resultado do cálculo do índice de Fluxos Lineares em double</td>
<td>É apresentado erro. O cálculo não é apresentado</td>
</tr>
</table>

#### calculateLinearFlowIndex

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

Existe `List<Material>` e `Material`
</td>
<td>

Não existe `List<Material>` e/ou `Material`
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`1`
</td>
<td>

`!1`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`List<Material>`
</td>
<td>

`List<Material`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`List != null`  

`List != empty`

`0<linearFlowIndex<1` 
</td>
<td>

`List == null` 

`List == empty`

`linearFlowIndex<0`

`linearFlowIndex>1`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>

Resultado do cálculo do índice de Fluxos Lineares em `double`
</td>
<td>

É apresentado erro.

O cálculo não é apresentado
</td>
</tr>
</table>

#### calculateCircularityIndex

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

Existe `List<Material>` e `Material`
</td>
<td>

Não existe `List<Material>` e `Material`
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`1`
</td>
<td>

`!1`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`List<Material>`
</td>
<td>

`List<Material>`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`List != null`

`List != empty`

`0<CircularityIndex<1`
</td>
<td>

`List == null`

`List == empty`

`CircularityIndex>1`

`CircularityIndex<0`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Resultado do cálculo do índice de circularidade em double</td>
<td>

É apresentado erro.

O cálculo não é apresentado.
</td>
</tr>
</table>

