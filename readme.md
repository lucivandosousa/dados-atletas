# Projeto: Sistema de Avaliação de Atletas

## Descrição

Projeto desenvolvido em JavaScript, ele introduz uma estrutura orientada a objetos por meio da criação da classe Atleta, responsável por armazenar os dados dos competidores e realizar os cálculos de forma encapsulada.

O sistema é capaz de receber as informações de um atleta, calcular sua categoria etária, o IMC (Índice de Massa Corporal), a média válida das notas dos jurados, e exibir todos esses dados de forma organizada.

## Objetivos

- Criar uma classe Atleta com atributos e métodos relevantes;

- Utilizar princípios da programação orientada a objetos;

- Realizar cálculos baseados em regras específicas:

  - Faixa etária → Categoria

  - Fórmula do IMC

  - Média de notas (excluindo maior e menor)

## Exemplo de Entrada

```
const atleta = new Atleta("Cesar Abascal", 30, 80, 1.70, [10, 9.34, 8.42, 10, 7.88]);

```

## Saída Esperada

```
Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10,9.34,8.42,10,7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9.25333333
```

## Como Funciona

Uma instância da classe Atleta é criada com os dados do atleta. A classe possui métodos para calcular a categoria, o IMC e a média válida das notas e métodos "getters" para acessar essas informações. Em seguida, os dados são exibidos no console a partir da instância criada.

## Como Executar o Projeto

### Executando no Node.js

No terminal, navegue até o diretório onde o arquivo está salvo.

Execute o seguinte comando:

```
node dados-atletas.js

```

## Explicação do Código

A classe `Atleta` é responsável por armazenar as informações de um atleta e realizar cálculos relacionados a ele. Os principais métodos da classe incluem:

- `calculaCategoria()`: Determina a categoria do atleta com base na idade.
- `calculaIMC()`: Calcula o Índice de Massa Corporal (IMC) do atleta.
- `calculaMediaValida()`: Calcula a média das notas dos jurados, excluindo a maior e a menor nota.

A classe também possui métodos "getters" para acessar as informações do atleta, como nome, idade, peso, altura, notas, categoria, IMC e média válida.

No final do código, uma instância da classe `Atleta` é criada com os dados do atleta. Em seguida, os dados são exibidos no console a partir da instância criada.
