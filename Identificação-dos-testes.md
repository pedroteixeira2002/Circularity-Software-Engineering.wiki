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
<tr>
<td>BVA</td>
<td>

`Flow flow3`
</td>
<td>

`int max=0`

`UnitaryProcess.OutputFlow[max]`

`UnitaryProcess un = new UnitaryProcess`

`un.addFlowOutput(flow2)`
</td>
<td>

`un.getOutputFlows.lenght>0`

`un.getCount==1`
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
<tr>
<td>BVA</td>
<td>

`Flow flow3`
</td>
<td>

`int max=0`

`UnitaryProcess.InputFlow[max]`

`UnitaryProcess un = new UnitaryProcess`

`un.addFlowInput(flow2)`
</td>
<td>

`un.getInputFlows.lenght>0`

`un.getCount==1`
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
<tr>
<td>BVA</td>
<td>

`UnitaryProcess un`
</td>
<td>

`int max = 0`

`AggregatedProcess ap = new AggregatedProcess`

`AggregatedProcess.container[max]`

`ap.addUnitaryProcess(un)`
</td>
<td>

`un.getContainer.lenght>0`

`ap.getNProcesses==1`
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

`String unitaryName`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`

`ap.removeUnitaryProcess(unitaryName)`
</td>
<td>

`ap.getNProcesses==0`
</td>
</tr>
<tr>
<td>BVA</td>
<td>

`String unitaryName`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.removeUnitaryProcess(unitaryName)`
</td>
<td>

`unitaryName doesn't exist`
</td>
</tr>
<tr>
<td>BVA</td>
<td>

`String unitaryName`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.removeUnitaryProcess(unitaryName)`
</td>
<td>

`unitaryName cannot be null`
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

`String name`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`

`ap.findUnitaryProcess(name)`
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

`UnitaryProcess un = new UnitaryProcess`

`AggregatedProcess ap = new AggregatedProcess`

`ap.findUnitaryProcess(name)`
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

`UnitaryProcess un = new UnitaryProcess`

`AggregatedProcess ap = new AggregatedProcess`

`ap.findUnitaryProcess(name)`
</td>
<td>

`name cannot be null`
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
<tr>
<td>BVA</td>
<td>

`UnitaryProcess un`
</td>
<td>

`int max = 0`

`ProductList list = new ProductList`

`list.addProduct(prod)`
</td>
<td>

`list.sendList.lenght>0`

`list.getCount==1`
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

`String unitaryName`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`

`ap.removeUnitaryProcess(unitaryName)`
</td>
<td>

`ap.getNProcesses==0`
</td>
</tr>
<tr>
<td>BVA</td>
<td>

`String unitaryName`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.removeUnitaryProcess(unitaryName)`
</td>
<td>

`unitaryName doesn't exist`
</td>
</tr>
<tr>
<td>BVA</td>
<td>

`String unitaryName`
</td>
<td>

`AggregatedProcess ap = new AggregatedProcess`

`ap.removeUnitaryProcess(unitaryName)`
</td>
<td>

`unitaryName cannot be null`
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

`String name`
</td>
<td>

`UnitaryProcess un = new UnitaryProcess`

`AggregatedProcess ap = new AggregatedProcess`

`ap.addUnitaryProcess(un)`

`ap.findUnitaryProcess(name)`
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

`UnitaryProcess un = new UnitaryProcess`

`AggregatedProcess ap = new AggregatedProcess`

`ap.findUnitaryProcess(name)`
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

`UnitaryProcess un = new UnitaryProcess`

`AggregatedProcess ap = new AggregatedProcess`

`ap.findUnitaryProcess(name)`
</td>
<td>

`name cannot be null`
</td>
</tr>
</table>

