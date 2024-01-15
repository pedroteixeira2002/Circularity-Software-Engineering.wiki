<table>
<tr>
<th>Item a testar</th>
<th>Descrição</th>
<th>Requisito</th>
</tr>
<tr>
<td>

`productsystem.UnitaryProcess.addFlowInput()`

`productsystem.UnitaryProcess.addFlowOutput()`
</td>
<td>Adição de um flow (in ou out) a um processo unitário</td>
<td>

Criação de Flows

`RF-1.1`
</td>
</tr>
<tr>
<td>

`productsystem.UnitaryProcess.removeFlowInput()`

`productsystem.UnitaryProcess.removeFlowOutput()`
</td>
<td>Remoção de um flow (in ou out) da lista do processo unitário</td>
<td>

Criação de Flows

`RF-1.1`
</td>
</tr>
<tr>
<td>

`productsystem.UnitaryProcess.findInFlow()`

`productsystem.UnitaryProcess.findOutFlow()`
</td>
<td>Pesquisa por um flow (in ou out) da lista do processo unitário</td>
<td>

Criação de Flows

`RF-1.1`
</td>
</tr>
<tr>
<td>

`productsystem.AggregatedProcess.addUnitaryProcess()`
</td>
<td>Adição de um processo unitário(atividade) ao processo agregado</td>
<td>

Criação de processo unitários

`RF-1.2`

Criação de processo aglomerados

`RF-1.3`
</td>
</tr>
<tr>
<td>

`productsystem.AggregatedProcess.removeUnitaryProcess()`
</td>
<td>Remoção de um processo unitário da lista de processos agregados de um produto</td>
<td>

Criação de processo unitários

`RF-1.2`

Criação de processo aglomerados

`RF-1.3`
</td>
</tr>
<tr>
<td>

`productsystem.AggregatedProcess.findUnitaryProcess()`
</td>
<td>Pesquisa por um processo unitário na lista</td>
<td>

Criação de processo unitários

`RF-1.2`

Criação de processo aglomerados

`RF-1.3`
</td>
</tr>
<tr>
<td>

`productsystem.ProductList.addProduct()`
</td>
<td>Adicionar produto à lista</td>
<td>

Criação de produtos

`RF-1.4`

Criação de uma lista de produtos

`RF-1.5`
</td>
</tr>
<tr>
<td>

`productsystem.ProductList.removeProduct()`
</td>
<td>Remover produto da lista</td>
<td>

Criação de produtos

`RF-1.4`

Criação de uma lista de produtos

`RF-1.5`
</td>
</tr>
<tr>
<td>

`productsystem.ProductList.findProduct()`
</td>
<td>Encontrar um produto na lista</td>
<td>

Criação de produtos

`RF-1.4`

Criação de uma lista de produtos

`RF-1.5`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.CreateMaterials.createAllMaterials()`
</td>
<td>Obtenção do nome dos materiais de um processo</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.CreateMaterial.getMaterial()`
</td>
<td>Criação de materiais através de um processo</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.ProductMCI.productListMciTotal()`
</td>
<td>Iteração por cada produto de uma lista de produtos</td>
<td>

Criação do cálculo

`RF-2.3`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.ProductMCI.productMciTotal()`
</td>
<td>Criação da Lista de Materiais através de cada produto</td>
<td>

Criação do cálculo

`RF-2.3`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.ProductMCI.mciTotal()`
</td>
<td>Obtenção do índice de circularidade de uma lista de materiais</td>
<td>

Criação do cálculo

`RF-2.3`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getFx()`
</td>
<td>Obtenção do valor de Fx</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getLinearFlowIndex()`
</td>
<td>Obtenção do valor do índice de fluxo linear</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getInputRecycled()`
</td>
<td>Obtenção do total de Input de valor reciclado</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getMass()`
</td>
<td>Obtenção do valor da massa</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getUsefulness()`

`circularityIndexCalculator.Material.getAverageUsefulness()`

`circularityIndexCalculator.Material.getLifespan()`

`circularityIndexCalculator.Material.getAverageUsefulness()`
</td>
<td>Obtenção de valores para a utilidade, tempo de vida e respetivas médias para esses valores</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getWasteTotal()`
</td>
<td>Obtenção do valor do desperdício total</td>
<td>

Criação de Materiais

`RF-2.1`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.MaterialList.getMaterialName()`
</td>
<td>Obtenção dos nomes dos materiais</td>
<td>

Criação de listas de Materiais

`RF-2.2`
</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.MaterialList.getVirginMaterial()`

`circularityIndexCalculator.MaterialList.getRecoveredMaterial()`

`circularityIndexCalculator.MaterialList.getRecycledWaste()`

`circularityIndexCalculator.MaterialList.getRadiotiveWaste()`

`circularityIndexCalculator.MaterialList.getRecycledMaterial()`

`circularityIndexCalculator.MaterialList.getMainEnergy()`

`circularityIndexCalculator.MaterialList.getSecondaryEnergy()`

`circularityIndexCalculator.MaterialList.getWasteProduction()`
</td>
<td>Obtenção da quantidade de virginMaterial, recoveredMaterial, recycledWaste, radioactiveWaste, recycledMaterial, mainEnergy, secondaryEnergy e wasteProduction</td>
<td>

Criação de listas de Materiais

`RF-2.2`
</td>
</tr>
<tr>
<td>

`dataPersistence.ExportCsv.writeToCsv()`
</td>
<td>Escrita para ficheiro</td>
<td>

Importação de produtos,processos e flows

`RF-3.1`
</td>
</tr>
<tr>
<td>

`dataPersistence.ImportCsv.importFlowsFromCSV()`
</td>
<td>Leitura de colunas de um ficheiro .csv</td>
<td>

Importação de produtos,processos e flows

`RF-3.1`
</td>
</tr>
<tr>
<td>

`dataPersistence.ImportCsv.getProcessNames()`
</td>
<td>Obter nomes para os processos através da leitura de ficheiro</td>
<td>

Importação de produtos,processos e flows

`RF-3.1`
</td>
</tr>
<tr>
<td>

`dataPersistence.ImportCsv.createProcess()`
</td>
<td>Obter lista de Flows de um determinado processo</td>
<td>

Importação de produtos,processos e flows

`RF-3.1`
</td>
</tr>
<tr>
<td>

`dataPersistence.ImportCsv.createUnitaryProcess()`

`dataPersistence.ImportCsv.createAggregatedProcess()`
</td>
<td>Criação de um processo do tipo agregado ou unitário</td>
<td>

Importação de produtos,processos e flows

`RF-3.1`
</td>
</tr>
<tr>
<td>

`dataPersistence.ImportCsv.createProcess()`
</td>
<td>Criação de um processo a partir da leitura de ficheiro</td>
<td>

Importação de produtos,processos e flows

`RF-3.1`
</td>
</tr>
</table>

