#  Modelos do Sistema

Este módulo (`modelos.py`) contém toda a lógica de negócio do sistema de venda de bilhetes de avião.

As classes implementadas seguem princípios de Programação Orientada a Objetos (OOP), garantindo encapsulamento, validação e integridade dos dados.

---

##  Classe Voo

Responsável por gerir os dados e a ocupação de um voo.

### Funcionalidades:
- Controlo de capacidade
- Verificação de lugares disponíveis
- Reserva de lugares
- Libertação de lugares
- Garantia de unicidade de passageiros no voo

### Regra importante:
Um passageiro (passaporte) **não pode aparecer mais do que uma vez no mesmo voo**.

---

##  Classe Passageiro

Representa um utilizador do sistema.

### Funcionalidades:
- Armazenamento de nome e passaporte
- Validação de dados obrigatórios
- Conversão para formato JSON (`to_dict`)
- Criação a partir de dados (`from_dict`)

### Regra:
- Nome e passaporte não podem ser vazios

---

##  Classe Bilhete

Responsável pela gestão de reservas.

### Funcionalidades:
- Criação automática de reserva no voo
- Cancelamento de bilhete
- Gestão de estado (Ativo / Cancelado)
- Registo de histórico de transações

### Histórico:
Cada bilhete guarda eventos como:
- COMPRA
- CANCELAMENTO

Com data e hora associadas.

---

##  Regras de Negócio

- Não é possível reservar lugares em voos lotados
- Um passageiro não pode ter mais do que um bilhete ativo para o mesmo voo
- Cancelar um bilhete liberta automaticamente um lugar
- A validação de duplicação é feita ao nível da classe `Voo`

---

##  Classe Sistema

Classe central que gere toda a aplicação.

### Responsabilidades:
- Armazenar voos, passageiros e bilhetes
- Criar voos
- Registar passageiros
- Vender bilhetes
- Cancelar bilhetes
- Consultar histórico global

### Estruturas usadas:
- Dicionário para voos (`numero_voo → Voo`)
- Dicionário para passageiros (`passaporte → Passageiro`)
- Lista para bilhetes

---

##  Histórico Global

O sistema permite obter um histórico consolidado de todas as transações:

- Compra de bilhetes
- Cancelamentos

Os eventos são ordenados cronologicamente.

---
##  Tipos de Voo

O sistema suporta dois tipos de voos através de herança:

### 🇵🇹 VooNacional
- Herda da classe `Voo`
- Representa voos dentro do mesmo país
- Não possui custos adicionais

###  VooInternacional
- Herda da classe `Voo`
- Representa voos entre países
- Inclui uma taxa adicional (`taxa_internacional`)

### Implementação:
- O tipo de voo é diferenciado dinamicamente
- Utiliza polimorfismo para alterar a apresentação (`__str__`)

##  Conclusão

O módulo de modelos garante:

- Separação clara de responsabilidades
- Integridade dos dados
- Implementação de regras reais de negócio
- Base sólida para integração com interface e persistência (JSON)

Este módulo representa o núcleo lógico da aplicação.