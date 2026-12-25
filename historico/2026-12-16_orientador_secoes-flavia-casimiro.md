# 2026-12-16 · orientador · Ordem das seções de Flávia Casimiro

## Pedido
Reordenar as seções do currículo gerado para resumo, experiências profissionais, conhecimentos/competências e sistemas, formação acadêmica e idiomas. Remover `objetivo` do currículo geral, preservar o objetivo como metadado no cadastro do perfil e regenerar PDF e Markdown pelo fluxo oficial.

## Informações fornecidas pelo usuário
- A ordem desejada é: (1) resumo, (2) experiências profissionais, (3) conhecimentos/competências e sistemas, (4) formação acadêmica, (5) idiomas.
- O objetivo genérico não deve aparecer no currículo geral; deve permanecer em `perfis/flavia-casimiro/cadastro.yaml` para futura personalização por vaga.
- A geração deve usar `uv run scripts/gerar_cv.py --source cv_flavia_casimiro.yaml --date 2026-12-16`, sem ajustes manuais de ambiente, para validar a correção UTF-8 no processo RenderCV.

## Perguntas e respostas
- **P:** Manter o objetivo genérico no currículo geral?
  **R:** Não. O usuário aprovou mantê-lo fora do currículo geral, preservado como metadado para personalização por vaga.

## O que foi feito
- Em `cv_flavia_casimiro.yaml`, removida a seção `objetivo` e reordenadas as seções restantes para resumo, experiências, conhecimentos, formação e idiomas. Os textos e fatos das demais seções foram preservados.
- Mantido inalterado o objetivo em `perfis/flavia-casimiro/cadastro.yaml`.
- Atualizado `historico/README.md` com este registro.
- Regenerados o PDF e o Markdown pelo fluxo oficial; conferida no Markdown a ordem das seções solicitada.

## Decisões e preferências
- Não exibir objetivo genérico no currículo geral; reaproveitar o objetivo do cadastro somente em personalizações para vagas.
- Não alterar currículos ou saídas de João Paulo.

## Pendências
- Nenhuma.
