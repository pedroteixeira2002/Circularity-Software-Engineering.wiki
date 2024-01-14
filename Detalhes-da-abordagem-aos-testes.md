Nesta página, irá ser detalhada a abordagem aos testes, ordenados por Classe e por funcionalidade do sistema.

Nos casos de teste foram usadas as seguintes técnicas: **_Boundary Value Analysis_**, **_Equivalent Class Partitioning_**.

A análise dos resultados foi efetuada através de 3 formas distintas:

1. Visualmente através do IDE
2. Gitlab Pipelines
3. JaCoCo Test Reporting

# UnitaryProcess

#### Adição de um flow (in ou out) a um processo unitário

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Flow !=null` | `Flow = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Flow` | `!Flow` |
| Restrições | `-` | `-` |
| Resultado | `Flow adicionado a lista` | `Flow não adicionado a lista` |

#### Remoção de um flow (in ou out) da lista do processo unitário

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Flow !=null` | `Flow = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Flow` | `!Flow` |
| Restrições | `Flow tem de existir` | `- - - - - - - - -` |
| Resultado | `Flow removido da lista` | `Flow não removido da lista` |

#### 

#### Pesquisa por um flow (in ou out) da lista do processo unitário

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `flowName != null` | `flowName = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `String` | `!String` |
| Restrições | `Flow tem de existir` | `-` |
| Resultado | `Retorna a posiçao do flow` | `Não encontra a posição do flow` |

# AglomeratedProcess

#### Adição de um processo unitário(atividade) ao processo agregado

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Unitary != null` | `Unitary = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Unitary` | `!Unitary` |
| Restrições | `-` | `-` |
| Resultado | `Unitary adicionado a lista` | `Unitary não adicionado a lista` |

#### Remoção de um processo unitário da lista de processos agregados de um produto

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Unitary != null` | `Unitary = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Unitary` | `!Unitary` |
| Restrições | `Unitary tem de existir` | `-` |
| Resultado | `Unitary removido da lista` | `unitary não removido do array` |

#### Pesquisa por um processo unitário na lista

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `id != null` | `id = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `int` | `!int` |
| Restrições | `Unitary tem de existir` | `-` |
| Resultado | `Retorna a posiçao do processo unitario` | `Não encontra a posição do processo unitario` |

# Productlist

#### Adicionar produto à lista

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Product != null` | `Product = null` |
| Nº Inputs | `1` | `<1 ou >1` |
| Tipo input | `Product` | `!Product` |
| Restrições | `-` | `-` |
| Resultado | `Product adicionado a lista` | `Product não adicionado a lista` |

#### Remover produto da lista

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Product != null` | `Product = null` |
| Nº Inputs | `1` | `!= 1` |
| Tipo input | `Product` | `!= Product` |
| Restrições | `-` | `-` |
| Resultado | `Product removido da lista` | `Product não removido da lista` |

#### Encontrar um produto na lista

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `productName != null` | `productName = null` |
| Nº Inputs | `1` | `!= 1` |
| Tipo input | `String` | `!= String` |
| Restrições | `Product tem de existir` | `-` |
| Resultado | `Retorna a posiçao do processo produto` | `Não encontra a posição do produto` |

# CreateMaterials

#### Obtenção do nome dos materiais de um processo

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Existe `Process` | Não existe `Process` |
| Nº Inputs | `1` | `!= 1` |
| Tipo input | `Process` | `!= Process` |
| Restrições | `-` | `Process == null` |
| Resultado | Retorna o objeto do tipo Material adicionado à lista | Lança uma exceção |

#### Criação de materiais através de um processo

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | `0` | `!= 0` |
| Tipo input | `-` | `-` |
| Restrições | `this.process != null` | `this.process == null` |
| Resultado | É criada uma lista com objetos do tipo `Material` | `-` |

# ProductMCI

#### Iteração por cada produto de uma lista de produtos

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Existe `List<Product>` e `Product` | Não existe `List<Product> e/ou Product` |
| Nº Inputs | `1` | `!= 1` |
| Tipo input | `List<Product>` | `!= List<Product>` |
| Restrições | `List != null` | `List == null` |
| Resultado | `void` | `void` |

#### Criação da Lista de Materiais através de cada produto

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | Existe `Product` | Não existe `Product` |
| Nº Inputs | `1` | `!= 1` |
| Tipo input | `Product` | `!= Product` |
| Restrições | `Product != null` | `Product == null` |
| Resultado | `void` | `void` |

#### Obtenção do índice de circularidade de uma lista de materiais

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

Existe `List<CreateMaterials>` e `Material`
</td>
<td>

Não existe `List<CreateMaterials>` e/ou `Material`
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

`List<CreateMaterials>`
</td>
<td>

`!= List<CreateMaterial>`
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

# Material

#### Obtenção do valor de Fx

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | `0` | `!= 0` |
| Tipo input | `-` | `-` |
| Restrições | `usefulness / averageUsefulness > 0`<br>`lifespan / averageLifespan > 0` | `usefulness/averageUsefulness <= 0`<br>`lifespan / averageLifespan <= 0` |
| Resultado | Retorna o valor da divisão em double | Lança uma exceção |

#### Obtenção do valor do índice de fluxo linear

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`-`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`0`
</td>
<td>

`!= 0`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`-`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`(virginMaterial-recoveredMaterial) <= getMass()`

`getmass() >= virginMaterial`

`recycledMaterial < (virginMaterial-recoveredMaterial)`

`wasteProduction >=wasteOnRecycling`
</td>
<td>

`(virginMaterial-recoveredMaterial) > getMass()`

`getmass() < virginMaterial`

`recycledMaterial >= (virginMaterial-recoveredMaterial)`

`wasteProduction <wasteOnRecycling`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Retorna o valor da divisão em double</td>
<td>Lança uma exceção</td>
</tr>
</table>

#### Obtenção do índice de circularidade

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`-`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`0`
</td>
<td>

`!= 0`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`-`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`0 <= linearFlowIndex() <= 1`

`getFx() != 0`
</td>
<td>

`0 > linearFlowIndex() > 1`

`getFx() = 0`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Retorna o valor do cálculo em double</td>
<td>Lança uma exceção</td>
</tr>
</table>

#### Obtenção do total de Input de valor reciciclado

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | `0` | `!= 0` |
| Tipo input | `-` | `-` |
| Restrições | `recycledMaterial + recoveredMaterial >= 0` | `recycledMaterial + recoveredMaterial < 0` |
| Resultado | Retorna o valor do cálculo em double | Lança uma exceção |

#### Obtenção do valor da massa

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | `0` | `!= 0` |
| Tipo input | `-` | `-` |
| Restrições | `virginMaterial + getInputRecycled() >= 0` | `virginMaterial + getInputRecycled() < 0` |
| Resultado | Retorna o valor do cálculo em double | Lança uma exceção |

#### Obtenção de valores para a utilidade, tempo de vida e respetivas médias para esses valores

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | `1` | `!= 1` |
| Tipo input | `double` | `double` |
| Restrições | `value > 0` | `value <= 0` |
| Resultado | Retorna o valor | Apresentado erro |

#### Obtenção do valor do desperdício total

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `-` | `-` |
| Nº Inputs | `0` | `-` |
| Tipo input | `-` | `-` |
| Restrições | `-` | `-` |
| Resultado | Retorna o valor do cálculo em double | `-` |

# MaterialList

#### Obtenção dos nomes dos materiais

| Critérios | Caso Válido | Caso Inválido |
|-----------|-------------|---------------|
| Pré-Condição | `Process tem que estar instanciado` | `Process não está instanciado/tem valores nulos.` |
| Nº Inputs | `1` | `!= 1` |
| Tipo input | `Process` | `!= Process` |
| Restrições | `Process != null` | `Process == null` |
| Resultado | Retorna o ArrayList contendo os nomes dos materiais do processo | Lança uma exceção |

#### Obtenção da quantidade de virginMaterial, recoveredMaterial, recycledWaste, radioactiveWaste, recycledMaterial, mainEnergy, secondaryEnergy e wasteProduction,.

|  | Caso Válido | Caso Inválido |
|--|-------------|---------------|
| Pré-Condição | Existe `Process` | Não existe `Process` |
| Nº Inputs | `2` | `!= 2` |
| Tipo input | `String, Process` | `(!= String, != Process)` |
| Restrições | `Process != null` | `Process == null` |
| Resultado | Retorna o valor da quantidade desse material | `0` (caso não encontre nenhum) |

# Data Persistence

#### Escrita para ficheiro

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`-`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`0`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`-`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`filename != null;`

`product != null;`
</td>
<td>

`filename == null;`

`product == null;`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>

Retorna `true`
</td>
<td>Lança uma exceção</td>
</tr>
</table>

#### Leitura de colunas de um ficheiro `.csv`

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`filepath` é um caminho válido

`ImportCSV` instanciado
</td>
<td>

`filepath` é um caminho inválido

`ImportCSV` não instanciado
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

`String`
</td>
<td>

`!= String`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`.csv contém colunas`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Retorna parsed list</td>
<td>Lança uma exceção</td>
</tr>
</table>

#### Obter nomes para os processos através da leitura de ficheiro

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`ImportCSV` instanciado
</td>
<td>

`ImportCSV` não instanciado
</td>
</tr>
<tr>
<td>Nº Inputs</td>
<td>

`0`
</td>
<td>

`!= 0`
</td>
</tr>
<tr>
<td>Tipo input</td>
<td>

`-`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`List<Row> != null`
</td>
<td>

`List<Row> == null`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>

Retorna `List<String> names` (nomes

dos processos encontrados)
</td>
<td>

`-`
</td>
</tr>
</table>

#### Obter lista de Flows de um determinado processo

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`filepath` é um caminho válido

`ImportCSV` instanciado
</td>
<td>

`filepath` é um caminho inválido

`ImportCSV` não instanciado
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

`String`
</td>
<td>

`!= String`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`.csv contém colunas`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Retorna parsed list</td>
<td>Lança uma exceção</td>
</tr>
</table>

#### Criação de um processo do tipo agregado ou unitário

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`Product` instanciado

`ImportCSV` instanciado
</td>
<td>

`Product` não instanciado

`ImportCSV` não instanciado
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

`List<String>`
</td>
<td>

`!= List<String>`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`lista != null`
</td>
<td>

`lista == null`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>

retorna `new AgreggatedProcess()`

retorna `new UnitaryProcess()`
</td>
<td>

`Lança uma exceção`
</td>
</tr>
</table>

#### Criação de um processo a partir da leitura de ficheiro

<table>
<tr>
<th>Critérios</th>
<th>Caso Válido</th>
<th>Caso Inválido</th>
</tr>
<tr>
<td>Pré-Condição</td>
<td>

`filepath` é um caminho válido

`ImportCSV` instanciado
</td>
<td>

`filepath` é um caminho inválido

`ImportCSV` não instanciado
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

`String`
</td>
<td>

`!= String`
</td>
</tr>
<tr>
<td>Restrições</td>
<td>

`.csv contém colunas`
</td>
<td>

`-`
</td>
</tr>
<tr>
<td>Resultado</td>
<td>Retorna parsed list</td>
<td>Lança uma exceção</td>
</tr>
</table>

