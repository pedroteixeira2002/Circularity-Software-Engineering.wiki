## https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/40 UnitaryProcess

#### addFlowOutput

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4001</td>
<td>ECP</td>
<td>

`Flow flow1`
</td>
<td>

`UnitaryProcess un =new UnitaryProcess`

`un.addFlowOutput(flow1)`
</td>
<td>

`un.getCount==1`
</td>
</tr>
<tr>
<td>T4002</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`un.addFlowOutput(Null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### addFlowInput

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4003</td>
<td>ECP</td>
<td>

`Flow flow1`
</td>
<td>

`UnitaryProcess un =new UnitaryProcess`

`un.addFlowInput(flow1)`
</td>
<td>

`un.getCount==1`
</td>
</tr>
<tr>
<td>T4004</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`un.addFlowInput(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### FindInFlow

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4005</td>
<td>ECP</td>
<td>

`String flowName`
</td>
<td>

`UnitaryProcess un =new UnitaryProcess`

`un.addFlowInput(flow1)`

`un.findInFlow(flowName)`
</td>
<td>

`0`
</td>
</tr>
<tr>
<td>T4006</td>
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`un.findInFlow(flowName)`
</td>
<td>

`-1`
</td>
</tr>
<tr>
<td>T4007</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`un.findInFlow(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### FindOutFlow

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4008</td>
<td>ECP</td>
<td>

`String flowName`
</td>
<td>

`UnitaryProcess un =new UnitaryProcess`

`un.addFlowInput(flow1)`

`un.findOutFlow(flowName)`
</td>
<td>

`0`
</td>
</tr>
<tr>
<td>T4009</td>
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`un.findOutFlow(flowName)`
</td>
<td>

`-1`
</td>
</tr>
<tr>
<td>T4010</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`un.findOutFlow(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### removeFlowInput

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4011</td>
<td>ECP</td>
<td>

`String flowName`
</td>
<td>

`Flow flow1 = new Flow()`

`UnitaryProcess un =new UnitaryProcess()`

`un.addFlowInput(flow1)`

`un.removeFlowInput(flowName)`
</td>
<td>

`un.getCount==0`
</td>
</tr>
<tr>
<td>T4012</td>
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`UnitaryProcess un =new UnitaryProcess()`

`un.removeFlowInput(flowName)`
</td>
<td>

`flowName doesn't exist`
</td>
</tr>
<tr>
<td>T4013</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`UnitaryProcess un = new un.removeFlowInput(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### removeFlowOutput

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4014</td>
<td>ECP</td>
<td>

`String flowName`
</td>
<td>

`Flow flow1 = new Flow()`

`UnitaryProcess un =new UnitaryProcess()`

`un.addFlowOutput(flow1)`

`un.removeFlowOutput(flowName)`
</td>
<td>

`un.getCount==0`
</td>
</tr>
<tr>
<td>T4015</td>
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`UnitaryProcess un =new UnitaryProcess()`

`un.removeFlowOutput(flowName)`
</td>
<td>

`flowName doesn't exist`
</td>
</tr>
<tr>
<td>T4016</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`UnitaryProcess un = new un.removeFlowOutput(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

## https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/41 AggregatedProcess

#### addUnitaryProcess

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4101</td>
<td>ECP</td>
<td>

`UnitaryProcess un`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`
</td>
<td>

`ap.getNProcesses==1`
</td>
</tr>
<tr>
<td>T4102</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### removeUnitaryProcess

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4103</td>
<td>ECP</td>
<td>

`int id`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`

`ap.removeUnitaryProcess(un.id)`
</td>
<td>

`ap.getNProcesses==0`
</td>
</tr>
<tr>
<td>T4104</td>
<td>BVA</td>
<td>

`int id`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.removeUnitaryProcess(id)`
</td>
<td>

`id doesn't exist`
</td>
</tr>
<tr>
<td>T4105</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.removeUnitaryProcess(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### FindUnitaryProcess

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4106</td>
<td>ECP</td>
<td>

`int id`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`

`ap.findUnitaryProcess(un.id)`
</td>
<td>

`0`
</td>
</tr>
<tr>
<td>T4107</td>
<td>BVA</td>
<td>

`int id`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.findUnitaryProcess(id)`
</td>
<td>

`-1`
</td>
</tr>
<tr>
<td>T4108</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.findUnitaryProcess(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

## https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/43 Product List

#### addProduct

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4301</td>
<td>ECP</td>
<td>

`Product prod`
</td>
<td>

`Product prod = new Product`

`ProductList list = new ProductList`

`list.addProduct(prod)`
</td>
<td>

`list.getCount==1`
</td>
</tr>
<tr>
<td>T4302</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ProductList list = new ProductList`

`list.addProduct(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### removeProduct

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4303</td>
<td>ECP</td>
<td>

`String productName`
</td>
<td>

`Product prod = new Product`

`ProductList list = new ProductList`

`list.addProduct(prod)`

`list.removeProduct(productName)`
</td>
<td>

`list.getCount==0`
</td>
</tr>
<tr>
<td>T4304</td>
<td>BVA</td>
<td>

`String productName`
</td>
<td>

`ProductList list = new ProductList`

`list.removeProduct(productName)`
</td>
<td>

`productName doesn't exist`
</td>
</tr>
<tr>
<td>T4305</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ProductList list = new ProductList`

`list.removeProduct(Null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### FindProduct

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4306</td>
<td>ECP</td>
<td>

`String name`
</td>
<td>

`Product prod = new Product`

`ProductList list = new ProductList`

`list.addProduct(prod)`

`list.findProduct(name)`
</td>
<td>

`0`
</td>
</tr>
<tr>
<td>T4307</td>
<td>BVA</td>
<td>

`String name`
</td>
<td>

`ProductList list = new ProductList`

`list.findProduct(name)`
</td>
<td>

`-1`
</td>
</tr>
<tr>
<td>T4308</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ProductList list = new ProductList`

`list.findProduct(Null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

## #48 ProductMCI

#### mciTotal

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4801</td>
<td>ECP</td>
<td>

`List<MaterialList> list`
</td>
<td>

`ProductMci p = new ProductMci();`

`p.mciTotal(list);`
</td>
<td>

`Valor entre 0 e 1, inclusive`
</td>
</tr>
<tr>
<td>T4802</td>
<td>BVA</td>
<td>

`List<MaterialList> list`
</td>
<td>

`ProductMci p = new ProductMci();`

`list.size = 0;`

`p.mciTotal(list);`
</td>
<td>

`lista não pode estar vazia`
</td>
</tr>
<tr>
<td>T4803</td>
<td>BVA</td>
<td>

`Null`
</td>
<td>

`ProductMci p = new ProductMci();`

`p.mciTotal(Null);`
</td>
<td>

`lista não pode ser null`
</td>
</tr>
<tr>
<td>T4804</td>
<td>BVA</td>
<td>

`List<MaterialList> list`
</td>
<td>

`ProductMci p = new ProductMci();`

`p.mciTotal(list);`
</td>
<td>

`Valor não pode ser superior a 1`
</td>
</tr>
<tr>
<td>73805</td>
<td>BVA</td>
<td>

`List<MaterialList> list`
</td>
<td>

`ProductMci p = new ProductMci();`

`p.mciTotal(list);`
</td>
<td>

`Valor não pode ser inferior a 0`
</td>
</tr>
</table>

#### productMciTotal

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4806</td>
<td>BVA</td>
<td>

`Product product`
</td>
<td>

`ProductMci p = new ProductMci();`

`p.productMciTotal(product);`
</td>
<td>

`Produto não existe`
</td>
</tr>
<tr>
<td>T4807</td>
<td>BVA</td>
<td>

`Null`
</td>
<td>

`Product product = null;`

`ProductMci p = new ProductMci();`

`p.productMciTotal(product);`
</td>
<td>

`Produto não pode ser null`
</td>
</tr>
</table>

#### productListMciTotal

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4808</td>
<td>BVA</td>
<td>

`List<ProductList> list`
</td>
<td>

`ProductMci p = new ProductMci();`

`list.size = 0;`

`p.productListMciTotal(list);`
</td>
<td>

`list não pode ser vazia`
</td>
</tr>
<tr>
<td>T4809</td>
<td>BVA</td>
<td>

`Null`
</td>
<td>

`ProductMci P = new ProductMci();`

`p.productListMciTotal(Null);`
</td>
<td>

`list não pode ser null`
</td>
</tr>
</table>

## #48 MaterialList

#### getMaterialName

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4811</td>
<td>ECP</td>
<td>

`Process process`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getMaterialName(process)`
</td>
<td>

`material.getMaterialName>=0`
</td>
</tr>
<tr>
<td>T4812</td>
<td>BVA</td>
<td>

`Null`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getMaterialName(Null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### getVirginMaterial

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4813</td>
<td>ECP</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getVirginMaterial(process,name))`
</td>
<td>

`materialList.getVirginMaterial >=0`
</td>
</tr>
<tr>
<td>T4814</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getMaterialName(null,name)`
</td>
<td>

`process cannot be null`
</td>
</tr>
<tr>
<td>T4815</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getMaterialName(process,null)`
</td>
<td>

`name cannot be null`
</td>
</tr>
</table>

#### getRecoveredMaterial

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4816</td>
<td>ECP</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRecoveredMaterial(process,name))`
</td>
<td>

`materialList.getRecoveredMaterial >=0`
</td>
</tr>
<tr>
<td>T4817</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRecoveredMaterial(name,null)`
</td>
<td>

`process cannot be null`
</td>
</tr>
<tr>
<td>T4818</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRecoveredMaterial(null,process)`
</td>
<td>

`name cannot be null`
</td>
</tr>
</table>

#### getRecycledWaste

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4819</td>
<td>ECP</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRecycledWaste(process,name))`
</td>
<td>

`materialList.getRecoveredMaterial >=0`
</td>
</tr>
<tr>
<td>T4820</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();` 

`materialList.getRecycledWaste(name, null)`
</td>
<td>

`process cannot be null`
</td>
</tr>
<tr>
<td>T4821</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();` 

`materialList.getRecycledWaste(null,process)`
</td>
<td>

`name cannot be null`
</td>
</tr>
</table>

#### getRadioactiveWaste

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4822</td>
<td>ECP</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRadioactiveWaste(process,name))`
</td>
<td>

`materialList.getRecoveredMaterial >=0`
</td>
</tr>
<tr>
<td>T4823</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRadioactiveWaste(name,null)`
</td>
<td>

`process cannot be null`
</td>
</tr>
<tr>
<td>T4824</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRadioactiveWaste(null,process)`
</td>
<td>

`name cannot be null`
</td>
</tr>
</table>

#### getRecycledMaterial

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4325</td>
<td>ECP</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRecycledMaterial(process,name))`
</td>
<td>

`materialList.getRecoveredMaterial >=0`
</td>
</tr>
<tr>
<td>T4826</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRecycledMaterial(name,null)`
</td>
<td>

`process cannot be null`
</td>
</tr>
<tr>
<td>T4827</td>
<td>BVA</td>
<td>

`Process process`

`String`

`name`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getRecycledMaterial(null,process)`
</td>
<td>

`name cannot be null`
</td>
</tr>
</table>

#### getMainEnergy

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4828</td>
<td>ECP</td>
<td>

`String name;`

`Process process;`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getMainEnergy(name,process);`
</td>
<td>

[`material.getEnergyMain =>0`]()
</td>
</tr>
<tr>
<td>T4829</td>
<td>BVA</td>
<td>

`String name;`

`Null;`
</td>
<td>

`MaterialList materialList=newMaterialList();`

`materialList.getMainEnergy(name,null);`
</td>
<td>

`Process cannot be null`
</td>
</tr>
<tr>
<td>T4830</td>
<td>BVA</td>
<td>

`Null;`

`Process process;`
</td>
<td>

`MaterialList materialList=newMaterialList();materialList.getMainEnergy(null,process);`
</td>
<td>

`String cannot be null`
</td>
</tr>
</table>

#### getSecondaryEnergy

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4831</td>
<td>ECP</td>
<td>

`String name;`

`Process process;`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getSecondaryEnergy(name,process);`
</td>
<td>

`material.getEnergySecondar =>0`
</td>
</tr>
<tr>
<td>T4832</td>
<td>BVA</td>
<td>

`String name;`

`Null;`
</td>
<td>

`MaterialList materialList=newMaterialList();`

`materialList.getSecondaryEnergy(name,null);`
</td>
<td>

`Process cannot be null`
</td>
</tr>
<tr>
<td>T4833</td>
<td>BVA</td>
<td>

`Null;`

`Process process;`
</td>
<td>

`MaterialList materialList=newMaterialList();materialList.getSecondaryEnergy(null,process);`
</td>
<td>

`String cannot be null`
</td>
</tr>
</table>

#### getWasteProduction

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4834</td>
<td>ECP</td>
<td>

`String name;`

`Process process;`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.getWasteProduction(name,process);`
</td>
<td>

`material.getWasteProduction =>0`
</td>
</tr>
<tr>
<td>T4835</td>
<td>BVA</td>
<td>

`String name;`

`Null;`
</td>
<td>

`MaterialList materialList=newMaterialList();`

`materialList.getWasteProduction(name,null);`
</td>
<td>

`Process cannot be null`
</td>
</tr>
<tr>
<td>T4836</td>
<td>BVA</td>
<td>

`Null;`

`Process process;`
</td>
<td>

`MaterialList materialList=newMaterialList();materialList.getWasteProduction(null,process);`
</td>
<td>

`String cannot be null`
</td>
</tr>
</table>

#### createMaterial

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4837</td>
<td>ECP</td>
<td>

`String name;`

`Process process;`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.createMaterial(name,process);`
</td>
<td>

`Material`
</td>
</tr>
<tr>
<td>T4838</td>
<td>BVA</td>
<td>

`String name;`

`Null;`
</td>
<td>

`MaterialList materialList=newMaterialList();`

`materialList.createMaterial(name,null);`
</td>
<td>

`Process cannot be null`
</td>
</tr>
<tr>
<td>T4839</td>
<td>BVA</td>
<td>

`Null;`

`Process process;`
</td>
<td>

`MaterialList materialList=newMaterialList();materialList.createMaterial(null,process);`
</td>
<td>

`String cannot be null`
</td>
</tr>
</table>

#### createAllMaterials

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4840</td>
<td>ECP</td>
<td>

`String name;`

`Process process;`
</td>
<td>

`MaterialList materialList = new MaterialList();`

`materialList.createAllMaterial(name,process);`
</td>
<td>

`materialList.getMaterials.size > 0`
</td>
</tr>
<tr>
<td>T4841</td>
<td>BVA</td>
<td>

`String name;`

`Null;`
</td>
<td>

`MaterialList materialList=newMaterialList();`

`materialList.createAllMaterial(name,null);`
</td>
<td>

`Process cannot be null`
</td>
</tr>
<tr>
<td>T4842</td>
<td>BVA</td>
<td>

`Null;`

`Process process;`
</td>
<td>

`MaterialList materialList=newMaterialList();materialList.createAllMaterial(null,process);`
</td>
<td>

`String cannot be null`
</td>
</tr>
</table>

## #48 Material

#### getFx

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4843</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getLifespan > 0`

`m.getUsefulness > 0`
</td>
<td>

`m.getFx > 0`
</td>
</tr>
<tr>
<td>T4844</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getLifespan = 0`

`m.getUsefullness = 0`
</td>
<td>

`zero cannot be divided`
</td>
</tr>
</table>

#### getLinearFlowIndex

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4845</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getVirginMaterial >= 0`

`m.getRecoveredMaterial >= 0`

`m.getMass >= 0`

`m.getWasteProduction >= 0`

`m.getWasteOnRecycling >= 0`
</td>
<td>

`Valor entre 0 e 1`
</td>
</tr>
<tr>
<td>T4846</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getVirginMaterial < 0`

`m.getRecoveredMaterial < 0`

`m.getMass < 0`

`m.getWasteProduction < 0`

`m.getWasteOnRecycling < 0`
</td>
<td>

`cannot be less then zero`
</td>
</tr>
</table>

#### circularityIndex

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4847</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getLinearFlowIndex > 0`

`m.getFx > 0`
</td>
<td>

`> 0`
</td>
</tr>
<tr>
<td>T4848</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getLinearFlowIndex <= 0`

`m.getFx <= 0`
</td>
<td>

`cannot be zero or less`
</td>
</tr>
</table>

#### Usefullness

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4849</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.Usefulness > 0`

`m.getAverageUsefulness > 0`
</td>
<td>

`> 0`
</td>
</tr>
<tr>
<td>T4850</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.Usefulness <= 0`

`m.getAverageUsefulness <= 0`
</td>
<td>

`cannot be zero or less`
</td>
</tr>
</table>

#### Lifespan

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4850</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.Lifespan > 0`

`m.getAverafeLifespan > 0`
</td>
<td>

`> 0`
</td>
</tr>
<tr>
<td>T4851</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.Lifespan <= 0`

`m.getAverageLifespan <= 0`
</td>
<td>

`zero or less cannot be divided`
</td>
</tr>
</table>

#### getInputRecycled

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4852</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getRecycledMaterial >= 0 | < 0`

`m.getInputRecycled > 0 | < 0`
</td>
<td>

`valores positivos ou negativos`
</td>
</tr>
</table>

#### getMass

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4853</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getVirginMaterial > 0`

`m.getInputRecycled > 0`
</td>
<td>

`> 0`
</td>
</tr>
<tr>
<td>T4854</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getVirginMaterial <= 0`

`m.getInputRecycled <= 0`
</td>
<td>

`cannot be less or equal then zero`
</td>
</tr>
</table>

#### getWasteTotal

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4855</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getVirginMaterial > 0`

`m.getRecoveredMaterial >= 0`
</td>
<td>

`> 0`
</td>
</tr>
<tr>
<td>T4856</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`Material m = new Material`

`m.getVirginMaterial <= 0`

`m.getInputRecycled <= 0`
</td>
<td>

`cannot be less or equal then zero`
</td>
</tr>
</table>

## #48 CreateMaterials

#### createMaterial

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4857</td>
<td>ECP</td>
<td>

`Process p`

`String name`
</td>
<td>

`Process p = new Process();`

`String name = "Teste";`

`CreateMaterials k = new CreateMaterials(p);`

`k.createMaterial(Teste,p);`
</td>
<td>

`material != null`
</td>
</tr>
<tr>
<td>T4858</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`CreateMaterials k = new CreateMaterials(null);`

`k.createMaterial(null,null);`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

### createAllMaterials

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4859</td>
<td>ECP</td>
<td>

`Process p`
</td>
<td>

`UnitaryProcess p = new UnitaryProcess();`

`CreateMaterials k = new CreateMaterials(p);`

`k.createaAllMaterial(p);`
</td>
<td>

`material != null`
</td>
</tr>
<tr>
<td>T4860</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`CreateMaterials k = new CreateMaterials(null);`

`k.createAllMaterial(null);`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

### getMaterials

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T4861</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`UnitaryProcess p = new UnitaryProcess();`

`createAllMaterial(p);`
</td>
<td>

`List<Material> != null`
</td>
</tr>
<tr>
<td>T4862</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`createAllMaterial(null);`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

## #74 ImportCsv

#### importRowsFromCSV

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T7401</td>
<td>ECP</td>
<td>

`String name`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`List<Row> rows = import.importRowsFromCsv(name)`
</td>
<td>

`List<Row> != null`
</td>
</tr>
<tr>
<td>T7402</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ImportCsv import = new ImportCsv(null)`

`List rows = import.importRowsFromCsv(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### getProcessNames

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T7403</td>
<td>ECP</td>
<td>

`-`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`List<String> names= import.getProcessNames()`
</td>
<td>

`List<String> != null`
</td>
</tr>
<tr>
<td>T7404</td>
<td>BVA</td>
<td>

`-`
</td>
<td>

`ImportCsv import = new ImportCsv(File not found)`

`List names= import.getProcessNames()`
</td>
<td>

`File not found`
</td>
</tr>
</table>

#### createProcess

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T7405</td>
<td>ECP</td>
<td>

`List<String> names`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`Product product =import.createProcess(names)`
</td>
<td>

`product !=null product.getProcess !=null`
</td>
</tr>
<tr>
<td>T7406</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`Product product=import.createProcess(null)`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### createUnitaryProcess

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T7407</td>
<td>ECP</td>
<td>

`Product product`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`Product product = import.createProcess(import.getProcessNames)`

`if(product.getprocess() instance of UnitaryProcess){`

`createUnitaryProcess(product)`

`}`
</td>
<td>

`product !=null product.getProcess !=null`
</td>
</tr>
<tr>
<td>T7408</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`Product product = import.createProcess(import.getProcessNames)`

`if(product.getprocess() instance of UnitaryProcess){`

`createUnitaryProcess(null)`

`}`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

#### createAggregatedProcess

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T7409</td>
<td>ECP</td>
<td>

`Product product`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`Product product = import.createProcess(import.getProcessNames)`

`if(product.getprocess() instance of AggregatedProcess){`

`createAggregatedProcess(product)`

`}`
</td>
<td>

`product !=null product.getProcess !=null`
</td>
</tr>
<tr>
<td>T7410</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ImportCsv import = new ImportCsv(name)`

`Product product = import.createProcess(import.getProcessNames)`

`if(product.getprocess() instance of AggregatedProcess){`

`createAggregatedProcess(null)`

`}`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

## #76 ExportCsv

#### writeToCsv

<table>
<tr>
<th>#Teste</th>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>T7601</td>
<td>ECP</td>
<td>

`Product product`

`String filepath`
</td>
<td>

`ImportCsv import = new ImportCsv(filepath);`

`Product product = import.sendProduct();`

`ExportCsv export = new ExportCsv(filepath, product);`

`export.writeCsv();`
</td>
<td>

`product !=null`
</td>
</tr>
<tr>
<td>T7602</td>
<td>BVA</td>
<td>

`null`
</td>
<td>

`ImportCsv import = new ImportCsv(null);`

`Product product = import.sendProduct`

`ExportCsv export = new ExportCsv(null,null);`

`export.writeCsv();`
</td>
<td>

`cannot be null`
</td>
</tr>
</table>

