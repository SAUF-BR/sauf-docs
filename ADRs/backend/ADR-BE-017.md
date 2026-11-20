# ADR-BE-017 - Dados manuais das universidades e imagens em arquivos TOML versionados, guardados no Postgres

- Status: aceito (forma de mostrar o crédito das imagens no front ainda em aberto, P-11)
- Decisores: Carlos Eduardo Souza Favarão
- Data: 2026-11-20

## Contexto e Declaração do Problema

As telas de universidade mostram logo, foto de capa, ano de fundação e um texto "sobre", e os cards dos cursos têm espaço para uma imagem. Nenhuma fonte oficial entrega esses dados prontos: o Censo traz nome, endereço e cursos, mas não traz imagens, histórico nem data de fundação. Até aqui esses campos vinham `null` ([ADR-BE-010](ADR-BE-010.md), D-21).

A D-51 já previa um arquivo por universidade no scraper (`dados/ies/<sigla>.yaml`), mas não dizia onde ficam as imagens, como chegam à API, qual ano conta como fundação nem de onde as imagens podem vir. Como esse cadastro é feito poucas vezes, o time precisa de um processo fácil de lembrar e de ensinar.

Como cadastrar, validar, guardar e publicar os dados das universidades que só uma pessoa consegue escolher e conferir?

## Fatores da Decisão

- Histórico e revisão de quem mudou o quê;
- Sem pacote nem serviço novo;
- O mesmo caminho dos outros importadores (scraper → ingestão com `X-Api-Key`, [ADR-BE-008](ADR-BE-008.md));
- Só imagens que podemos publicar, com prova de origem e licença;
- Os importadores automáticos não podem apagar o trabalho manual;
- Um critério só para "ano de fundação".

## Opções Consideradas

- Opção 1: Arquivos TOML versionados no `sauf-scraper`, enviados por rotas de ingestão; imagens no Postgres
- Opção 2: Arquivos YAML no `sauf-scraper` (como dizia a D-51)
- Opção 3: Tela de administração no front, com papel de administrador
- Opção 4: Imagens num bucket (Supabase Storage) e só a URL no banco

## Resultado da Decisão

Opção escolhida: "Opção 1".

- **Arquivos** em `sauf-scraper/dados/`: `ies/<sigla>.toml` (ano de fundação, "sobre" em parágrafos, site, `[fontes]`, `[logo]` e `[capa]`) e `areas.toml` (um `[[area]]` por área Cine com `[area.imagem]`); as imagens ficam ao lado, em `img/`. O passo a passo está em `sauf-scraper/dados/README.md` (D-98);
- **TOML em vez de YAML**: o `tomllib` já vem com o Python, sem pacote novo; aceita texto de várias linhas com `"""`; não depende de indentação;
- **Envio**: `uv run sauf-scraper ies [--sigla X] [--dry-run]` e `uv run sauf-scraper areas [--codigo 07] [--dry-run]`. O scraper valida com Pydantic (campo faltando, imagem que não existe, formato, tamanho, licença sem autor) antes de enviar;
- **Rotas de ingestão** (com `X-Api-Key`, sem papel de administrador): `PUT /api/v1/ingestao/universidades/{codigoEmec}` substitui o bloco inteiro e é idempotente; `PUT /api/v1/ingestao/areas/{codigoCine}/imagem`. IES ou área que não existe: **422**, como no lote;
- **Imagens no Postgres (`BYTEA`)**, nas tabelas `instituicao_imagem` e `area_imagem`, com as regras da foto do perfil: JPG, PNG ou WebP conferidos pelo conteúdo, até 2 MB. Leitura pública em `GET /api/v1/universidades/{id}/logo`, `/capa` e `GET /api/v1/areas/{id}/imagem`, com `ETag` e cache de 7 dias; a URL devolvida leva `?v=<hash>` para trocar quando a imagem muda (D-99);
- **Imagens só do Wikimedia Commons**, com autor, licença, link da licença e página do arquivo guardados junto. Preferência por CC0 e domínio público; CC BY e CC BY-SA aceitas, com crédito; logos sem licença livre clara ficam de fora (D-100);
- **Imagem dos cursos = uma por área Cine**, por enquanto: o `imagemUrl` do card do curso usa a imagem própria do curso quando houver e, se não, a da área (D-101);
- **Ano de fundação = criação legal**: o ato que criou a instituição na forma atual, como a universidade apresenta no site oficial; a instituição de origem vai para o "sobre" (D-102);
- **Os importadores automáticos não mexem** no ano, no "sobre", no site nem nas imagens (D-103).

### Consequências Positivas

- Cada mudança fica no Git, com autor, data e revisão por PR, e os links das fontes ficam no próprio arquivo;
- Um processo só para todos os dados manuais, igual ao dos outros importadores, com `--dry-run`;
- Nenhuma dependência nova no scraper nem na API, e nenhum serviço a mais para configurar;
- Imagens com origem e licença registradas, prontas para mostrar o crédito;
- Rodar o Censo de novo não desfaz o cadastro manual.

### Consequências Negativas

- Quem cadastra precisa saber usar Git e rodar o scraper (mitigado pelo `dados/README.md`);
- Imagens no banco aumentam o tamanho do backup e passam pela API a cada leitura (mitigado pelo cache e pelo tamanho limitado; são cerca de 20 imagens);
- As imagens ficam duas vezes no Git (arquivo) e no banco;
- Até o front mostrar os créditos, as imagens CC BY e CC BY-SA ainda não cumprem a atribuição na tela;
- Os URLs absolutos das imagens dependem do endereço que chega à API; atrás de um proxy HTTPS em produção pode ser preciso configurar `server.forward-headers-strategy`.

## Prós e Contras das Opções

### Opção 1 - TOML versionado, ingestão e Postgres

- Bom, porque não exige pacote novo e aceita texto longo;
- Bom, porque reaproveita o caminho e a segurança da ingestão;
- Ruim, porque o TOML é menos conhecido que o YAML pelo time.

### Opção 2 - YAML no scraper

- Bom, porque já estava previsto na D-51 e é conhecido;
- Ruim, porque exige o PyYAML como dependência nova e erros de indentação passam despercebidos.

### Opção 3 - Tela de administração

- Bom, porque não exige Git nem terminal;
- Ruim, porque exige papel de administrador, telas e permissões novas, e perde o histórico revisável.

### Opção 4 - Bucket para as imagens

- Bom, porque tira as imagens do banco;
- Ruim, porque exige configurar o Storage, as chaves e as regras de acesso, só para cerca de 20 imagens.

## Links

- `sauf-api/docs/DECISOES.md`: D-98 a D-103, D-51, D-81 e P-11;
- `sauf-scraper/dados/README.md`: como registrar dados manuais;
- [ADR-BE-008](ADR-BE-008.md): ingestão com X-Api-Key;
- [ADR-BE-010](ADR-BE-010.md): campos sem fonte como `null`.
