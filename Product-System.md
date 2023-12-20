# Unitary

#### addFlow

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Flow != null | Flow = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Flow | \- - - - - - - - |
| Restrições | Têm de existir espaço no array | \- - - - - - - - - |
| Resultado | Flow adicionado ao array | Flow não adicionado ao array |

#### removeFlow

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Flow != null | Flow = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Flow | \- - - - - - - - |
| Restrições | Flow tem de existir | \- - - - - - - - - |
| Resultado | Flow removido do array | Flow não removido do array |

#### findFlow

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | flowName != null | flowName = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | String | \- - - - - - - - |
| Restrições | Flow tem de existir | \- - - - - - - - - |
| Resultado | Retorna a posiçao do flow | Não encontra a posição do flow |

# Aglomerated

#### addUnitary

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Unitary != null | Unitary = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Unitary | \- - - - - - - - |
| Restrições | Têm de existir espaço no array | \- - - - - - - - - |
| Resultado | Unitary adicionado ao array | Unitary não adicionado ao array |

#### removeUnitary

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Unitary != null | Unitary = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Unitary | \- - - - - - - - |
| Restrições | \- - - - - - - - | \- - - - - - - - - |
| Resultado | Unitary removido do array | unitary não removido do array |

#### findUnitary

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | id != null | id = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | int | \- - - - - - - - |
| Restrições | Unitary tem de existir | \- - - - - - - - - |
| Resultado | Retorna a posiçao do processo unitario | Não encontra a posição do processo unitario |

# Product

#### addProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Process != null | Process = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Process | \- - - - - - - - |
| Restrições | Tem de existir espaço no array | \- - - - - - - - - |
| Resultado | Process adicionado ao array | Process não adicionado ao array |

#### removeProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Process != null | Process = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | Process | \- - - - - - - - |
| Restrições | \- - - - - - - - | \- - - - - - - - - |
| Resultado | Process removido do array | Process não removido do array |

#### findProcess

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | id != null | id = null |
| Nº Inputs | 1 | \<1 ou \>1 |
| Tipo input | int | \- - - - - - - - |
| Restrições | Processo tem de existir | \- - - - - - - - - |
| Resultado | Retorna a posiçao do processo | Não encontra a posição do processo |

#### expandCapacity

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | \- - - - - - - - | \- - - - - - |
| Nº Inputs | \- - - - - - - - - | \- - - - - - - - |
| Tipo input | \- - - - - - - - - | \- - - - - - - - |
| Restrições | Process\[\] tem de estar cheio | \- - - - - - - - - |
| Resultado | Aumenta a capacidade maxima do array | Não permite aumentar o espaço maximo |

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

