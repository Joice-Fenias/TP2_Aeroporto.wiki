#  Sistema de Gestão de Bilhetes - Guia de Colaboração

 Este é o nosso repositório para o **TP2** de ADC. Este documento serve para nos orientar e garantir que cumprimos todos os critérios de avaliação.

##  Organização do Projeto
Para garantir a **completude e qualidade** da documentação, estruturamos o código de forma modular:
* **`main.py`**: Ponto de entrada. [cite_start]Gere o menu e a interface de consola (apenas texto, conforme o enunciado)[cite: 30].
* **`src/modelos.py`**: Contém as classes base (Passageiro, Voo, Bilhete).
* **`src/bilhetes.py`**: Lógica das operações **CRUD** (Create, Read, Update, Delete).
* **`src/base_dados.py`**: Gestão do armazenamento de dados (JSON/CSV).

##  Fluxo de Trabalho (Git Workflow)
[cite_start]A avaliação valoriza a **utilização de ramos, merges e pull requests**. Temos estas regras:
1. **Não trabalhar na `main`**: A branch `main` é apenas para versões estáveis.
2. **Branches de Funcionalidade**: Para cada User Story, criem um ramo: `feature/nome-da-tarefa.
3. **Commits**: Façam commits frequentes e descritivos. O professor avaliará a quantidade e qualidade ao longo do tempo.
4. **Pull Requests**: Sempre que terminarem uma tarefa, abram um Pull Request para o resto do grupo rever.

##  Regras de Documentação
* **Docstrings**: Todas as funções e classes devem ter comentários explicativos.
* **Wiki**: Esta Wiki deve ser atualizada com diagramas ou esquemas da aplicação sempre que necessário.

##  Prazos e Metodologia
* **Entrega TP2**: 26 de abril de 2026[cite: 23].
* **Metodologia**: Continuamos a usar Agile/Scrum, focando na implementação das User Stories definidas no TP1.

---
*Este documento é colaborativo. Sintam-se à vontade para editar e adicionar guias úteis!* 