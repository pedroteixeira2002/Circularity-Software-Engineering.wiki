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

`max=0`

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

