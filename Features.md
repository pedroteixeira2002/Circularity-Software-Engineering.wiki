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

`RF-1-1`
</td>
</tr>
<tr>
<td>

`productsystem.UnitaryProcess.removeFlowInput()`

`productsystem.UnitaryProcess.removeFlowOutput()`
</td>
<td>Remoção de um flow (in ou out) da lista do processo unitário</td>
<td>Remoção de Flows</td>
</tr>
<tr>
<td>

`productsystem.UnitaryProcess.findInFlow()`

`productsystem.UnitaryProcess.findOutFlow()`
</td>
<td>Pesquisa por um flow (in ou out) da lista do processo unitário</td>
<td>

</td>
</tr>
<tr>
<td>

`productsystem.AggregatedProcess.addUnitaryProcess()`
</td>
<td>Adição de um processo unitário(atividade) ao processo agregado</td>
<td>

</td>
</tr>
<tr>
<td>

`productsystem.AggregatedProcess.removeUnitaryProcess()`
</td>
<td>Remoção de um processo unitário da lista de processos agregados de um produto</td>
<td>

</td>
</tr>
<tr>
<td>

`productsystem.AggregatedProcess.findUnitaryProcess()`
</td>
<td>Pesquisa por um processo unitário na lista</td>
<td>

</td>
</tr>
<tr>
<td>

`productsystem.ProductList.addProduct()`
</td>
<td>Adicionar produto à lista</td>
<td>

</td>
</tr>
<tr>
<td>

`productsystem.ProductList.removeProduct()`
</td>
<td>Remover produto da lista</td>
<td>

</td>
</tr>
<tr>
<td>

`productsystem.ProductLis.findProduct()`
</td>
<td>Encontrar um produto na lista</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>Obtenção do nome dos materiais de um processo</td>
<td>

</td>
</tr>
<tr>
<td>

`productsystem.CreateMaterial.createMaterial()`
</td>
<td>Criação de materiais através de um processo</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>Iteração por cada produto de uma lista de produtos</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>Criação da Lista de Materiais através de cada produto</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>Obtenção do índice de circularidade de uma lista de materiais</td>
<td>

</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getFx()`
</td>
<td>Obtenção do valor de Fx</td>
<td>

</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getLinearFlowIndex()`
</td>
<td>Obtenção do valor do índice de fluxo linear</td>
<td>

</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getInputRecycled()`
</td>
<td>Obtenção do total de Input de valor reciclado</td>
<td>

</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.Material.getMass()`
</td>
<td>Obtenção do valor da massa</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>Obtenção de valores para a utilidade, tempo de vida e respetivas médias para esses valores</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>Obtenção do valor do desperdício total</td>
<td>

</td>
</tr>
<tr>
<td>

`circularityIndexCalculator.MaterialList.getMaterialName()`
</td>
<td>Obtenção dos nomes dos materiais</td>
<td>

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

</td>
</tr>
<tr>
<td>

`datapersistence.ExportCsv.writeToCsv()`
</td>
<td>Escrita para ficheiro</td>
<td>

</td>
</tr>
<tr>
<td>

`datapersistence.ImportCsv.importFlowsFromCSV()`
</td>
<td>Leitura de colunas de um ficheiro .csv</td>
<td>

</td>
</tr>
<tr>
<td>

`datapersistence.ImportCsv.getProcessNames()`
</td>
<td>Obter nomes para os processos através da leitura de ficheiro</td>
<td>

</td>
</tr>
<tr>
<td>

</td>
<td>Obter lista de Flows de um determinado processo</td>
<td>

</td>
</tr>
<tr>
<td>

`datapersistence.ImportCsv.createUnitaryProcess()`

`datapersistence.ImportCsv.createAggregatedProcess()`
</td>
<td>Criação de um processo do tipo agregado ou unitário</td>
<td>

</td>
</tr>
<tr>
<td>

`datapersistence.ImportCsv.createProcess()`
</td>
<td>Criação de um processo a partir da leitura de ficheiro</td>
<td>

</td>
</tr>
</table>

