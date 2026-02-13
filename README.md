
# ⚙️ Motor de Operações JavaScript – Painel Interativo

---

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como atividade prática com o objetivo de compreender a aplicação dos diferentes **tipos de operadores em JavaScript**.

A proposta consiste na construção de um **painel interativo** capaz de receber dois valores numéricos e aplicar, em tempo real, as principais categorias de operadores estudadas em aula.

O sistema demonstra como operadores são fundamentais no processamento de dados dentro de aplicações web.

---

# 🎯 Objetivo da Atividade

Compreender, na prática, o uso de:

* ✅ Operadores Aritméticos
* ✅ Operadores de Atribuição
* ✅ Operadores de Comparação
* ✅ Operadores Lógicos
* ✅ Operador Ternário

Além disso, reforçar o entendimento sobre:

* Conversão de tipos
* Manipulação de variáveis
* Processamento dinâmico de entradas
* Atualização de informações no DOM

---

# 🧠 Contextualização

No desenvolvimento de sistemas, é comum criar módulos responsáveis por:

* Receber dados do usuário
* Processar cálculos
* Realizar comparações
* Tomar decisões
* Retornar respostas imediatas

Os operadores são a base dessas instruções, pois determinam qual operação lógica ou matemática será realizada pelo programa.

---

# 🛠️ Tecnologias Utilizadas

* **HTML5** – Estrutura da interface
* **CSS3** – Estilização do painel
* **JavaScript** – Processamento das operações e lógica do sistema

---

# 💻 Estrutura do Funcionamento

O sistema recebe dois números digitados pelo usuário:

```javascript
let a = Number(document.getElementById('numA').value);
let b = Number(document.getElementById('numB').value);
```

A conversão com `Number()` é essencial para evitar que os valores sejam tratados como texto.

---

# 🧩 Categorias de Operadores Aplicadas

## 🔹 A) Operadores Aritméticos

Realizam cálculos matemáticos:

* `+` (soma)
* `-` (subtração)
* `*` (multiplicação)
* `/` (divisão)
* `%` (resto da divisão)
* `**` (potência)

Exemplo:

```javascript
a + b
a % b
a ** b
```

---

## 🔹 B) Operadores de Comparação

Retornam valores booleanos (`true` ou `false`):

* `==` Igual (compara valor)
* `===` Idêntico (compara valor e tipo)
* `!=` Diferente
* `>` Maior que
* `<` Menor que
* `>=` Maior ou igual
* `<=` Menor ou igual

---

## 🔹 C) Operadores Lógicos

Combinam expressões condicionais:

* `&&` (E lógico)
* `||` (OU lógico)
* `!` (NÃO lógico)

Exemplo:

```javascript
a > 0 && b > 0
!(a > b)
```

---

## 🔹 D) Operador Ternário

Forma simplificada de escrever uma condição:

```javascript
condicao ? "Verdadeiro" : "Falso"
```

Exemplo:

```javascript
a > b ? "A é maior" : "B é maior ou igual"
```

---

# 📊 Exercício de Fixação – Análise

### 1️⃣ Operador de Resto (%)

Se os valores forem 10 e 5:

```javascript
10 % 5
```

Resultado: `0`

O operador `%` retorna o **resto da divisão** entre dois números.

---

### 2️⃣ Diferença entre `==` e `===`

* `==` compara apenas o valor.
* `===` compara valor e tipo.

Exemplo:

```javascript
5 == "5"   // true
5 === "5"  // false
```

Visualmente, o painel exibirá resultados diferentes quando os tipos forem distintos.

---

### 3️⃣ Por que `!(a > b)` inverte o resultado?

O operador `!` significa **negação lógica**.

Se:

```javascript
a > b   // true
```

Então:

```javascript
!(a > b)   // false
```

Ele inverte o valor booleano da expressão.

---

# 💡 Desafio Extra Implementado

Nova verificação lógica:

O programa retorna `true` apenas se:

* Número A for par
* E Número B for maior que 100

Exemplo:

```javascript
(a % 2 === 0) && (b > 100)
```

Explicação:

* `a % 2 === 0` → verifica se A é par
* `b > 100` → verifica se B é maior que 100
* `&&` → ambas as condições precisam ser verdadeiras

---

# 🚀 Como Executar o Projeto

1. Abra o VS Code.
2. Crie um arquivo chamado:

   ```
   operadores.html
   ```
3. Cole o código fornecido.
4. Salve o arquivo.
5. Abra no navegador.
6. Digite diferentes valores para testar as operações.

---

# 📂 Estrutura do Projeto

```
📁 motor-operacoes-js
 ├── operadores.html
 ├── style.css (se separado)
 └── README.md
```

---

# 🎓 Aprendizados

Durante o desenvolvimento deste projeto foi possível:

* Aplicar diferentes categorias de operadores
* Trabalhar com lógica matemática e booleana
* Entender a importância da conversão de tipos
* Desenvolver raciocínio lógico
* Processar entradas dinamicamente
* Atualizar o painel de forma interativa

---

# 👩‍💻 Autora

**Paolla Paula Veronez**


---

