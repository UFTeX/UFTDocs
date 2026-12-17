# Manual de Utilização e Elaboração de Documentos Administrativos e Atas de Defesa Utilizando a Classe `uftdocs.cls`

A classe `uftdocs` formata **documentos administrativos, normativos e o fluxo burocrático de encerramento de TCC/Estágio Supervisionado** da Universidade Federal do Tocantins (UFT): ofícios e memorandos, regimentos/resoluções (com artigos e parágrafos numerados), e — o recurso mais rico da classe — atas de defesa, declarações de orientação/banca e folhas de recomendação geradas quase inteiramente a partir de metadados.

Este manual explica as opções de classe e os comandos necessários para montar cada um desses documentos.

---

## 1. Pré-requisitos e Estrutura de Arquivos

```
meu-documento/
├── meu-documento.tex
├── uftdocs.cls
└── logos/
    ├── logouft.pdf
    └── logo-uab.pdf    ← usado apenas nos modos `uab` e `TCE`
```

## 2. Como Compilar

```bash
pdflatex meu-documento.tex
```

Não é necessário BibTeX. Documentos com `\makeAtaPG`/`\makeAtaPGnota` usam numeração de linha (`lineno`) e não precisam de passagens extras.

### Para quem mantém a classe

O arquivo-fonte é o `uftdocs.dtx`; o `uftdocs.cls` é gerado a partir dele. Para alterar a classe, edite o `.dtx` e regenere:

```bash
pdflatex uftdocs.ins     # gera uftdocs.cls
pdflatex uftdocs.dtx     # gera o manual uftdocs.pdf (rode duas vezes)
```

Depois de regenerar, copie o `uftdocs.cls` também para a pasta `Pacote gerar atas automaticamente/`.

## 3. Opções de Classe

```latex
\documentclass[<fonte>, <cor>, <layout>]{uftdocs}
```

### 3.1. Tamanho de Fonte (Padrão: 12pt)

* `10pt`
* `11pt`
* `12pt` (Padrão)

### 3.2. Identidade Visual (Cores)

* `consuni`: cor principal **Azul**.
* `consepe`: cor principal **Verde**.
* `geral`: cor principal **Amarela**, com texto da caixa de título em **Preto**.

### 3.3. Layouts Alternativos de Capa

| Opção | Efeito |
| :--- | :--- |
| *(nenhuma)* | Cabeçalho institucional padrão: Universidade/Campus/Curso à esquerda, logo da UFT à direita. |
| `uab` | Cabeçalho com dois logotipos: `logo-uab` à esquerda, `logouft` à direita. Usado em documentos ligados à UAB. |
| `TCE` | Layout semelhante ao `uab`, mas com esquema de cores branco/preto e espaçamento de linha reduzido (1,0) na caixa de título. |

### 3.4. Outras Opções

* `titlewithdate`: faz `\title{}` acrescentar automaticamente a data por extenso (dia, mês por extenso, ano) ao final de qualquer título declarado depois desta opção.

```latex
\documentclass[12pt, consuni]{uftdocs}                  % documento padrão
\documentclass[12pt, consuni, uab]{uftdocs}              % documento UAB
\documentclass[12pt, consuni, titlewithdate]{uftdocs}    % título com data por extenso
```

## 4. Comandos de Metadados

Devem ser declarados no **preâmbulo**, antes de `\begin{document}`.

| Comando | Argumentos | Função | Exemplo |
| :--- | :--- | :--- | :--- |
| `\title{#1}` | Título | Título do documento. | `\title{Memorando número 07/2025}` |
| `\descricao{#1}` | Texto | Assunto/descrição breve, impressa ao lado do título por `\maketitle`. | `\descricao{Solicitação de compra de equipamentos}` |
| `\department{#1}` | Curso | Curso/unidade acadêmica, exibido em maiúsculas no cabeçalho. | `\department{Ciência da Computação}` |
| `\author{#1}{#2}` | Nome, Sobrenome | Discente/autor(a) principal. **Não repetível** — cada chamada sobrescreve a anterior. | `\author{Ana}{Pereira}` |
| `\advisor{#1}{#2}{#3}{#4}` | Título, Nome, Sobrenome, Grau | Orientador. Repetível para coorientador(es). | `\advisor{Prof.}{Carlos}{Rocha}{Dr.}` |
| `\examiner{#1}{#2}{#3}` | Título, Nome, Sobrenome | Membro da banca. Repetível. **Atenção:** internamente o nome é montado na ordem Título Sobrenome Nome. | `\examiner{Prof.}{João}{Silva}` |
| `\status{#1}` | Texto | Resultado da avaliação (ex.: aprovado). Usado por `\makeAtaPG`/`\makeAtaPGnota`. Opcional: sem ele, a ata sai com uma linha em branco para preencher à mão. | `\status{aprovado}` |
| `\nota{#1}{#2}` | Número, Extenso | Nota final numérica e por extenso. Usado por `\makeAtaPGnota`. Opcional: sem ela, a ata sai com linhas em branco para preencher à mão. | `\nota{9,5}{nove vírgula cinco}` |
| `\class{#1}` | `TCC1`\|`TCC2`\|`ES` | Aceita **apenas** esses três valores. Qualquer outro deixa o campo indefinido e quebra a compilação dos comandos da Seção 6. | `\class{TCC1}` |
| `\titlePG{#1}` | Título do TCC | Título do Projeto de Graduação. Sua simples presença sinaliza aos comandos da Seção 6 que é um PG, não uma disciplina comum. | `\titlePG{Somadores Aproximados em FPGA}` |
| `\term{#1}{#2}` | Ano, Semestre | Período letivo. Usado por `\makeDeclaracaoPG`. | `\term{2025}{2}` |
| `\numberATA{#1}` | Número | Armazena um identificador de ata. **Atenção:** o valor não é impresso por nenhum comando da classe atualmente. | `\numberATA{003}` |
| `\city{#1}` | Cidade | Cidade do Campus. | `\city{Palmas}` |
| `\address{#1}` | Endereço | Endereço do Campus (cabeçalho). | `\address{Av. NS 15, Bloco B}` |
| `\cep{#1}` | CEP | CEP do Campus (cabeçalho). | `\cep{77000-000}` |
| `\phone{#1}` | Telefone | Telefone institucional (cabeçalho). | `\phone{(63) 3232-0000}` |
| `\mail{#1}` | E-mail | E-mail institucional (cabeçalho). | `\mail{propesq@uft.edu.br}` |

## 5. Estrutura do Documento (Ofícios, Memorandos, Regimentos)

```latex
\documentclass[12pt, consuni]{uftdocs}

% metadados aqui (Seção 4)

\begin{document}

\maketitle

Texto do documento.

\end{document}
```

`\maketitle` deve ser chamado uma única vez em documentos comuns; imprime o cabeçalho institucional, o logo e a caixa de título com a descrição ao lado (layout controlado pela Seção 3.3).

## 6. Documentos Prontos (TCC/Estágio)

Estes comandos geram o documento burocrático **inteiro** a partir dos metadados já declarados — chamam `\maketitle` internamente (às vezes mais de uma vez) e não devem ser combinados com texto adicional ao redor.

| Comando | Gera | Metadados necessários |
| :--- | :--- | :--- |
| `\makeAtaPG` | Ata de Defesa de Projeto de Graduação, resultado aprovado/reprovado (sem nota). Lista os examinadores com linha de assinatura. | `\class`, `\author`, `\titlePG`, `\advisor` (1+), `\examiner` (1+), `\department`, `\city`; `\status` é opcional |
| `\makeAtaPGnota` | Igual à anterior, mas com nota final numérica. | Os mesmos; `\nota` é opcional |
| `\makeRecomendacao` | Uma folha de recomendações por examinador (um `\maketitle` + uma página por `\examiner`), com área pautada para anotações manuscritas e linha de assinatura. | `\class`, `\author`, `\titlePG`, `\advisor` (1+), `\examiner` (1+), `\department`, `\city` |
| `\makeDeclaracaoPG` | Duas declarações em sequência: (1) participação em banca, repetida por `\examiner`; (2) orientação, com texto condicional conforme `\titlePG` esteja ou não definido. Sem `\examiner`, gera só a declaração de orientação (caso do Estágio Supervisionado, ver `declaracao_estagio.tex`). O nome antigo `\makeDeclaracao` continua aceito. | `\class`, `\author`, `\advisor` (1+), `\examiner` (0+), `\department`, `\city`, `\term`; `\titlePG` se for um Projeto de Graduação |

```latex
\documentclass[12pt, consuni]{uftdocs}

\department{Ciência da Computação}
\city{Palmas}
\class{TCC1}
\author{Ana}{Pereira}
\titlePG{Implementação de Somadores Aproximados em FPGA}
\advisor{Prof.}{Carlos}{Rocha}{Dr.}
\examiner{Prof.}{João}{Silva}
\examiner{Profa.}{Maria}{Souza}
\status{aprovado}

\begin{document}
\makeAtaPG
\end{document}
```

## 7. Ferramentas para Documentos Normativos

Para regimentos, resoluções e portarias:

```latex
\artigo Este regimento disciplina o funcionamento do laboratório.

\begin{paragrafos}
  \paragrafo Texto do primeiro parágrafo.
  \paragrafo Texto do segundo parágrafo.
\end{paragrafos}
```

* `\artigo` numera automaticamente no formato **Art. Nº.** (ordinal até o 9º, cardinal a partir do 10º).
* `\paragrafo`, dentro do ambiente `paragrafos`, numera no formato **§ Nº.**
* `\cortado{texto}` risca o texto — útil para marcar trechos revogados em minutas de alteração normativa.
* O pacote `easylist` já vem configurado para listas no padrão jurídico: incisos (algarismos romanos), alíneas (letras minúsculas) e itens.

## 8. Formatação Automática

* **Margens:** `a4paper`, `top=2cm`, `bottom=2cm`, `left=3cm`, `right=1.5cm`.
* **Espaçamento:** 1,5 entre linhas; recuo de parágrafo de 2,5 cm.
* **Capítulos:** numerados em algarismos romanos, em caixa colorida.
* **Seções:** numeradas em arábico, em caixa colorida.

## 9. Exemplo Completo (Declaração de Orientação e Banca)

```latex
\documentclass[12pt, consuni]{uftdocs}

\address{Av. NS 15, Bloco B}
\cep{77000-000}
\phone{(63) 3232-0000}
\mail{propesq@uft.edu.br}
\city{Palmas}
\department{Ciência da Computação}

\class{TCC1}
\author{Ana}{Pereira}
\titlePG{Implementação de Somadores Aproximados em FPGA}
\advisor{Prof.}{Carlos}{Rocha}{Dr.}
\examiner{Prof.}{João}{Silva}
\examiner{Profa.}{Maria}{Souza}
\term{2025}{2}

\begin{document}
\makeDeclaracaoPG
\end{document}
```

## 10. Notas e Limitações

* `\numberATA` armazena um valor que não é impresso por nenhum comando da classe atualmente.
* `\author` não é repetível — para documentos com múltiplos discentes, será necessário ajuste manual (a classe não suporta isso nativamente).
* `\class` só aceita `TCC1`, `TCC2` ou `ES`; qualquer outro valor quebra a compilação dos comandos da Seção 6.
* `\examiner` imprime o nome na ordem Título Sobrenome Nome — diferente da ordem natural Nome Sobrenome usada em `\advisor`.
* As imagens institucionais (`logouft`, e `logo-uab` nos modos `uab`/`TCE`) precisam estar acessíveis ao compilador.
