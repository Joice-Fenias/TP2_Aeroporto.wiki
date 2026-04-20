#  Módulo Principal (`main.py`)

##  Descrição

O ficheiro `main.py` é o ponto de entrada da aplicação.  
É responsável por:

- Inicializar o sistema  
- Carregar dados persistentes (JSON)  
- Gerir o fluxo do menu  
- Executar ações do utilizador  
- Garantir persistência automática dos dados  

---

##  Estrutura Geral

O módulo segue três fases principais:

1. Carregamento de dados  
2. Mapeamento de opções (menu → funções)  
3. Loop principal da aplicação  

---

##  1. Carregamento Inicial


dados_base = carregar_dados()
ui.sistema.carregar_de_dados(dados_base)
Funcionalidade:
Lê o ficheiro database.json
Reconstrói objetos reais (Voo, Passageiro, Bilhete)
Mantém o estado do sistema entre execuções

 Tratamento de erro:
except Exception:
Caso haja erro no ficheiro
O sistema inicia vazio
---

## 2. Mapa de Opções

mapa_opcoes = {
    "1": ui.adicionar_voo,
    "2": ui.registar_passageiro,
    "3": ui.vender_bilhete,
    "4": ui.cancelar_bilhete,
    "5": ui.listar_voos,
    "6": ui.mostrar_historico,
}
Conceito:

Utiliza um dicionário para associar inputs a funções

Vantagens:
Código mais limpo
Fácil manutenção
Evita múltiplos if/elif

---

## 3. Loop Principal
while True:
Fluxo:
Mostra o menu
Recebe input do utilizador
Executa ação correspondente

 Execução Dinâmica
acao = mapa_opcoes.get(opcao)
Procura a função associada
Executa com:
acao()
 Auto-Save (Persistência Automática)

Após cada ação:

dados_atualizados = ui.sistema.preparar_dados_para_guardar()
guardar_dados(dados_atualizados)
Objetivo:
Evitar perda de dados
Garantir consistência
Atualizar o JSON automaticamente

 # Encerramento Seguro
if opcao == "0":
Ações:
Guarda os dados finais
Simula sincronização
Encerra o sistema
guardar_dados(dados_finais)
 
### Tratamento de Erros
Casos tratados:

Erro ao carregar dados
Erro ao guardar dados
Opções inválidas
print("Opção inválida")



 ## Integração com Outros Módulos
consola.py
Interface do utilizador
Funções do menu
bilhetes.py
Leitura e escrita em JSON
modelos.py
Lógica de negócio
Classes principais

---
## Boas Práticas Aplicadas
Separação de responsabilidades
Uso de dicionários para controlo de fluxo
Persistência automática
Tratamento de exceções
Código modular