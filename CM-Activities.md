CM Activities são essenciais durante o ciclo de vida de um projeto, desde a fase de planeamento até ao seu encerramento. As CM Activities ajudam a manter a integridade dos produtos a serem desenvolvidos e evitam que sejam feitas alterações ao projeto sem qualquer forma de controlo.

Seguidamente iremos abordar algumas CM Activities cruciais.

## Configuration Identification

Para a realização e manutenção deste projeto será utilizado **_Semantic Versioning_** para a numeração de versões. São utilizados três números principais no formato de MAJOR.MINOR.PATCH.

**Major :** Indica mudanças que necessitam de atenção especial como grandes alterações ou revisões a funcionalidades.A cada sprint semanal este número deve ser incrementado.

**Minor:** Refere-se a adições de funcionalidades que são compatíveis com versões anteriores, que permitem atualizações sem problemas de falhas.

**Patch:** Representa correções de bugs ou melhorias internas que não afetam o bom funcionamento do projeto.

### Issues weight

Normalmente, seguimos a escala de Fibonacci, que inclui os valores 1, 2, 3, 5, 8, 13, 21, para atribuir pesos às issues. Iniciamos com o valor 1 e concluímos com o valor 8. Nesse contexto, a issue com peso 1 representa a menor carga de trabalho, enquanto a issue com peso 8 representa a maior carga de trabalho.Cada número na escala reflete um aumento exponencial na complexidade e por consequente o trabalho associado a cada issue.

Essa prática ajuda a gerir melhor o tempo e os recursos necessarios.

### **Identificação de Issues**

As issues, no momento da sua criação, é recomendado a associação de uma ou mais **labels** para que seja possível mitigar uma possível desorganização à medida que o projeto avança.

- \[User Story\]: Descrição de uma user story
- \[Change Request\]: Comentário
- Exemplo de Comentário para task desenvolvida pelos desenvolvedores.

**Identificação de Labels**

Avaliação da criticidade (Prioridade)

- ~"Priority:: Critical" || A prioridade é tão elevada que a issue tem de ser resolvida imediatamente;
- ~"Priority::High" || Prestar muita atenção ao problema, logo que não existam issues com prioridade superior;
- ~"Priority::Medium" || Problemas que surgem no dia a dia;
- ~"Priority::Low" || Pode ser resolvido numa altura posterior. Estes problemas podem normalmente esperar até que os mais importantes sejam resolvidos;
- ~"Priority::No priority" || Não é suficientemente significativo para dar prioridade.

~UserStories

- ~"UserStories::To Do"
- ~"UserStories::In Progress"
- ~"UserStories::Done"

~Development

- ~"Dev::To Do"
- ~"Dev::In Progress"
- ~"Dev::QA"
- ~"Dev::Code Review"
- ~"Dev::Backlog"

~ChangeRequest

- ~"ChangeRequest::To Do"
- ~"ChangeRequest::Discussion"
- ~"ChangeRequest::Done"

~Bug

## Configuration Control

Configuration Control implica que exista um processo formalizado para gerir alterações de forma controlada. Desta forma asseguramos que apenas alterações aprovadas são implementadas.

### Configuration Control Process

 1. Submit a Change Request in GitLab Issue Tracker
 2. CCB reviews and decides
 3. CCB assigns the issue
 4. Check-out and switch to master branch
 5. Pull
 6. New Branch for the issue
 7. Code
 8. Test locally
 9. Commit/Push
10. Request merge
11. Merge request approval
12. Merge
13. Push the merged master branch
14. Resolve the issue

## Configuration Status and Accounting

### Baselines

* ProductBacklog
* Development
* Change Request

#### ProductBacklog

Baseline para gerir user stories definidas previamente no product backlog.

#### Development

Baseline para gerir user stories definidas previamente em product backlog.

Change Request

Baseline para gerir change requests da equipa de desenvolvimento.

### Branches

A definição de branches irá ser do seguinte formato "#-nome-issue".

Exemplo: 34-desenvolver-codigo

### **Testes de SW**

Os testes unitários de identificados pelo modelo TC#. Sendo o identificador numérico inequívoco da issue (Exemplo: 5) e o um número sequencial para o teste daquela issue. Exemplos: TC503, TC1201.