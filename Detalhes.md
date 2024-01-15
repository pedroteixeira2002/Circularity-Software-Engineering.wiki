<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>Txxyy</td>
<td>

---
</td>
</tr>
</table>

T-\>test

xx-\>numero da issue

yy-\>ordenar de forma incremental

<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>dd-mm-aaaa</td>
<td>hh:mm</td>
<td>@9999999</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>

Pré-Condições

Procedimento

1 ...

2...

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| A | NºInputs | Tipo de inputs |  |  |

---

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/40 Unitary Process

<details>
<summary>T4001</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4001</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:19</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess` e `Flow` adicionar um flow através do método `addFlowOutput`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowOutput(flow1)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `flow` ao `Process` | 1 | `flow1` | `un.getCount==1` | Pass |

</details>

<details>
<summary>T4002</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4002</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:27</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `UnitaryProcess` adicionar um Null através do método `addFlowOutput`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowOutput(Null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `Null` ao `Process` | 1 | `Null` | `cannot be null` | Pass |

</details>

<details>
<summary>T4003</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4003</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:28</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess` e `Flow` adicionar um flow através do método `addFlowInput`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowInput(flow1)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `flow` ao `Process` | 1 | `flow1` | `un.getCount==1` | Pass |

</details>

<details>
<summary>T4004</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4004</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:37</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess` adicionar um `Null` através do método `addFlowInput`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowInput(Null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `Null` ao `Process` | 1 | `Null` | `cannot be Null` | Pass |

</details>

<details>
<summary>T4005</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4005</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:38</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess` e `Flow` adicionar um flow através do método `addFlowInput`

Usar o metodo `FindInFlow` para retornar a posição do `flow`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowInput(flow1)`

3- `findInFlow(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontra a posição do FlowInput | 1 | `flowName` | `0` | Pass |

</details>

<details>
<summary>T4006</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4006</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:40</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o método `FindInFlow` para retornar a posição de um flow inexistente

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `findInFlow(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontra a posição do FlowInput | 1 | `flowName` | `-1` | Pass |

</details>

<details>
<summary>T4007</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4007</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:42</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o método `FindInFlow` para retornar a posição do `Null`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `findInFlow(Null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontra a posição do FlowInput | 1 | `Null` | `cannot be null` | Pass |

</details>

<details>
<summary>T4008</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4008</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:44</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess` e `Flow` adicionar um flow através do método `addFlowOutput`

Usar o metodo `FindOutFlow` para retornar a posição do `flow`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowOutput(flow1)`

3- `findOutFlow(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontra a posição do FlowOutput | 1 | `flowName` | `0` | Pass |

</details>

<details>
<summary>T4009</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4009</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:45</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o método `FindOutFlow` para retornar a posição de um flow inexistente

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `findOutFlow(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontra a posição do FlowOutput | 1 | `flowName` | `-1` | Pass |

</details>

<details>
<summary>T4010</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4010</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:46</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o método `FindOutFlow` para retornar a posição do `Null`

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `findOutFlow(Null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontra a posição do FlowOutput | 1 | `Null` | `cannot be null` | Pass |

</details>

<details>
<summary>T4011</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4011</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:47</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess` e Flow adicionar um flow

Usar o metodo `removeFlowInput` para remover o flow

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowInput(flow1)`

3-`un.removeFlowInput(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover o flowInput do processo | 1 | `flowName` | `un.getCount==0` | Pass |

</details>

<details>
<summary>T4012</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4012</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:50</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o metodo `removeFlowInput` para remover um flow inexistente

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2-`un.removeFlowInput(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover o flowInput do processo | 1 | `flowName` | `flowName doesn't exist` | Pass |

</details>

<details>
<summary>T4013</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4013</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:51</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o metodo `removeFlowInput` para remover Null

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

3-`un.removeFlowInput(Null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover o flowInput do processo | 1 | `Null` | `Cannot be null` | Pass |

</details>

<details>
<summary>T4014</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4014</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:53</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess` e Flow adicionar um flow

Usar o metodo `removeFlowOutput` para remover o flow

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2- `un.addFlowOutput(flow1)`

3-`un.removeFlowOutput(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover o flowOutput do processo | 1 | `flowName` | `un.getCount==0` | Pass |

</details>

<details>
<summary>T4015</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4015</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:53</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o metodo `removeFlowOutput` para remover um flow inexistente

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

2-`un.removeFlowOutput(flowName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover o flowOutput do processo | 1 | `flowName` | `flowName doesn't exist` | Pass |

</details>

<details>
<summary>T4016</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4016</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>21:54</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `UnitaryProcess`

Usar o metodo `removeFlowOutput` para remover Null

Procedimento

1 - `UnitaryProcess un = new UnitaryProcess`

3-`un.removeFlowOutput(Null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover o flowOutput do processo | 1 | `Null` | `Cannot be null` | Pass |

</details>

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/41 AggregatedProcess

<details>
<summary>T4101</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4101</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:03</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `AggregatedProcess`e `UnitaryProcess`e adicionar um `UnitaryProcess` através do método `addUnitaryProcess`

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2- `ap.addUnitaryProcess(un)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `UnitaryProcess`ao `AggregatedProcess` | 1 | `un` | `ap.getNProcesses` | Pass |

</details>

<details>
<summary>T4102</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4102</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:07</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `AggregatedProcess` e adicionar um `null`através do método `addUnitaryProcess`

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2- `ap.addUnitaryProcess(null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `Null` ao `Process` | 1 | `Null` | `cannot be null` | Pass |

</details>

<details>
<summary>T4103</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4103</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:14</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `AggregatedProcess` e `UnitaryProcess` e adicionar um `UnitaryProcess` através do método `addUnitaryProcess`

Usar o método removeUnitaryProcess para remover o `UnitaryProcess`

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2-`UnitaryProcess up = new UnitaryProcess`

3- `ap.addUnitaryProcess(up)`

4-`ap.removeUnitaryProcess(id)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover um Unitary do AggregatedProcess | 1 | `id` | `ap.getNProcesses==0` | Pass |

</details>

<details>
<summary>T4104</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4104</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:21</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `AggregatedProcess`

Usar o método `removeUnitaryProcess` para remover o UnitaryProcess inexistente

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2-`ap.removeUnitaryProcess(id)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover um Unitary do AggregatedProcess | 1 | `id` | `id doesn´t exist` | Pass |

</details>

<details>
<summary>T4105</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4105</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:25</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `AggregatedProcess`

Usar o método `removeUnitaryProcess` para remover`null`

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2-`ap.removeUnitaryProcess(null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover um Unitary do AggregatedProcess | 1 | `null` | `cannot be null` | Pass |

</details>

<details>
<summary>T4106</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4106</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:30</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `AggregatedProcess` e `UnitaryProcess` e adicionar um `UnitaryProcess` através do método `addUnitaryProcess`

Usar o método `findUnitaryProcess` para encontrar a posição do `UnitaryProcess`

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2-`UnitaryProcess up = new UnitaryProcess`

3- `ap.findUnitaryProcess(id)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontrar a posição de um Unitary do AggregatedProcess | 1 | `id` | `0` | Pass |

</details>

<details>
<summary>T4107</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4107</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:33</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `AggregatedProcess`

Usar o método `findUnitaryProcess` para encontrar a posição de um UnitaryProcess inexistente

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2-`ap.findUnitaryProcess(id)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontrar a posição de um Unitary do AggregatedProcess | 1 | `id` | `id doesn´t exist` | Pass |

</details>

<details>
<summary>T4108</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4108</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>27-12-2023</td>
<td>22:34</td>
<td>

@8190465
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `AggregatedProcess`

Usar o método `findUnitaryProcess` para encontrar `null`

Procedimento

1 - `AggregatedProcess ap = new AggregatedProcess`

2-`ap.findUnitaryProcess(null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontrar a posição de um Unitary do AggregatedProcess | 1 | `null` | `cannot be null` | Pass |

</details>

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/43 ListProduct

<details>
<summary>T4301</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4301</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `addProduct` para adicionar um `product` na `ProductList`

Procedimento

1 - `ProductList list = new ProductList`

2 - `Product prod = new Product`

3 - `list.addProduct(prod)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `product` ao `ProductList` | 1 | `prod` | `list.getCount==1` | Pass |

</details>

<details>
<summary>T4302</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4302</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `addProduct` para adicionar um `null` na `ProductList`

Procedimento

1 - `ProductList list = new ProductList`

2 - `list.addProduct(null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Adicionar um `Null` ao `ProductList` | 1 | `Null` | `cannot be null` | Pass |

</details>

<details>
<summary>T4303</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4303</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `removeProduct` para remover um `product` da `ProductList`

Procedimento

1 - `ProductList list = new ProductList`

2 - `Product prod = new Product`

3 - `list.addProduct(prod)`

4 - `list.removeProduct(productName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover um `product` da `ProductList` | 1 | `productname` | `list.getCount==0` | Pass |

</details>

<details>
<summary>T4304</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4304</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `removeProduct` para remover um `product` inexistente

Procedimento

1 - `ProductList list = new ProductList`

2 - `Product prod = new Product`

3 - `list.addProduct(prod)`

4 - `list.removeProduct(productName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover um `product` da `ProductList` | 1 | `productName` | `productName doesn't exist` | Pass |

</details>

<details>
<summary>T4305</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4305</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `removeProduct` para remover `null`

Procedimento

1 - `ProductList list = new ProductList`

2 - `list.removeProduct(null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Remover um `product` da `ProductList` | 1 | `null` | `cannot be null` | Pass |

</details>

<details>
<summary>T4306</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4306</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `findProduct` para encontrar um `product`

Procedimento

1 - `ProductList list = new ProductList`

2 - `Product prod = new Product`

3 - `list.addProduct(prod)`

4 - `list.findProduct(productName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontrar um `product` na `ProductList` | 1 | `productName` | `0` | Pass |

</details>

<details>
<summary>T4307</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4307</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `findProduct` para encontrar um `product`

Procedimento

1 - `ProductList list = new ProductList`

2 - `list.findProduct(productName)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontrar um `product` na `ProductList` | 1 | `productName` | `-1` | Pass |

</details>

<details>
<summary>T4308</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4308</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>28-12-2023</td>
<td>12:05</td>
<td>

@8170538
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `ProductList` e `Product`

Usar o método `findProduct` para encontrar `null`

Procedimento

1 - `ProductList list = new ProductList`

2 - `list.findProduct(null)`

| Funcionalidade | Inputs | Valores | Resultados esperados | Pass/fail/untested |
|----------------|--------|---------|----------------------|--------------------|
| Encontrar um `product` na `ProductList` | 1 | `null` | `cannot be null` | Pass |

</details>

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/65 MaterialList

<details>
<summary>T6501 getMaterialNameTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T4305</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>20:47</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process`e `Flow`

Adicionar flows ao processoCriar a Lista de materiais

Usar o método `getMaterialName`

Procedimento

1 - `un = new UnitaryProcess`

2-`flow = new Flow`

3 - `un.addFlowInput(flow1)`

4-`MaterialList materialList = new MaterialList(un)`

5-`List<String> result= materialList.getMaterialName(un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obter nome dos flows no processo</td>
<td>1</td>
<td>

`Process process`
</td>
<td>

`result.size>0`

(Devolve os nomes dos flows no process)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6502 getMaterialNameProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6502</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>21:07</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar`MaterialList`

Usar o método `getMaterialName`

Procedimento

1 - `MaterialList list = new MaterialList`

2- `UnitaryProcess un = null`

3 - `list.getMaterialname(un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obter nome dos flows no processo</td>
<td>1</td>
<td>

`null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6503 getVirginMaterialTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6503</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>21:20</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getVirginMaterial`

Procurar o `Flowname` `Material virgem (V)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getVirginMaterial(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` dos materiais virgem
</td>
<td>2</td>
<td>

`Process process`

`String name`
</td>
<td>

`Quantity>=0`
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6504 getVirginMaterialProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6504</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>21:40</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getVirginMaterial`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getVirginMaterial(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` dos materiais virgem
</td>
<td>2</td>
<td>

`String name`

`null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6505 getVirginMaterialStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6505</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>21:40</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getVirginMaterial`

Procurar o `Flowname Material virgem (V)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getVirginMaterial(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` dos materias virgem
</td>
<td>2</td>
<td>

`null`

`Process process`
</td>
<td>

`IllegalArgumentException`

(String cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6506 getRecoveredMaterialTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6506</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>22:20</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRecoveredMaterial`

Procurar o `Flowname` `Materiais recuperados EoL (Rr)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRecoveredMaterial(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` dos materiais Recuperados
</td>
<td>2</td>
<td>

`Process process`

`String name`
</td>
<td>

`Quantity>=0`
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6507 getRecoveredMaterialProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6507</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>22:27</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getRecoveredMaterial`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getRecoveredMaterial(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` dos materiais Recuperados
</td>
<td>2</td>
<td>

`String Name`

`null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6508 getRecoveredMaterialStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6508</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>22:30</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRecoveredMaterial`

Procurar o flowName`Waste produzido na reciclagem (Wc)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRecoveredMaterial(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` dos RecoveredMaterial
</td>
<td>2</td>
<td>

`null`

`Process process`
</td>
<td>

`IllegalArgumentException`

(String cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6509 getRecycledWasteTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6509</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>22:45</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRecycledWaste`

Procurar o `Flowname` `Waste produzido na reciclagem (Wc)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRecycledWaste(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do desperdicio dos materiais Reciclados
</td>
<td>2</td>
<td>

`Process process`

`String name`
</td>
<td>

`Quantity>=0`
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6510 getRecycledWasteProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6510</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:03</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getRecycledWaste`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getRecycledWaste(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do desperdicio dos materiais Reciclados
</td>
<td>2</td>
<td>

`String name`

`Process null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6511 getRecycledWasteStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6511</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:05</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRecycledWaste`

Procurar o flowName`Waste produzido na reciclagem (Wc)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRecycledWaste(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do desperdicio dos materiais Reciclados
</td>
<td>2</td>
<td>

`String null`

`Process process`
</td>
<td>

`IllegalArgumentException`

(String cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6512 getRadioactiveWasteTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6512</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:08</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRadioactiveWaste`

Procurar o `Flowname` `Waste radioactivo (Wr)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRadioactiveWaste(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do desperdicio radioactivo
</td>
<td>2</td>
<td>

`Process process`

`String name`
</td>
<td>

Devolve uma lista com a `Quantity`

do desperdicio radioactivo
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6513 getRadioactiveWasteProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6513</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:10</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getRadioactiveWaste`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getRadioactiveWaste(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do desperdicio radioactivo
</td>
<td>2</td>
<td>

`String name`

`Process null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6514 getRadioactiveWasteStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6514</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:15</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRadioactiveWaste`

Procurar o flowName`Waste radioactivo (Wr)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRadioactiveWaste(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do desperdicio radioactivo
</td>
<td>2</td>
<td>

`String null`

`Process process`
</td>
<td>

`IllegalArgumentException`

String cannot be null
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6515 getRecycledMaterialTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6515</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:15</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRecycledMaterial`

Procurar o `Flowname` `Materiais reciclados (R) (+ Burden Free) (-cr)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRecycledMaterial(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do material Reciclado
</td>
<td>2</td>
<td>

`Process process`

`String name`
</td>
<td>

Devolve uma lista com a `Quantity`

do material reciclado
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6516 getRecycledMaterialProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6516</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:10</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getRecycledMaterial`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getRecycledMaterial(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do material reciclado
</td>
<td>2</td>
<td>

`String name`

`Null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6517 getRecycledMaterialStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6517</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:05</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getRecycledMaterial`

Procurar o flowName `Materiais reciclados (R) (+ Burden Free) (-cr)`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getRecycledMaterial(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obter a `Quantity` do Material reciclado
</td>
<td>2</td>
<td>

`null`

`Process process`
</td>
<td>

`IllegalArgumentException`

(String cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6518 getMainEnergyTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6518</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:19</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getMainEnergy`

Procurar o `Flowname` `Energia necessaria para producao das materias/produtos principais`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getMainEnergy(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obtém a energia para a produção de materiais principais</td>
<td>2</td>
<td>

`Process process`

`String name`
</td>
<td>

`quantity>=0`
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6519 getMainEnergyProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6519</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:22</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getMainEnergy`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getMainEnergy(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obtém a energia para a produção de materiais principais</td>
<td>2</td>
<td>

`String name`

`null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6520 getMainEnergyStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6520</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:27</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getMainEnergy`

Procurar o flowName `Energia necessaria para producao das materias/produtos principais`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getMainEnergy(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obtém a energia para a produção de materiais principais</td>
<td>2</td>
<td>

`null`

`Process process`
</td>
<td>

`IllegalArgumentException`

(String cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6521 getSecondaryEnergyTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6521</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:29</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getSecondaryEnergy`

Procurar o `Flowname` `Energia necessaria para producao das materias/produtos secundario`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getSecondaryEnergy(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obtém a energia para a produção de materiais secundario</td>
<td>2</td>
<td>

`Process`

`Name`
</td>
<td>

`quantity>=0`
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6522 getSecondaryEnergyProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6522</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:30</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getSecondaryEnergy`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getSecondaryEnergy(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obtém a energia para a produção de materiais secundario</td>
<td>2</td>
<td>

`Name`

`Null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6523 getSecondaryEnergyStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6523</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:35</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getSecondaryEnergy`

Procurar o flowName `Energia necessaria para producao das materias/produtos secundario`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getSecondaryEnergy(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>Obtém a energia para a produção de materiais secundario</td>
<td>2</td>
<td>

`null`

`Process`
</td>
<td>

`IllegalArgumentException`

(String cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6524 getWasteProductionTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6503</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:38</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### 

#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getWasteProduction`

Procurar o `Flowname` `Waste na producao de materiais (Wf) - ws`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3 - `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getWasteProduction(name,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obtém a `Quantity` na produção de materiais
</td>
<td>2</td>
<td>

`Process process`

`String name`
</td>
<td>

`quantity>=0`
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6525 getWasteProductionProcessNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6525</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:40</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `MaterialList`

Usar o método `getWasteProduction`

Procedimento

1 - `MaterialList list = new MaterialList`

2 - `list.getWasteProduction(name,null)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obtém a [`Quantity`]() na produção de materiais
</td>
<td>2</td>
<td>

`String name`

`Null`
</td>
<td>

`IllegalArgumentException`

(Process cannot be null)
</td>
<td>Pass</td>
</tr>
</table>

</details>

<details>
<summary>T6526 getWasteProductionStringNullTest</summary>

<table>
<tr>
<th>Test case ID</th>
<th>Dependências</th>
</tr>
<tr>
<td>T6526</td>
<td>

---
</td>
</tr>
</table>


<table>
<tr>
<th>Data de Execução</th>
<th>Hora</th>
<th>Tester</th>
<th>Resultado</th>
<th>Resumo falha</th>
</tr>
<tr>
<td>14-01-2024</td>
<td>23:45</td>
<td>

@8170554
</td>
<td>Pass</td>
<td>

---
</td>
</tr>
</table>


#### Pré-Condições

Instanciar `Process` e `Flow`

Adicionar `Flows` ao processo

Criar a Lista de materiais

Usar o método `getWasteProduction`

Procurar o flowName `Waste na producao de materiais (Wf) - ws`

Procedimento

1 - `un = new UnitaryProcess`

2- `flow = new Flow`

3- `un.addFlowInput(flow1)`

4- `MaterialList materialList = new MaterialList(un)`

5- `list.getWasteProduction(null,un)`

<table>
<tr>
<th>Funcionalidade</th>
<th>Inputs</th>
<th>Valores</th>
<th>Resultados esperados</th>
<th>Pass/fail/untested</th>
</tr>
<tr>
<td>

Obtém a `Quantity` na produção de materiais
</td>
<td>2</td>
<td>

`null`

`Process process`
</td>
<td>

`IllegalArgumentException`

String cannot be null
</td>
<td>Pass</td>
</tr>
</table>

</details>

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/66 Class Material

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/67 ProductMCI

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/70 ImportCsv

#### https://gitlab.estg.ipp.pt/esii2324_grupo11/esii2324_grupo11/-/issues/72 ExportCsv