## UnitaryProcess

#### addFlowOutput

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`Flow flow2`
</td>
<td>

`flow2=null`

`UnitaryProcess un = new UnitaryProcess`

`un.addFlowOutput(flow2)`
</td>
<td>

`Flow cannot be null`
</td>
</tr>
</table>

#### addFlowInput

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`Flow flow2`
</td>
<td>

`flow2=null`

`UnitaryProcess un = new UnitaryProcess`

`un.addFlowInput(flow2)`
</td>
<td>

`Flow cannot be null`
</td>
</tr>
</table>

#### FindInFlow

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`flowName=null`

`UnitaryProcess un = new UnitaryProcess`

`un.findInFlow(flowName)`
</td>
<td>

`flowName cannot be null`
</td>
</tr>
</table>

#### FindOutFlow

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`flowName=null`

`UnitaryProcess un = new UnitaryProcess`

`un.findOutFlow(flowName)`
</td>
<td>

`flowName cannot be null`
</td>
</tr>
</table>

#### removeFlowInput

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`flowName=null`

`UnitaryProcess un = new un.removeFlowInput(flowName)`
</td>
<td>

`flowName cannot be null`
</td>
</tr>
</table>

#### removeFlowOutput

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`String flowName`
</td>
<td>

`flowName=null`

`UnitaryProcess un = new un.removeFlowOutput(flowName)`
</td>
<td>

`flowName cannot be null`
</td>
</tr>
</table>

## AggregatedProcess

#### addUnitaryProcess

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`UnitaryProcess un`
</td>
<td>

`un = null`

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`
</td>
<td>

`UnitaryProcess cannot be null`
</td>
</tr>
</table>

#### removeUnitaryProcess

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`int id`
</td>
<td>

`id=null`

`AggregatedProcess ap = new AggregatedProcess`

`ap.removeUnitaryProcess(id)`
</td>
<td>

`id cannot be null`
</td>
</tr>
</table>

#### FindUnitaryProcess

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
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
<td>BVA</td>
<td>

`int id`
</td>
<td>

`id=null`

`AggregatedProcess ap = new AggregatedProcess`

`ap.findUnitaryProcess(name)`
</td>
<td>

`id cannot be null`
</td>
</tr>
</table>

## ProductList

#### addProduct

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>ECP</td>
<td>

`Product prod`
</td>
<td>

`ProductList list = new ProductList`

`list.addProduct(prod)`
</td>
<td>

`list.getCount==1`
</td>
</tr>
<tr>
<td>BVA</td>
<td>

`Product prod`
</td>
<td>

`prod = null`

`ProductList list = new ProductList`

`list.addProduct(prod)`
</td>
<td>

`Product cannot be null`
</td>
</tr>
</table>

#### removeProduct

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>ECP</td>
<td>

`String productName`
</td>
<td>

`ProductList list = new ProductList`

`list.addProduct(prod)`

`list.removeProduct(productName)`
</td>
<td>

`list.getCount==0`
</td>
</tr>
<tr>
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
<td>BVA</td>
<td>

`String productName`
</td>
<td>

`productName= null`

`ProductList list = new ProductList`

`list.removeProduct(productName)`
</td>
<td>

`productName cannot be null`
</td>
</tr>
</table>

#### FindProduct

<table>
<tr>
<th>Tipo</th>
<th>Input</th>
<th>Condições de execução</th>
<th>Resultado esperado</th>
</tr>
<tr>
<td>ECP</td>
<td>

`String name`
</td>
<td>

`ProductList list = new ProductList`

`list.addProduct(prod)`

`list.findProduct(name)`
</td>
<td>

`0`
</td>
</tr>
<tr>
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
<td>BVA</td>
<td>

`String name`
</td>
<td>

`name=null`

`ProductList list = new ProductList`

`list.findProduct(name)`
</td>
<td>

`name cannot be null`
</td>
</tr>
</table>

