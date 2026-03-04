![License](https://img.shields.io/badge/License-MIT%20/%20CC--BY--NC%204.0-blue)

# Uma Investigação Empírica da Relação entre Escravidão e Violência Letal no Brasil Contemporâneo

**Autora:** Bruna Sineta Scarpioni\
**Instituição:** Universidade Federal de São Carlos (UFSCar)\
**Ano da Defesa (utilizado em citações):** 2023\
**Ano da Publicação após Revisão:** 2026\
**Orientador:** Prof. Dr. Geraldo Edmundo Silva Júnior

Este repositório contém os dados, códigos e a dissertação completa referentes ao trabalho de mestrado homônimo, defendido em 2023 e publicado em 2026 após extensa revisão. O objetivo é garantir a transparência e a reprodutibilidade dos resultados apresentados no documento final.

## Estrutura

-   `dissertacao/`: Versão final, em PDF, da dissertação publicada no Repositório UFSCar.
-   `dados/original/`: Arquivos originais utilizados para compor a base de dados final utilizada para as estimações, coletados entre 2019 e 2021.
-   `dados/processed/`: Base limpa (.csv) utilizada nas estimações.
-   `codigo/`: Scripts em R para reprodução das análises.
-   `output/`: Tabelas e figuras geradas pelos scripts.

## Observações

**Contexto da Coleta de Dados (2019-2021):** devido às restrições de acesso e estabilidade das plataformas oficiais (IBGE-SIDRA, DATASUS, etc.) durante o período da pesquisa, a consolidação inicial dos dados foi realizada manualmente. Os originais estão na pasta `dados/raw/`. A base de dados criada e tratada é o arquivo *database*, na pasta `dados/processed/`.

**Reprodutibilidade:** Para garantir que os resultados gerados pelo usuário sejam idênticos aos da dissertação publicada, todas as estimações utilizam os dados do arquivo *database*. Para estudos subsequentes, está em desenvolvimento uma pipeline de extração e limpeza de dados automatizada em R, em repositório separado.

## Como Reproduzir

Certifique-se de ter instalado em seu computador:

-   [Git](https://git-scm.com/) (para versionamento)

-   [R](https://cran.r-project.org/) (versão 4.0 ou superior)

-   [RStudio](https://posit.co/download/rstudio-desktop/)

Feito isso:

1.  No RStudio, clique no menu `File` \> `New Project` \> `Version Control` \> `Git`.
2.  No campo **Repository URL**, cole: `https://github.com/brunascarpioni/Dissertacao_2023`
3.  Clique em **Create Project**: o RStudio vai baixar todos os arquivos para uma pasta no seu computador e abrir o projeto automaticamente.
4.  Dentro da pasta criada pelo seu computador, abra o arquivo **dissertacao.Rproj** no RStudio.
5.  Este projeto utiliza o pacote `renv` para travar as versões das bibliotecas usadas para obter os resultados.
6.  Execute o comando `renv::restore()` no console do RStudio para instalá-las.
7.  Rode os scripts na pasta `codigo/` em ordem numérica.

## Como Citar

Se utilizar este repositório em sua pesquisa, por favor cite:

``` bibtex
@mastersthesis{scarpioni2023escravidao,
  title={Uma Investigação Empírica da Relação entre Escravidão e Violência Letal no Brasil Contemporâneo},
  author={Scarpioni, Bruna Sineta},
  year={2023},
  school={Universidade Federal de S{\~a}o Carlos},
  url={https://github.com/brunascarpioni/Dissertacao_2023}
}
```

## Licença

-   Código: MIT
-   Dados e Texto: CC-BY-NC 4.0
