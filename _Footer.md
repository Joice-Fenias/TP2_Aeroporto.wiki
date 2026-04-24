````md
# 🛫 Tabela de Voos (`voos.py`)

## 📌 Descrição

O ficheiro `voos.py` contém uma tabela fixa de horários de voos para o Aeroporto de Faro.

Esta estrutura serve como base inicial de dados, permitindo simular voos reais sem necessidade de inserção manual pelo utilizador.

---

## 🧱 Estrutura de Dados

A tabela é representada por um dicionário:

```python
TABELA_HORARIOS = {
    "1": {"voo": "TP1902", "destino": "Lisboa", "hora": "08:30", "tipo": "N", "cap": 120},
    "2": {"voo": "FR4521", "destino": "Porto", "hora": "10:15", "tipo": "N", "cap": 180},
    "3": {"voo": "BA0500", "destino": "Londres", "hora": "11:45", "tipo": "I", "cap": 220, "taxa": 45.0}
}
````

---

## ✈️ Campos de Cada Voo

* **voo** → Código do voo
* **destino** → Cidade de destino
* **hora** → Hora de partida
* **tipo** → Tipo de voo (`N` ou `I`)
* **cap** → Capacidade máxima de passageiros
* **taxa** → Taxa adicional (apenas para voos internacionais)

---

## 🌍 Tipos de Voo

### 🇵🇹 Nacional (`N`)

* Voos dentro do país
* Não possuem taxa adicional

### 🌍 Internacional (`I`)

* Voos entre países
* Incluem taxa adicional (`taxa`)

---

## 🧠 Exemplo de Voo

```python
{
    "voo": "BA0500",
    "destino": "Londres",
    "hora": "11:45",
    "tipo": "I",
    "cap": 220,
    "taxa": 45.0
}
```

---

## ⚙️ Utilização no Sistema

Esta tabela pode ser usada para:

* Inicializar voos automaticamente
* Popular a base de dados JSON
* Testar funcionalidades sem input manual
* Simular horários reais de aeroporto

---

## 🔄 Integração

Pode ser integrada com:

* `modelos.py` → criação de objetos `Voo`, `VooNacional`, `VooInternacional`
* `main.py` → carregamento inicial
* `consola.py` → visualização de voos

---

## 🚀 Possíveis Melhorias

* Adicionar origem dos voos
* Incluir estado (embarque, atraso, cancelado)
* Suporte a datas (não apenas horas)
* Integração com API externa de voos

---

## 🧠 Conclusão

O ficheiro `voos.py` fornece uma base estruturada e organizada de voos, permitindo:

* Simulação realista
* Testes rápidos
* Integração simples com o sistema

É um componente auxiliar importante para o funcionamento da aplicação.

```
