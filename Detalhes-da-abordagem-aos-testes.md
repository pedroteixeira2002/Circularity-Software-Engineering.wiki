# UnitaryProcess

#### addFlowOutput/addFlowInput

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Flow != null | Flow = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Flow | \- - - - - - - - |
| Restrições | Têm de existir espaço no array | \- - - - - - - - - |
| Resultado | Flow adicionado ao array | Flow não adicionado ao array |

#### removeFlowInput/removeFlowOutput

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Flow != null | Flow = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Flow | \- - - - - - - - |
| Restrições | Flow tem de existir | \- - - - - - - - - |
| Resultado | Flow removido do array | Flow não removido do array |

#### findInFlow/findOutFlow

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | flowName != null | flowName = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | String | \- - - - - - - - |
| Restrições | Flow tem de existir | \- - - - - - - - - |
| Resultado | Retorna a posiçao do flow | Não encontra a posição do flow |

# AglomeratedProcess

#### addUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Unitary != null | Unitary = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Unitary | \- - - - - - - - |
| Restrições | Têm de existir espaço no array | \- - - - - - - - - |
| Resultado | Unitary adicionado ao array | Unitary não adicionado ao array |

#### removeUnitaryProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Unitary != null | Unitary = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Unitary | \- - - - - - - - |
| Restrições | \- - - - - - - - | \- - - - - - - - - |
| Resultado | Unitary removido do array | unitary não removido do array |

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

