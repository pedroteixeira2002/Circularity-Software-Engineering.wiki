## Product System

### Requisitos

* Nome do requisito: Criação de um formulário para o user
  * Categoria: Product System
  * ID: RF-1.1
  * Descrição: Criar um formulário para que o user consiga registar processos, também vai permitir descrever os fluxos de entrada e saída
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: Para cada fluxo de entrada tem de haver pelo menos 1 fluxo de saída
  * Verificação: Depois do formulário ser preenchido verificasse que o processo foi criado
* Nome do requisito: Criação de processo e processos aglomerados
  * Categoria: Product System
  * ID: RF-1.2
  * Descrição: Sistema deverá permitir a criação de processos unitários e processos aglomerados.
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: -------
  * Verificação: Depois de ser criado será possível ver numa lista
* Nome do requisito: Criação de fluxos
  * Categoria: Product System
  * ID: RF-1.3
  * Descrição: Sistema deverá permitir a criação de fluxos e conseguir também anexá-los a processo.
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: -------
  * Verificação: Depois de ser criado será possível ver numa lista
* Nome do requisito: Sistema de Conservação de Processos
  * Categoria: Product System
  * ID: RF-1.4
  * Descrição: Sistema deverá permitir guardar os processos criados num ficheiro
  * Prioridade: Essencial
  * Estado: Fixo
  * Restrições: -------
  * Verificação: Após a criação, os processos conservados serão apresentados em uma lista para fácil consulta

### Design

```plantuml
String outputName

```