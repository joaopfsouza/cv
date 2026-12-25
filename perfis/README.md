# Perfis

Esta estrutura permite manter currículos de diferentes pessoas sem misturar dados.

## Convenção

- `cv_<nome_slug>.yaml`: fonte de um perfil na raiz do repositório.
- `perfis/<nome_slug>/cadastro.yaml`: metadados opcionais do perfil, como objetivo, arquivos e pendências.
- `analises/<nome_slug>.md`: análise geral ou avaliação específica de cada perfil.
- `historico/`: registro obrigatório de todas as interações, independentemente da pessoa.

## Regras

- Use um slug em letras minúsculas, sem espaços e separado por hífen em nomes de diretórios.
- No arquivo raiz, use o mesmo nome em formato de arquivo e com underscore: `cv_flavia_casimiro.yaml`.
- Não copie fatos de outro perfil. Cada pessoa deve ter sua própria fonte de verdade.
- Campos desconhecidos devem ser `null` ou vazios; não substitua dúvida por suposição.
- João Paulo não é afetado por esta estrutura e continua tendo seus YAML completos e resumidos na raiz.
