# 2026-12-16 · orientador · Comparação de temas RenderCV para Flávia

## Pedido
Usar o currículo atualizado enviado em PDF, ajustar somente o layout sem mudar o texto e gerar uma versão PDF para cada tema padrão do RenderCV para comparação.

## Informações fornecidas pelo usuário
- O novo PDF inclui as localidades das experiências em Itapecerica da Serra/SP e Embu das Artes/SP.
- O novo PDF inclui os cursos de Recrutamento e Seleção, Excel, Informática Aplicada (Office), Rotinas Administrativas, Secretariado e Administração, com instituições e anos informados.
- O usuário pediu que o texto original seja mantido, variando apenas os layouts.

## Perguntas e respostas
- Nenhuma. O conteúdo do novo PDF e a solicitação de gerar todos os temas padrão foram suficientes.

## O que foi feito
- Atualizado `cv_flavia_casimiro.yaml` para refletir o texto, as localidades e os cursos do PDF mais recente, sem reescrever o conteúdo.
- Estendido `scripts/gerar_cv.py` com opção repetível `--theme` para gerar perfis independentes em temas distintos sem sobrescrever variantes.
- Atualizado `CLAUDE.md` com os temas padrão do RenderCV 2.8.
- Gerados PDFs para `classic`, `ember`, `engineeringclassic`, `engineeringresumes`, `harvard`, `ink`, `moderncv`, `opal` e `sb2nov`, junto com os respectivos Markdown.
- A análise existente foi identificada como referente à versão anterior e recebeu essa ressalva; não foi recalculada.
- Currículos e saídas de João Paulo não foram alterados.

## Decisões e preferências
- Preservar o texto do PDF atualizado e comparar temas padrão, sem alterar a redação para cada layout.

## Pendências
- Flávia/usuário poderá escolher o tema preferido para futuras gerações.
