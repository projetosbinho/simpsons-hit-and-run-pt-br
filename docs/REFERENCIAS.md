# Referências técnicas

## Port Android de referência

- Repositório: https://github.com/Carlox33/The-Simpsons-Hit-and-Run-Android
- Branch consultada: `master`
- Finalidade: consulta técnica para compreender a arquitetura Android e a integração de idiomas do jogo.

### Situação de licença e direitos

Na consulta realizada em 23/12/2026, não foi identificada uma licença no repositório de referência. A ausência de uma licença não concede permissão automática para copiar, modificar ou redistribuir seu código.

Por esse motivo:

- O repositório original será mantido intacto.
- Este projeto não incorpora cópias do código-fonte do port.
- O código do port será usado apenas como referência para estudo.
- Qualquer reutilização futura dependerá de autorização expressa do titular dos direitos ou de uma licença aplicável.
- As ferramentas e implementações próprias deste projeto devem ser desenvolvidas separadamente e ter sua origem documentada.

## Escopo deste projeto

Este repositório é dedicado à tradução PT-BR de **The Simpsons: Hit & Run** para Android. A opção de idioma no jogo deverá aparecer como **Português do Brasil**, sem substituir os idiomas originais.

A licença MIT deste repositório aplica-se somente aos arquivos originais que forem criados e licenciados aqui. Ela não concede direitos sobre o jogo, seus recursos proprietários ou o código de terceiros.

## Arquivos do port consultados

- `code/presentation/language.cpp`
- `code/presentation/gui/bootup/guimanagerlanguage.cpp`
- `code/presentation/gui/bootup/guiscreenlanguage.cpp`
- `code/presentation/gui/guitextbible.h`
- `libs/scrooby/inc/Enums.h`
- `libs/scrooby/src/FeTextBible.cpp`
- `libs/scrooby/src/FeLoaders.cpp`

Esses arquivos foram consultados para entender a detecção de idioma, o seletor de idiomas e o carregamento das tabelas TextBible. Nenhum deles foi copiado para este repositório.
