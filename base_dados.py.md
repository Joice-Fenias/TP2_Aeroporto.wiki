# Base De Dados

Este módulo (`base_dados.py`) trata da leitura e escrita de dados no ficheiro `database.json`.  
É a camada responsável por guardar e recuperar toda a informação do sistema.

---

## Ficheiro de Base de Dados

O sistema utiliza um único ficheiro JSON como base de dados:

- Nome do ficheiro: `database.json`  
- Estrutura base:  
  - `passageiros`  
  - `voos`  
  - `bilhetes`  

---

## Função `carregar_dados`

Carrega os dados guardados no ficheiro JSON.

### Funcionalidades:
- Se o ficheiro existir:
  - Lê e devolve os dados  
- Se o ficheiro não existir:
  - Cria automaticamente o ficheiro  
  - Inicializa com a estrutura base  
  - Devolve essa estrutura vazia  

---

## Função `guardar_dados`

Guarda os dados atualizados no ficheiro JSON.

### Funcionalidade:
- Recebe os dados como parâmetro  
- Escreve o conteúdo no ficheiro `database.json`  

### Regra:
- Sempre que houver uma alteração nos dados (novo passageiro, novo bilhete, cancelamento), esta função deve ser chamada para manter os dados persistentes.

---

## Fluxo de Funcionamento

- O sistema inicia e chama `carregar_dados()`  
- Os dados são usados em memória durante a execução  
- Após cada alteração, `guardar_dados(dados)` é chamada para guardar as mudanças  

---

## Conclusão

- Este módulo garante que os dados do sistema não se perdem ao fechar o programa.  
- Funciona como uma base de dados simples em ficheiro, usando `JSON`.