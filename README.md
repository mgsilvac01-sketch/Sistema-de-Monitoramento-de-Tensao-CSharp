# Sistema de Monitoramento e Análise de Tensão Elétrica

Projeto desenvolvido em **C#** como atividade acadêmica de Introdução à Programação de Computadores (IPC), com o objetivo de praticar lógica de programação, estruturas de repetição, vetores, matrizes, métodos e manipulação de dados.

## Sobre o Projeto

O Sistema de Monitoramento e Análise de Tensão Elétrica é um programa de console desenvolvido para registrar e analisar medições de tensão elétrica realizadas ao longo de uma semana.

O sistema trabalha com cinco dias úteis, de segunda-feira a sexta-feira, realizando seis medições por dia, totalizando 30 registros semanais.

A partir dos valores informados, o programa realiza análises para identificar variações de tensão, calcular indicadores e verificar a ocorrência de valores considerados picos.

## Objetivos

- Desenvolver uma aplicação utilizando a linguagem C#.
- Praticar a utilização de vetores e matrizes.
- Aplicar estruturas condicionais e de repetição.
- Organizar o código por meio de métodos.
- Realizar cálculos e análises com dados numéricos.
- Trabalhar com validação de entradas fornecidas pelo usuário.

## Funcionamento

O programa solicita ao usuário as medições de tensão elétrica referentes aos cinco dias úteis da semana.

Cada dia possui seis leituras, que são armazenadas em uma matriz de duas dimensões.

Após o registro das medições, o sistema utiliza os dados armazenados para realizar os cálculos e apresentar os resultados da análise.

### Principais funcionalidades

- **Registro de medições:** recebe seis valores de tensão para cada um dos cinco dias úteis.
- **Validação dos valores:** verifica se as medições respeitam o limite mínimo estabelecido de 180 V.
- **Maior tensão:** identifica o maior valor registrado.
- **Menor tensão:** identifica o menor valor registrado.
- **Média de tensão:** calcula a média das medições realizadas.
- **Diferença de tensão:** calcula a diferença entre a maior e a menor medição.
- **Maior tensão por dia:** identifica a maior medição registrada em cada dia.
- **Identificação de picos:** identifica medições superiores a 220 V.
- **Quantidade de picos:** contabiliza os picos registrados em cada dia.
- **Análise semanal:** identifica informações relacionadas aos dias com ocorrência de picos e ao dia com maior quantidade deles.

## Organização dos Dados

Para armazenar e organizar as informações, o programa utiliza vetores e uma matriz.

| Estrutura | Finalidade |
|---|---|
| `Semana` | Armazena as seis medições de cada um dos cinco dias. |
| `DiaMaiorVoltagem` | Armazena a maior tensão registrada em cada dia. |
| `Armazenamento` | Auxilia no armazenamento de valores utilizados durante os cálculos. |
| `QuantidadePicosPorDia` | Armazena a quantidade de picos identificados em cada dia. |

A matriz principal possui cinco linhas e seis colunas, representando os cinco dias úteis e suas respectivas medições.

## Tecnologias e Conceitos Utilizados

- **Linguagem:** C#
- **Ambiente:** Aplicação de console.
- **Estruturas de dados:** vetores e matrizes.
- **Estruturas de controle:** `if`, `else`, `for`, `while` e outras utilizadas no desenvolvimento.
- **Métodos:** organização e reutilização de trechos de código.
- **Variáveis:** armazenamento de valores inteiros e decimais.

## Execução do Projeto

Para executar o programa:

1. Tenha o .NET SDK instalado.
2. Clone este repositório:

   ```bash
   git clone https://github
