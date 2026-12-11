# Calculadora de IMC em Java ⚖️

Calculadora de **Índice de Massa Corporal (IMC)** desenvolvida em **Java**, que recebe o peso e a altura do usuário, calcula o IMC e informa a classificação correspondente.

Projeto criado para praticar lógica de programação, entrada e saída de dados e estruturas condicionais em Java.

---

## 📐 O que é o IMC?

O IMC é um indicador usado para avaliar se uma pessoa está em uma faixa de peso adequada para a sua altura. A fórmula é:

```
IMC = peso (kg) / (altura (m) × altura (m))
```

### Classificação

| IMC             | Classificação        |
| --------------- | -------------------- |
| Abaixo de 18,5  | Abaixo do peso       |
| 18,5 a 24,9     | Peso normal          |
| 25,0 a 29,9     | Sobrepeso            |
| 30,0 a 34,9     | Obesidade grau I     |
| 35,0 a 39,9     | Obesidade grau II    |
| 40,0 ou mais    | Obesidade grau III   |

> ⚠️ O IMC é apenas uma referência e não substitui a avaliação de um profissional de saúde.

---

## ✨ Funcionalidades

- Entrada do **peso** e da **altura** pelo usuário
- Cálculo automático do IMC
- Exibição da **classificação** do resultado
<!-- Adicione ou remova itens conforme o seu código, por exemplo: validação de entrada, repetição do cálculo, etc. -->

---

## 🛠️ Tecnologias

- Java
- IntelliJ IDEA

---

## 🚀 Como executar

### Pré-requisitos

- [JDK](https://www.oracle.com/java/technologies/downloads/) instalado (versão 8 ou superior)
<!-- Ajuste a versão conforme o SDK configurado no seu projeto -->

### Passo a passo

```bash
# Clone o repositório
git clone https://github.com/joaogcostadev/Projeto-calculadora-de-IMC-usando-linguagem-Java.git

# Entre na pasta do projeto
cd Projeto-calculadora-de-IMC-usando-linguagem-Java
```

**Pelo IntelliJ IDEA:**

1. Abra o IntelliJ e selecione **File > Open**
2. Escolha a pasta do projeto
3. Abra a classe principal dentro de `src/program`
4. Clique em **Run** (▶️)

**Pelo terminal:**

```bash
# Compilar
javac -d out src/program/*.java

# Executar
java -cp out program.NOME_DA_CLASSE_PRINCIPAL
```

<!-- Troque NOME_DA_CLASSE_PRINCIPAL pelo nome da classe que contém o método main -->

---

## 💻 Exemplo de uso

```
Digite seu peso (kg): 70
Digite sua altura (m): 1.75

Seu IMC é: 22,86
Classificação: Peso normal
```

<!-- Ajuste o exemplo para ficar igual à saída real do seu programa -->

---

## 📁 Estrutura do projeto

```
Projeto-calculadora-de-IMC-usando-linguagem-Java/
├── .idea/
├── src/
│   └── program/
│       └── <!-- nome do arquivo .java -->
├── .gitignore
├── ProjetoCalculadoraIMC.iml
└── README.md
```

---

## 🎯 Objetivos do projeto

- Praticar a sintaxe e a lógica da linguagem Java
- Trabalhar com entrada de dados (`Scanner`)
- Usar estruturas condicionais (`if / else`)
- Realizar cálculos com números decimais

---

## 🔮 Melhorias futuras

- [ ] Validação de valores inválidos (peso ou altura zero ou negativos)
- [ ] Interface gráfica (Swing ou JavaFX)
- [ ] Histórico de cálculos
- [ ] Versão mobile ou web

---

## 👨‍💻 Autor

**João Gabriel de Souza Alves da Costa**

- GitHub: [@joaogcostadev](https://github.com/joaogcostadev)

---

Feito com ☕ e Java por João Gabriel
