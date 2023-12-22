# UnitaryProcess

#### addFlowOutput/addFlowInput

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

List\<Flow\> criada

Flow !=null
</td>
<td>

List\<Flow\> não criada

Flow = null
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>1</td>
<td>

\<1 ou \>1
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>Flow</td>
<td>!Flow</td>
</tr>
<tr>
<td>Restrições</td>
<td>

\-
</td>
<td>

\-
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Flow adicionado a lista</td>
<td>Flow não adicionado a lista</td>
</tr>
</table>

#### removeFlowInput/removeFlowOutput

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>


Flow != null
</td>
<td>Flow = null</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>1</td>
<td>

\<1 ou \>1
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>Flow</td>
<td>!Flow</td>
</tr>
<tr>
<td>Restrições</td>
<td>Flow tem de existir</td>
<td>

\- - - - - - - - -
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Flow removido da lista</td>
<td>Flow não removido da lista</td>
</tr>
</table>

#### findInFlow/findOutFlow

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | flowName != null | flowName = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | String | !String |
| Restrições | Flow tem de existir | \- - - - - - - - - |
| Resultado | Retorna a posiçao do flow | Não encontra a posição do flow |

# AglomeratedProcess

#### addUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Unitary != null | Unitary = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Unitary | !Unitary |
| Restrições | List\<UnitaryProcess\> instaciada | \- - - - - - - - - |
| Resultado | Unitary adicionado ao array | Unitary não adicionado ao array |

#### removeUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Unitary != null | Unitary = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Unitary | !Unitary |
| Restrições | \- - - - - - - - | \- - - - - - - - - |
| Resultado | Unitary removido da lista | unitary não removido do array |

#### findUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | id != null | id = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | int | \- - - - - - - - |
| Restrições | Unitary tem de existir | \- - - - - - - - - |
| Resultado | Retorna a posiçao do processo unitario | Não encontra a posição do processo unitario |

# Productlist

#### addProduct

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Product != null | Product = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Product | \- - - - - - - - |
| Restrições | Tem de existir espaço no array | \- - - - - - - - - |
| Resultado | Product adicionado ao array | Product não adicionado ao array |

#### removeProduct

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Product != null | Product = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Product | \- - - - - - - - |
| Restrições | \- - - - - - - - | \- - - - - - - - - |
| Resultado | Product removido do array | Product não removido do array |

#### findProduct

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | ProductName != null | ProductName = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | String | \- - - - - - - - |
| Restrições | Product tem de existir | \- - - - - - - - - |
| Resultado | Retorna a posiçao do processo produto | Não encontra a posição do produto |

#### expandCapacity

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | \- - - - - - - - | \- - - - - - |
| Nº Inputs | \- - - - - - - - - | \- - - - - - - - |
| Tipo input | \- - - - - - - - - | \- - - - - - - - |
| Restrições | List\[\] tem de estar cheio | \- - - - - - - - - |
| Resultado | Aumenta a capacidade maxima do array | Não permite aumentar o espaço maximo |

