# Sistema de Análise de Tipos e Batalhas Pokémon em Prolog

Projeto acadêmico desenvolvido em equipe para aplicar conceitos de **programação lógica** utilizando **Prolog**. O sistema representa relações de efetividade entre os tipos de Pokémon e utiliza regras e inferências para calcular resultados, gerar relatórios e analisar confrontos entre equipes.

## Objetivo

Modelar, por meio de fatos e regras lógicas, as relações de efetividade entre tipos Pokémon e utilizar essas informações para realizar consultas e simulações de batalhas em diferentes formatos.

## Funcionalidades

- **Análise de efetividade:** identifica ataques super efetivos, pouco efetivos e sem efeito. Quando não há uma relação específica cadastrada, o resultado é considerado neutro.
- **Combinação de tipos:** calcula o resultado de ataques contra Pokémon que possuem um ou dois tipos, considerando a combinação das efetividades individuais.
- **Relatórios por tipo:** apresenta vantagens ofensivas, fraquezas defensivas, imunidades, fraquezas ofensivas e vantagens defensivas.
- **Relatórios de tipos combinados:** reúne informações sobre Pokémon com dois tipos e calcula suas vulnerabilidades e resistências combinadas.
- **Batalhas 1x1 e 2x2:** compara as efetividades dos confrontos e determina o resultado com base nas pontuações calculadas.
- **Batalhas 6x6:** valida as equipes, analisa os 36 confrontos possíveis entre os integrantes e calcula a pontuação total de cada time.
- **Análise de equipes:** na implementação com equipes nomeadas, apresenta pontuações individuais, totais e fraquezas recorrentes dos times.

## Tecnologias

- **Prolog** — representação de fatos, definição de regras, inferências e processamento das consultas.
- **SWI-Prolog** — ambiente recomendado para carregar e executar os arquivos do projeto.

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| `pokemonprolog1x12x26x6.pl` | Implementação consolidada com regras de efetividade, relatórios e mecanismos de batalha 1x1, 2x2 e 6x6. |
| `pokemonprolog6x6luiz.pl` | Implementação voltada à análise de equipes 6x6, com cadastro de Pokémon, times predefinidos, pontuação individual e análise de fraquezas recorrentes. |
| `Apresentacao_Prolog_Pokemon_14_slides_com_referencias.pdf` | Material de apresentação do projeto. |

## Como executar

1. Instale o [SWI-Prolog](https://www.swi-prolog.org/).
2. Baixe ou clone este repositório.
3. Abra um terminal na pasta do projeto e inicie o Prolog:

```bash
swipl
```

4. No prompt do Prolog, carregue a implementação consolidada:

```prolog
?- consult('pokemonprolog1x12x26x6.pl').
```

### Exemplos de consultas

**Consultar o relatório de um tipo:**

```prolog
?- relatorio_tipo(eletrico).
```

**Consultar o relatório de dois tipos combinados:**

```prolog
?- relatorio_tipo(agua, voador).
```

**Verificar a efetividade de um ataque contra um tipo:**

```prolog
?- resultado_ataque(fogo, grama, Resultado).
```

**Verificar a efetividade contra um Pokémon de dois tipos:**

```prolog
?- resultado_ataque(eletrico, agua, voador, Resultado).
```

**Simular uma batalha 1x1:**

```prolog
?- batalha(fogo, voador, agua, gelo, Resultado).
```

**Simular uma batalha 2x2:**

```prolog
?- batalha_2x2(
    fogo, voador,
    agua, gelo,
    agua, voador,
    grama, veneno,
    Resultado
).
```

**Analisar duas equipes 6x6:**

Cada Pokémon é informado como uma lista com um ou dois tipos. O exemplo abaixo utiliza seis Pokémon em cada equipe:

```prolog
?- analisar_times(
    [[fogo, voador], [agua], [grama, veneno],
     [fantasma, veneno], [dragao, voador], [lutador]],
    [[agua, voador], [pedra, sombrio], [inseto, metal],
     [psiquico], [fogo], [gelo, terra]]
).
```

### Implementação com equipes predefinidas

O arquivo `pokemonprolog6x6luiz.pl` contém equipes nomeadas (`time_a` e `time_b`) e uma rotina de demonstração inicial. Depois de carregar o arquivo, também é possível solicitar a comparação das equipes cadastradas:

```prolog
?- comparar_times(time_a, time_b).
```

> **Observação:** os nomes dos tipos devem ser informados como átomos em minúsculas e sem acentos, conforme cadastrados no código (por exemplo: `eletrico`, `agua`, `psiquico`).

## Organização e colaboração

O projeto foi desenvolvido colaborativamente por uma equipe de seis integrantes. **Hebert Torres Correia da Silva atuou na coordenação e liderança da equipe**, acompanhando a produção ao longo de suas etapas e participando da organização, integração e evolução do trabalho.

As atividades técnicas foram distribuídas entre os integrantes, abrangendo a construção e ampliação das relações entre os tipos, a implementação das modalidades de batalha, os cálculos de efetividade e a elaboração dos relatórios. O desenvolvimento e as decisões foram construídos de forma colaborativa.

## Escopo

O sistema é uma aplicação didática de programação lógica. As simulações utilizam as relações de efetividade e as regras de pontuação implementadas no projeto; portanto, não representam todas as mecânicas presentes nos jogos oficiais de Pokémon.
