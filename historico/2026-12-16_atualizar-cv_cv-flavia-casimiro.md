# 2026-12-16 · atualizar-cv · Currículo separado para Flávia Casimiro

## Pedido
Criar o arquivo raiz `cv_flavia_casimiro.yaml`, em formato RenderCV, usando exclusivamente o conteúdo-fonte fornecido pelo usuário. Manter o perfil separado e não alterar os arquivos ou fontes de João Paulo. Não gerar PDF nem LinkedIn.

## Informações fornecidas pelo usuário
- Nome: Flávia Casimiro de Lima; headline de origem: “Assistente Administrativa | Departamento Pessoal | Faturamento”.
- Local: Itapecerica da Serra/SP; telefone: (11) 99319-2025; e-mail: flavia.casilima@gmail.com; LinkedIn: `linkedin.com/in/flávia-casimiro` (username com acento preservado: `flávia-casimiro`).
- “Profissional com mais de 9 anos de experiência nas áreas Administrativa, Recursos Humanos e Faturamento”, nos segmentos de logística, transporte, distribuição de combustíveis e serviços.
- Objetivo informado: atuar como Assistente Administrativa, contribuindo também em atividades de Recursos Humanos, Departamento Pessoal, Faturamento e Back Office.
- Competências informadas: recrutamento e seleção, triagem de currículos, entrevistas, admissão, demissão, integração, controle de ponto e EPIs, exames ocupacionais, apoio à folha de pagamento; emissão de NF-e, CT-e, MDF-e e GNRE; PINs para áreas incentivadas pela SUFRAMA; atendimento, CRM, cadastros, propostas, pedidos, relatórios e suporte operacional.
- Sistemas: Protheus, JDE, Contmatic Phoenix, DIMEP Kairos, DLX, ZEUS, Orion, Gescor e CRM integrado ao Gescor. Pacote Office (Excel, Word e Outlook) intermediário; Canva. Espanhol básico.
- Experiências e períodos: São Leopoldo T.R.R. Diesel Ltda. — Assistente Administrativa / Comercial, 02/2024–06/2026; Fonte Rocha Branca Ltda. - ME — Auxiliar Administrativa, 05/2021–02/2024; WorkCar Transporte de Veículos — Auxiliar Administrativa, 09/2019–10/2020; DHL Express (Brazil) Ltda. — Assistente Administrativa, 10/2017–05/2019; Transmaroni Transporte Rodoviário — Auxiliar Administrativa Pleno, 10/2016–10/2017; Aman Comércio de Calçados e Bolsas Ltda. — Vendedora, 03/2011–05/2015.
- O usuário informou atividades e quantidades de cada experiência, incluindo suporte a 13 assessores, 15 a 20 propostas/orçamentos diários, 5 a 10 cadastros diários e mais de 100 mensais, entrevistas em média 10 ou mais por dia e mais de 1.000 notas fiscais por dia na DHL. Os números foram mantidos sem estimativas adicionais.
- Formação: Tecnólogo em Gestão de Recursos Humanos — Universidade Anhanguera — concluído em 12/2013; Técnico em Administração — Senac Taboão da Serra — conclusão prevista para 2027.

## Perguntas e respostas
- Nenhuma. O conteúdo-fonte fornecido foi suficiente para a criação solicitada.

## O que foi feito
- Criado `cv_flavia_casimiro.yaml` com headline, resumo, objetivo, competências, seis experiências com highlights, formação e idioma.
- Mantida a data de São Leopoldo como 02/2024–06/2026 e o username do LinkedIn com acento.
- Não alterados `cv_joao_paulo*.yaml` ou outras fontes do perfil de João Paulo.
- Não gerados PDF nem textos de LinkedIn.
- Validado `cv_flavia_casimiro.yaml` com PyYAML via `uv run --with pyyaml`; a carga YAML foi concluída e as seis experiências foram reconhecidas.
- Validado o schema RenderCV com `uvx --from "rendercv[full]" rendercv render`; o RenderCV informou “Your CV is ready” com geração de PDF, Markdown, HTML, PNG e Typst desativada.
- Criados `perfis/README.md`, `templates/analise-curriculo.md`, `perfis/flavia-casimiro/cadastro.yaml` e `analises/cv_flavia_casimiro.md`.
- Conferido que o YAML da Flávia não contém referências a João Paulo, à carreira DevOps ou aos dados profissionais dele.
- Realizada análise geral sem vaga específica, com nota 8,2/10 e ATS 88/100.

## Decisões e preferências
- Currículo de Flávia em arquivo raiz próprio, sem misturar informações com o perfil de João Paulo.
- Usar apenas os fatos fornecidos, com termos ATS presentes no conteúdo-fonte e sem inflar responsabilidades ou senioridade.

## Pendências
- Confirmar, com a candidata, os locais das empresas, nível detalhado de Espanhol, cursos/certificações e eventuais resultados financeiros ou mudanças de cargo.
- Não foram necessários ajustes reais de parsing ou schema no arquivo da Flávia.
