# Descrição do Problema

Atualmente a indústria tem vindo cada vez mais a ser pressionada para adotar estratégias de produção mais sustentáveis e aumentar o índice de circularidade dos seus produtos/serviços. Para o efeito, as empresas necessitam de caracterizar os seus processos produtivos e recolher dados acerca do fluxo de matérias nos processos de produção, a fim de determinar o seu impacto na criação de produtos mais sustentáveis e circulares.

#### O que é um fluxo?

##### Fluxos Elementares vs Fluxos de Produto vs Fluxos de desperdício/resíduos

#### O que é um processo?

O processo é onde ocorre uma ou mais atividades de transformação do produto, para cada processo/atividade existem:

* Fluxos de entrada correspondentes a inputs de máteria-prima;
* Fluxos de saída, correspondentes aos outputs do process;
* Outros fluxos de entrada e que correspondem a cofatores de produção;
* Outros fluxos de saída e que correspondem a emissões decorrentes das tarefas de transformação.

##### Processo Unitário e Processo Agregado

Um processo pode ser considerado unitário ou agregado. Um processo unitário indica que apenas contém uma atividade Um processo agregado indica que terá múltiplas atividades e cada atividade corresponde a um processo unitário. Conclui-se que um processo agregado é, como o próprio nome indica, um container de processos unitários.

#### Modelagem de materiais para efeitos de circularidade

#### **O que é a Circularidade?**

No contexto deste projeto, a circularidade é uma métrica que avalia a eficácia de um sistema ou processo em termos de utilização e reutilização de recursos. Em outras palavras, indica a capacidade do sistema de manter o uso do material, reciclar e minimizar o desperdício.

##### **Como é calculada o índice de circularidade?**

$`LFI`$ - Linear Flow Index

$`F(X)`$ - Fator de utilidade

**Fórmula**

$`MCI_p = LFI * F(X)`$

**Fórmulas Auxiliares**

$`F(X) = \frac{0.9}{X}, \text{ onde } X = \frac{L}{L_{\text{avg}}} \times \frac{U}{U_{\text{avg}}}`$

$`LFI = \frac{2V - R}{2M + \frac{W_F - W_C}{2}}`$

# Produto Final

Com o produto final deverá ser possível:

* Modelar o Sistema de Produto (Product System), manualmente ou importando informação através de um ficheiro csv;
* Calcular os índices de circularidade;
* Apresentar relatórios de acordo com determinados filtros.

Especificamente, pretende-se que o sistema tenha a capacidade de configurar um processo de um determinado “Product System”, o que implica a configuração dos respetivos fluxos e propriedades. Para cada processo, para além da indicação dos fluxos, deverá ser indicado, para cada um deles, a respetiva quantidade.

* Product System
  * Registo de Processos:
    * Implementar a funcionalidade para o utilizador conseguir registar processos (unitários e agregados). Permitir a descrição de fluxos de entrada e saída.
  * Gestão de Fluxos:
    * Desenvolver secção para gestão e caraterização de fluxos (elementares, de produto e resíduos)
    * Definir Tipologia de fluxos
* Data Persistence
  * Importação dos dados a partir de um ficheiro .csv com recurso a um Parser
  * Exportação de dados com recurso a filtros e informação obtida a partir do Product System.
* Circularity Index Calculation
  * Criar os métodos necessários para executar o cálculo do índice de circularidade, recorrendo a informação obtida a partir da componente Product System.