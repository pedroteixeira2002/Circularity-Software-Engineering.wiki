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
| Pré-Condição | `ProductName != null` | `ProductName = null` |
| Nº Inputs | `1`  | `<1 ou >1` |
| Tipo input | `String` | `!String` |
| Restrições | `Product tem de existir` | `-` |
| Resultado | `Retorna a posiçao do processo produto` | `Não encontra a posição do produto` |

# MaterialCalculator

#### createMaterial

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | \`\` | \`\` |
| Tipo input | \`\` | \`\` |
| Restrições | \`\` | \`\` |
| Resultado | `Material adicionado à lista` | \`\` |

#### getFlows

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | \`\` | \`\` |
| Tipo input | \`\` | \`\` |
| Restrições | \`\` | \`\` |
| Resultado | `Material adicionado à lista` | \`\` |

# Calculations

#### calculateCicularityIndexTotal

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | \`\` | \`\` |
| Tipo input | \`\` | \`\` |
| Restrições | \`\` | \`\` |
| Resultado | `Material adicionado à lista` | \`\` |

#### calculateLinearFlowIndex

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | \`\` | \`\` |
| Tipo input | \`\` | \`\` |
| Restrições | \`\` | \`\` |
| Resultado | `Material adicionado à lista` | \`\` |

#### calculateCircularityIndex

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | \`\` | \`\` |
| Tipo input | \`\` | \`\` |
| Restrições | \`\` | \`\` |
| Resultado | `Material adicionado à lista` | \`\` |



