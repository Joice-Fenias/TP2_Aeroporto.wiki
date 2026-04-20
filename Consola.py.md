
# Sistema de Bilhetes - Air Lesti

## Descrição
O módulo `consola.py` implementa a interface de utilizador em modo terminal para o sistema de gestão de voos e bilhetes.  
Utiliza a biblioteca `colorama` para melhorar a experiência visual com cores e organização.

---

## Funcionalidades

- Adicionar voos (Nacionais e Internacionais)
- Registar passageiros
- Comprar bilhetes
- Cancelar bilhetes
- Listar voos e ocupação
- Visualizar histórico de transações

---

## Estrutura Geral

O módulo segue uma arquitetura baseada em:
- Interface (UI)
- Sistema central (`Sistema`)
- Modelos (`Voo`, `Bilhete`, etc.)

---

## Interface (UI)

### Inicialização
```python
init(autoreset=True)
````

* Ativa cores no terminal
* Evita reset manual de estilos

---

### Menu Principal

Função:

```python
exibir_menu_principal()
```

Apresenta opções:

```
1. Adicionar Novo Voo
2. Registar Passageiro
3. Comprar Bilhete
4. Cancelar Bilhete
5. Listar Voos e Ocupação
6. Histórico de Transações
0. Sair
```

---

## Funcionalidades Detalhadas

### Adicionar Voo

Função:

```python
adicionar_voo()
```

Permite:

* Criar voos nacionais ou internacionais
* Definir capacidade
* Aplicar taxa adicional (voos internacionais)

---

### Registar Passageiro

Função:

```python
registar_passageiro()
```

Permite:

* Criar novos passageiros
* Evita duplicação (controlado no sistema)

---

### Comprar Bilhete

Função:

```python
vender_bilhete()
```

Funcionalidades:

* Validação de passageiro
* Verificação de vagas
* Criação automática do bilhete
* Registo no histórico

---

### Cancelar Bilhete

Função:

```python
cancelar_bilhete()
```

Funcionalidades:

* Cancela bilhete existente
* Liberta lugar no voo
* Atualiza persistência (JSON)
* Regista histórico

---

### Listar Voos

Função:

```python
listar_voos()
```

Mostra:

* Número do voo
* Origem e destino
* Ocupação atual
* Estado (com cores: verde/vermelho)

---

### Histórico de Transações

Função:

```python
mostrar_historico()
```

Mostra:

* Data e hora
* Tipo de operação (COMPRA / CANCELAMENTO)
* Detalhes do bilhete

---

## Sistema Integrado

O módulo utiliza:

```python
sistema = Sistema()
```

Responsável por:

* Gerir voos
* Gerir passageiros
* Gerir bilhetes
* Manter consistência dos dados

---

## Persistência de Dados

No cancelamento:

```python
from bilhetes import guardar_dados
```

Permite:

* Guardar alterações em JSON
* Manter estado da aplicação

---

## Interface Visual

Utiliza:

* `Fore` → cores
* `Style` → estilos

Exemplo:

```python
Fore.GREEN → sucesso
Fore.RED → erro
Fore.YELLOW → input
Fore.CYAN → info
```

---

## Funções Auxiliares

### Limpar ecrã

```python
limpar_ecra()
```

### Pausa

```python
aguardar_enter()
```

---

## Tratamento de Erros

O sistema trata:

* Inputs inválidos
* Dados inexistentes
* Exceções inesperadas

---

## Possíveis Melhorias

* Integração com base de dados real
* Interface gráfica (GUI)
* Sistema de autenticação
* Logs persistentes
* Filtros avançados de voos

---