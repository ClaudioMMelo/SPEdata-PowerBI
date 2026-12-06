# SPEdata Dashboard — do banco de dados ao Power BI

![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-165abf)
![SQL](https://img.shields.io/badge/SQL-0e4097)

Dashboard interativo em Power BI construído sobre o **SPEdata**, um banco MySQL com séries econômicas tratadas de várias organizações (IBGE, CNI, FGV e outras). Qualquer pessoa escolhe a série que procura por filtros e vê a evolução em gráfico, junto com indicadores de variação, **sem escrever uma linha de SQL**.

![Dashboard SPEdata](assets/screenshots/dashboard.png)

## Sumário

1. [Contexto e problema](#contexto-e-problema)
2. [Solução](#solução)
3. [Arquitetura](#arquitetura)
4. [Modelo de dados](#modelo-de-dados)
5. [Como foi construído](#como-foi-construído)
6. [Principais medidas DAX](#principais-medidas-dax)
7. [Desafios e soluções](#desafios-e-soluções)
8. [Habilidades demonstradas](#habilidades-demonstradas)
9. [Como reproduzir](#como-reproduzir)
10. [Próximos passos](#próximos-passos)
11. [Autor](#autor)

## Contexto e problema

O SPEdata guarda séries econômicas já tratadas e organizadas, mas consultá-las exigia conhecimento de SQL. O objetivo foi criar uma interface visual em que um usuário sem conhecimento técnico filtre uma série pelos seus atributos (fonte, unidade, frequência, nome) e veja o histórico de valores.

## Solução

Um dashboard em Power BI conectado ao banco MySQL, com:

- **Filtros** por fonte, unidade, frequência e nome da série
- **Gráfico de linhas** que só exibe dados quando **uma única série** está selecionada, evitando somar séries com unidades diferentes
- **Título dinâmico**, que mostra o nome da série escolhida
- **Cartões de indicadores:** último valor, valor anterior, valor de um ano atrás, data do último valor e código da série
- **Cartões de variação** contra o registro anterior e contra o mesmo mês do ano anterior
- **Filtro de período**, para ver o gráfico de um ano até outro
- **Identidade visual própria**, com paleta de cores e layout pensados para o usuário final

## Arquitetura

```
 Arquivo SPEdata.sql  ──►  MySQL (banco "spedata")  ──►  Power BI Desktop  ──►  Dashboard
 (ou servidor MySQL)       tabelas: metadados, dados     modo Importar            filtros, gráfico
                                                         modelo + medidas DAX     e cartões
```

A fonte de dados pode ser trocada entre o banco local e um servidor, sem refazer o dashboard, desde que as tabelas e colunas sejam as mesmas.

## Modelo de dados

Duas tabelas ligadas por `idserie`, em relacionamento **um para muitos** (`metadados` 1 → N `dados`), com filtro cruzado de `metadados` para `dados`.

**`metadados`** (uma linha por série)

| Coluna | Descrição |
|---|---|
| `idserie` | Identificador da série (chave primária) |
| `codigo` | Código da série (ex.: `PIB_3.4_var_acum_ano`) |
| `nome` | Nome da série |
| `descricao` | Descrição |
| `frequencia` | Frequência (ex.: mensal, trimestral, anual) |
| `unidade` | Unidade de medida |
| `fonte` | Instituição de origem |
| `publica` | Indica se a série é pública |

**`dados`** (uma linha por data de cada série): `idserie`, `data`, `valor`.

## Como foi construído

1. **Entendimento do banco.** Análise das duas tabelas e de como uma série (`metadados`) se relaciona com os seus valores (`dados`).
2. **Ambiente local.** Instalação do MySQL Server e do Workbench e restauração do arquivo `.sql` pela linha de comando, que se mostrou mais confiável do que abrir o arquivo no Workbench.
3. **Conexão com o Power BI.** Instalação do MySQL Connector/NET e conexão ao banco `spedata` no modo **Importar**.
4. **Modelagem.** Criação do relacionamento um para muitos entre as tabelas e conferência da direção do filtro.
5. **Interatividade.** Segmentações com as colunas de `metadados`, com seleção única no nome da série, e filtro de período por ano.
6. **Medidas DAX.** Cartões de último valor, valor anterior, valor de um ano atrás e variações, todos condicionados a uma única série selecionada.
7. **Design.** Paleta de cores baseada na identidade visual da instituição, fundo próprio e layout organizado em filtros, cartões e gráfico.
8. **Portabilidade.** Migração do projeto para outro computador, mostrando que o `.sql` e o arquivo do dashboard bastam para reconstruir tudo.

## Principais medidas DAX

As medidas completas estão em [`dax/medidas.dax`](dax/medidas.dax). Três exemplos:

**Último valor da série selecionada**

```dax
Último Valor =
IF(
    HASONEVALUE(metadados[idserie]),
    VAR ultimaData = MAX(dados[data])
    RETURN
        CALCULATE(SUM(dados[valor]), dados[data] = ultimaData)
)
```

**Variação contra o registro anterior**

```dax
Variação vs Anterior =
VAR atual = [Último Valor]
VAR ant = [Valor Anterior]
RETURN
    IF(NOT ISBLANK(atual) && NOT ISBLANK(ant), atual - ant)
```

**Título dinâmico do gráfico**

```dax
Título Gráfico =
SELECTEDVALUE(metadados[nome], "Selecione uma série")
```

## Desafios e soluções

| Desafio | Solução |
|---|---|
| O instalador do MySQL exigia o Visual C++ Redistributable | Instalação do componente da Microsoft antes do MySQL |
| O comando de importação falhava com o operador `<` | Execução no Prompt de Comando, já que o PowerShell não aceita esse operador |
| Após trocar de computador, o Power BI não autenticava | Recriação das credenciais, que ficam salvas por máquina |
| Sem série selecionada, o gráfico somava todas as séries (picos em escala de trilhões) | Medida com `HASONEVALUE`, que só devolve valor para uma única série |
| Cartões de variação mostravam `-1` sem série selecionada, porque `BLANK() - 1 = -1` no DAX | Verificação com `NOT ISBLANK` antes do cálculo |
| O valor de "um ano atrás" falhava quando o dia da data diferia | Comparação por ano e mês, em vez da data exata |
| A data do último valor aparecia com horário | Formato de data aplicado na própria medida |

## Habilidades demonstradas

- Modelagem relacional e relacionamentos entre tabelas
- SQL e administração básica de MySQL (instalação, importação e conferência de dados)
- Conexão entre banco de dados e ferramenta de BI
- Power BI: modelo de dados, segmentações, interações entre visuais e design de dashboard
- DAX: `CALCULATE`, `VAR`, `HASONEVALUE`, `SELECTEDVALUE`, `EDATE`, `DIVIDE`
- Experiência do usuário: filtros claros, avisos e títulos dinâmicos
- Documentação e versionamento com Git e GitHub

## Como reproduzir

O passo a passo completo está em [`docs/conexao-mysql-powerbi.md`](docs/conexao-mysql-powerbi.md).

> Os dados do SPEdata não estão neste repositório. O banco é de uso institucional, e o arquivo de dados deve ser obtido com o responsável.

## Próximos passos

- Atualização agendada dos dados no Power BI Service
- Usuário somente leitura para o Power BI acessar o banco
- Consulta das mesmas séries por um script em Python

## Autor

**Claudio Simões Pereira Miglio de Melo**
Estudante de Ciência de Dados e Machine Learning

[LinkedIn](COLE-AQUI-O-LINK-DO-SEU-PERFIL)
