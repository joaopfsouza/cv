# 2026-12-16 · orientador · Geração do PDF de Flávia Casimiro

## Pedido
Gerar o PDF do currículo `cv_flavia_casimiro`.

## Informações fornecidas pelo usuário
- O usuário pediu a geração do PDF a partir de `cv_flavia_casimiro.yaml`.

## Perguntas e respostas
- Nenhuma.

## O que foi feito
- Adicionada a opção `--source` em `scripts/gerar_cv.py` para gerar um perfil RenderCV independente em português no fluxo padrão de pastas `rendercv_output/AAAAMMDD/` e `rendercv_output/latest/`.
- Atualizado `CLAUDE.md` com o uso da opção para perfis independentes.
- Gerado PDF e Markdown para Flávia em `rendercv_output/20261216/` e cópias em `rendercv_output/latest/`.
- O fluxo normal de geração dos currículos do João permanece inalterado.

## Decisões e preferências
- Usar o fluxo padronizado de geração para perfis independentes, sem alterar arquivos ou saídas de João Paulo.

## Pendências
- Nenhuma.
