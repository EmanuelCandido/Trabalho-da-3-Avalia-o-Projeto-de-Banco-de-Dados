# NOMA — loja virtual com banco de dados poliglota

Trabalho da 3ª avaliação da disciplina **Projeto de Banco de Dados**, feito em dupla.

A **NOMA** é uma loja virtual fictícia de roupas e acessórios criada para o trabalho. O cliente navega pelo catálogo, monta o carrinho e finaliza a compra pelo WhatsApp. O administrador entra num painel restrito para cadastrar produtos, acompanhar os pedidos e mudar a vitrine da loja. Por trás disso, o sistema usa **três bancos de dados**, cada um na tarefa em que ele funciona melhor.

No Trabalho de Composição (banco vetorial + RAG), a loja ganhou uma **assistente de compras**. Ela responde dúvidas de tecido, tamanho, troca e frete usando só o que está guardado nos bancos da loja, e mostra de onde tirou cada informação. Os vetores ficam no PostgreSQL do Supabase com a extensão **pgvector**, os embeddings e as respostas vêm do **Gemini**, e o **n8n** atualiza o índice quando um produto muda.

**Versão online:** https://noma-demo-six.vercel.app

**Painel do administrador:** https://noma-demo-six.vercel.app/admin

- **E-mail:** `admin@noma.local`
- **Senha:** `adminnoma`

![Página inicial da NOMA](docs/telas/inicio.jpg)

## Sumário

- [Vídeos](#vídeos)
- [Telas](#telas)
- [O que a loja faz](#o-que-a-loja-faz)
- [Os três bancos de dados](#os-três-bancos-de-dados)
- [Banco vetorial e RAG](#banco-vetorial-e-rag)
- [Parte técnica](#parte-técnica)
  - [Como rodar](#como-rodar)
  - [Publicação na Vercel](#publicação-na-vercel)
  - [Arquitetura](#arquitetura)
  - [Modelo de dados](#modelo-de-dados)
  - [Desempenho](#desempenho)
- [Documentação](#documentação)

## Vídeos

### Prévia animada (5 min 30 s)

Versão editada e animada da demonstração, com efeitos sonoros gravados de bibliotecas livres.

https://github.com/user-attachments/assets/2843d9fe-3254-4eec-995a-1edb0c9d8d6d

### Vídeo explicativo (9 min)

Passeio pelo sistema em funcionamento: a loja (vitrine, filtros, produto, carrinho e compra pelo WhatsApp) e depois o painel do administrador (dashboard, cadastro de produto, documento no MongoDB, pedidos, vitrine e configurações).

https://github.com/user-attachments/assets/c059524d-9ed4-4378-88c1-4e9ff67be009

### Banco vetorial + RAG (4 min 27 s)

Demonstração do Trabalho de Composição. Começa com a mesma pergunta respondida sem RAG, quando o modelo inventa o valor do frete grátis, e com RAG, quando ele consulta o banco vetorial, acerta e cita a política da loja. Depois mostra os embeddings e a tabela no pgvector, o chat "Pergunte à NOMA", o laboratório de RAG do painel, a busca por significado, as peças parecidas e o n8n indexando um produto novo.

https://github.com/user-attachments/assets/c26f9889-202b-4beb-8697-b7ead0512476

## Telas

As telas da loja seguem o protótipo do Figma feito pela dupla. As do painel, a janela de finalização e as do assistente foram criadas no mesmo estilo. As fotos dos produtos e os banners são fictícios, gerados com IA.

### Loja

| Listagem com filtros | Produto |
|---|---|
| ![Listagem de roupas com filtros](docs/telas/roupas.jpg) | ![Página do produto](docs/telas/produto.jpg) |

**Finalizar compra:** o pedido é registrado e o cliente vê a prévia da mensagem que vai para o WhatsApp.

![Janela de finalizar pedido com a prévia da mensagem do WhatsApp](docs/telas/finalizar-pedido.jpg)

### Painel do administrador

| Dashboard | Cadastro de produto |
|---|---|
| ![Dashboard com o status dos três bancos, do pgvector e do Gemini](docs/telas/painel-dashboard.jpg) | ![Formulário de edição de produto](docs/telas/painel-cadastro.jpg) |

| Pedidos | Vitrine |
|---|---|
| ![Lista de pedidos com itens e mensagem enviada](docs/telas/painel-pedidos.jpg) | ![Gerenciamento de banners e faixa promocional](docs/telas/painel-vitrine.jpg) |

**Documento no MongoDB:** cada produto pode ser aberto do jeito que está guardado no banco.

![Janela com o documento JSON de um produto no MongoDB](docs/telas/painel-mongodb.jpg)

### Assistente com RAG

| Chat "Pergunte à NOMA" | Busca por significado |
|---|---|
| ![Chat da loja respondendo "roupa para os dias frios" com três peças, as fontes numeradas e os cartões dos produtos](docs/telas/loja-chat.jpg) | ![Busca por "roupa para os dias frios": nenhuma peça tem esse texto, e a loja mostra as três que combinam com o sentido](docs/telas/loja-busca.jpg) |

**Você também pode gostar:** na página do produto, as peças cujo vetor está mais perto do vetor da peça aberta.

![Seção "Você também pode gostar" na página da Camisa Polo Masculina Clássica](docs/telas/produto-parecidos.jpg)

| Assistente IA no painel | Laboratório: busca no pgvector |
|---|---|
| ![Visão geral do assistente: vetores no pgvector, perguntas da semana, índice vetorial, serviços, uso do dia e últimas indexações](docs/telas/painel-assistente.jpg) | ![Laboratório com o SQL da busca e cada trecho com a similaridade, a distância e se vai para o prompt](docs/telas/painel-laboratorio.jpg) |

**Com RAG e sem RAG:** no laboratório, a mesma pergunta respondida das duas formas. Sem os trechos do banco, o modelo inventa frete grátis acima de R$ 250,00. Com eles, responde R$ 299 e cita a política de entregas.

![Prompt com o contexto numerado e as respostas com RAG e sem RAG lado a lado](docs/telas/painel-laboratorio-sem-rag.jpg)

| Documentos da base | Perguntas dos clientes |
|---|---|
| ![Documentos da base com os trechos de cada um e o envio de arquivos .md, .txt ou .pdf](docs/telas/painel-documentos.jpg) | ![Perguntas feitas no chat e na busca, com a melhor similaridade e se foram respondidas](docs/telas/painel-perguntas.jpg) |

## O que a loja faz

### Para o cliente (loja pública)

- Página inicial com carrossel de banners, faixa promocional com contagem regressiva, "Ofertas da Black", acessórios, "Os queridinhos" e "Vistos recentemente".
- Listagens de Roupas, Acessórios, Novidades e Ofertas com filtros (gênero, tamanho, cor, preço e material), ordenação e "Ver mais", tudo sem recarregar a página.
- Busca ao vivo (atalho `/`).
- **Pergunte à NOMA:** chat que responde dúvidas sobre peças, tamanhos, cuidados, trocas e frete a partir do catálogo, das avaliações e das políticas da loja. Cada resposta mostra as fontes numeradas e os cartões das peças citadas, com o preço atual. Perguntas de continuação ("e em azul?") seguem a peça de que a conversa trata.
- **Busca por significado:** a página de busca mostra primeiro as peças que têm o termo escrito e depois as que combinam com o sentido do que foi buscado ("roupa para os dias frios").
- Página do produto com galeria, cores, tamanhos, guia de medidas, estoque, características, avaliações de clientes e "Você também pode gostar" (as peças de vetor mais parecido).
- Carrinho em gaveta lateral: adicionar, alterar quantidade, remover (com "Desfazer") e total animado.
- **Finalizar compra:** o pedido é gravado e o cliente é redirecionado ao WhatsApp com a mensagem pronta, por exemplo:
  `Olá, gostaria de pedir: 2x Camisa Polo Masculina Clássica (Dust Beige, M), 1x Cinto de couro. Total: R$ 627,00`

### Para o administrador (painel restrito)

- Login seguro, com bloqueio por 15 min após 5 tentativas erradas e registro de cada tentativa.
- Dashboard com o status dos três bancos, do pgvector e do Gemini, números da loja, faturamento, produtos mais vistos, últimos pedidos e acessos.
- Produtos: busca, ativar/desativar, excluir com confirmação e "ver documento no MongoDB".
- Cadastro e edição: fotos por upload ou link, cores, tamanhos, vitrine, características livres e prévia ao vivo do card.
- Pedidos com itens, mensagem enviada e troca de status.
- **Vitrine:** banners do carrossel (até 8) com textos, botão, imagens para computador e celular, cor, posição do texto, período de exibição, ligar/desligar e ordem arrastando; tempo de cada banner; faixa promocional do topo com texto, link, cores, contagem regressiva e data de término — tudo com prévia ao vivo.
- Configurações: número do WhatsApp e nome da loja.
- **Assistente IA**, em quatro abas:
  - **Visão geral:** vetores no pgvector, perguntas da semana, respostas avaliadas pelos clientes, espaço da tabela e do índice, uso do dia, status do Gemini e do n8n, últimas indexações e o botão "Reindexar".
  - **Laboratório:** mostra cada etapa de uma pergunta (vetor, SQL no pgvector, similaridade de cada trecho, prompt e resposta com os tempos). Também responde sem RAG para comparar, compara com a busca por texto do MongoDB e mostra o plano de execução do Postgres.
  - **Documentos:** os textos da base. Dá para enviar arquivos .md, .txt ou .pdf de até 2 MB, escrever um texto, ler os trechos e tirar um documento do índice.
  - **Perguntas dos clientes:** o que foi perguntado no chat e na busca, com filtros para as perguntas sem resposta e as que não ajudaram.

### Acabamento

- Animações: revelação ao rolar, foto que "voa" até o carrinho, contador que pulsa, gaveta e modais com mola, botões com onda, tremida em erros, check animado no pedido e esqueletos de carregamento. Tudo respeita a opção do sistema de reduzir movimento.
- Formulários sem controles nativos do navegador: listas suspensas, paleta de cor, data e hora, números com − e + e controles deslizantes próprios.
- Feita para funcionar bem em celulares fracos e redes lentas (veja [Desempenho](#desempenho)).

## Os três bancos de dados

| Banco | Papel no sistema | Por que ele |
|---|---|---|
| **Supabase** (PostgreSQL + Auth + pgvector) | Login do administrador, auditoria de acessos, pedidos e itens, configurações da loja e os vetores do assistente | Autenticação pronta e dados que precisam de integridade (pedido e itens gravados juntos). Com o pgvector, os vetores ficam no mesmo Postgres, sem um serviço a mais |
| **MongoDB** | Cadastro dos produtos, banners do carrossel e fotos enviadas (GridFS) | Cada produto tem campos diferentes (uma polo tem gola; um óculos, proteção UV) e o documento aceita isso sem mudar o esquema |
| **Redis** | Produtos vistos recentemente, carrinho, cache do catálogo, ranking dos mais vistos, bloqueio de força bruta no login e, no assistente, cache dos embeddings, conversa do chat e limites de uso | Dados de acesso rápido e vida curta, que expiram sozinhos |

## Banco vetorial e RAG

Os vetores ficam na tabela `conhecimento` do PostgreSQL do Supabase: extensão pgvector 0.8.2, coluna `vector(768)` e índice HNSW por distância de cosseno. O MongoDB continua sendo a fonte da verdade, e a tabela pode ser apagada e refeita com `python scripts/indexar.py --tudo`.

### O que vira vetor

Os embeddings vêm do `gemini-embedding-001`, com 768 dimensões.

| Fonte | Um vetor para cada | Exemplo |
|---|---|---|
| `produto` | produto ativo: nome, categoria, material, cores, tamanhos, faixa de preço, descrição e características | Camisa Polo Masculina Clássica |
| `avaliacao` | produto com avaliações (todas as avaliações dele juntas) | Avaliações: Camisa Polo Masculina Clássica |
| `documento` | trecho de até 900 caracteres, que repete os 150 últimos do trecho anterior | Políticas da NOMA › Entregas e frete |

O preço exato e o estoque não entram no texto do vetor (só a faixa de preço), então uma venda não gera embedding novo. Cada trecho guarda o sha256 do texto e só ganha um embedding novo quando o texto muda.

### Caminho de uma pergunta

```
pergunta ─► Gemini: vetor da pergunta (cache de 7 dias no Redis)
         ─► pgvector: os 6 trechos mais parecidos (função buscar_conhecimento)
         ─► ficam só os que passam da similaridade 0,60
             nenhum passou? a loja diz que não encontrou e o modelo nem é chamado
         ─► MongoDB: preço e estoque atuais das peças encontradas
         ─► Gemini (gemini-3.5-flash-lite): resposta só com o contexto numerado, citando [1], [2]
         ─► loja: texto, fontes e cartões das peças
```

A busca no Postgres, do jeito que o laboratório do painel mostra:

```sql
select id, fonte, titulo,
       1 - (embedding <=> :vetor_da_pergunta) as similaridade
  from conhecimento
 order by embedding <=> :vetor_da_pergunta   -- distância de cosseno (índice HNSW)
 limit 6;
```

- **Conversa:** as 8 últimas mensagens ficam 2 horas no Redis. Uma pergunta curta de continuação ("e em azul?") é reescrita como pergunta completa antes da busca.
- **Limiar de 0,60:** nas perguntas da avaliação, o acerto das perguntas sobre a loja ficou entre 0,650 e 0,827, e a melhor similaridade das perguntas fora do assunto ficou entre 0,490 e 0,559. O limiar fica no meio desse intervalo.
- **Proteções:** até 15 perguntas por visitante a cada 10 minutos e teto de 400 respostas do chat e 400 buscas por significado por dia, contados no Redis. O prompt manda tratar o contexto como informação, e não como ordens, para que uma avaliação com instruções escritas não mude o comportamento da assistente. A tabela `interacoes_ia` guarda o hash do visitante, nunca o IP.

### Avaliação

`python scripts/avaliar_rag.py --salvar` roda as 39 perguntas de `testes/perguntas.json` (33 sobre a loja e 6 fora do assunto) e grava o resultado em [docs/avaliacao-rag.md](docs/avaliacao-rag.md).

| Medida | Resultado |
|---|---|
| A fonte certa veio em 1º lugar | 31 de 33 |
| A fonte certa veio entre as 5 primeiras | 33 de 33 |
| MRR (média de 1/posição do acerto) | 0,97 |
| Perguntas fora do assunto barradas pelo limiar | 6 de 6 |

Nas 18 perguntas sobre produtos, contando acerto quando a peça esperada aparece entre as 5 primeiras:

| Busca | Acertos |
|---|---|
| Regex no MongoDB (a busca antiga da loja) | 0 de 18 |
| Índice de texto do MongoDB (`$text`) | 17 de 18 |
| Vetorial (pgvector + Gemini) | 18 de 18 |

### n8n (bônus)

Dois workflows no n8n, que roda localmente no Docker, mantêm o pgvector em dia:

- **NOMA · Indexar produto:** o painel chama um webhook quando um produto é salvo, excluído, ativado ou desativado. O workflow compara o hash de cada trecho com o que está no banco e só pede embedding do que mudou.
- **NOMA · Reindexação noturna:** todo dia às 3h confere o catálogo inteiro.

Se o n8n estiver desligado, o próprio Python indexa (`ia/indexador.py`). É o que acontece na versão online, que não tem n8n. Detalhes em [n8n/README.md](n8n/README.md).

---

## Parte técnica

### Como rodar

#### 1. Requisitos
Python 3.10+ (testado no 3.12) e contas gratuitas no [Supabase](https://supabase.com) e no [MongoDB Atlas](https://www.mongodb.com/atlas). Para o Redis, use Docker (`docker compose up -d`) ou um Redis gratuito na nuvem ([Upstash](https://upstash.com) ou [Redis Cloud](https://redis.io/cloud/)).

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt
copy .env.example .env          # Linux/Mac: cp .env.example .env
```

#### 2. MongoDB Atlas
1. Crie um cluster gratuito (M0).
2. Em *Database Access*, crie um usuário. Em *Network Access*, libere o seu IP.
3. Em *Connect > Drivers > Python*, copie a URI para `MONGO_URI` no `.env`.

#### 3. Supabase
1. Crie um projeto em supabase.com.
2. Em *Project Settings > API*, copie a **Project URL** para `SUPABASE_URL`, a chave **anon public** para `SUPABASE_ANON_KEY` e a **service_role** para `SUPABASE_SERVICE_ROLE_KEY`.
3. Em *Project Settings > Database > Connection string*, copie a URI do **Session pooler** para `DATABASE_URL` (troque `[YOUR-PASSWORD]` pela senha do banco).
4. Crie as tabelas e o administrador. O script pede a senha no terminal:

   ```bash
   python scripts/setup_supabase.py --email seu-email@exemplo.com --nome "Seu Nome"
   ```

   O script executa [`database/supabase.sql`](database/supabase.sql) e cria o usuário no Supabase Auth. Se preferir, cole o SQL no *SQL Editor* do Supabase e crie o usuário em *Authentication > Users > Add user*.

#### 4. Redis
Use `REDIS_URL=redis://127.0.0.1:6379/0` com `docker compose up -d`, ou a URL `rediss://...` do Upstash/Redis Cloud.

#### 5. Produtos de exemplo e servidor

```bash
python scripts/seed.py      # 18 produtos com fotos no MongoDB
python app.py               # http://127.0.0.1:5000
```

O painel fica em **http://127.0.0.1:5000/admin** (ou no ícone de pessoa no topo da loja).

> **Sem o Supabase Auth configurado** (sem `SUPABASE_URL`/`SUPABASE_ANON_KEY`), o login usa um modo local de desenvolvimento: a senha é conferida no próprio PostgreSQL com `pgcrypto`. O dashboard avisa quando isso acontece.

#### 6. Assistente (banco vetorial + RAG)
1. Crie uma chave gratuita no [Google AI Studio](https://aistudio.google.com/apikey) e coloque em `GEMINI_API_KEY` no `.env`. Os outros valores do bloco "IA: banco vetorial + RAG" do `.env.example` já vêm preenchidos.
2. Crie o banco vetorial e indexe o catálogo, as avaliações e os documentos de `conhecimento/`:

   ```bash
   python scripts/setup_rag.py         # pgvector, tabelas, índice HNSW e funções (database/rag.sql)
   python scripts/indexar.py --tudo    # gera os embeddings e grava no pgvector
   ```

3. Para conferir a recuperação: `python scripts/avaliar_rag.py`. Testes: `python -m pytest testes`.

#### 7. n8n (opcional, bônus)
Com o Docker Desktop aberto, `python scripts/configurar_n8n.py` completa o `.env`, sobe o contêiner do n8n (http://localhost:5678), importa a credencial e os dois workflows e os publica. Depois, reinicie o `python app.py`. Sem o n8n, o Python indexa sozinho. Detalhes em [n8n/README.md](n8n/README.md).

### Publicação na Vercel

Versão online: **https://noma-demo-six.vercel.app** (painel em `/admin`, acessado só pelo link).

O `vercel.json` publica o Flask como função Python (`@vercel/python`) e o `.vercelignore` deixa de fora `.env`, `.venv`, `docs/` e `scripts/`.
As variáveis do `.env` (menos `ADMIN_*`) ficam em *Project Settings → Environment Variables* na Vercel, com `SESSION_COOKIE_SECURE=1`.

```bash
npx vercel deploy --prod
```

Observações: use a `DATABASE_URL` do pooler do Supabase (porta 6543, sem `?pgbouncer=true`) e libere `0.0.0.0/0` no
*Network Access* do MongoDB Atlas. A Vercel aceita envios de até 4,5 MB por requisição, então fotos maiores devem ser reduzidas antes do upload.

O `vercel.json` também agenda um cron que chama `/api/saude` todo dia às 12h (UTC). A rota faz uma consulta simples ao Postgres, porque o Supabase gratuito pausa o projeto depois de uma semana sem uso.

### Arquitetura

```
Navegador ──► Flask (Python)
               ├─ MongoDB ─── produtos, avaliações e fotos (GridFS)
               ├─ Supabase ── Auth (login) + PostgreSQL (pedidos, configurações e auditoria)
               │                └─ pgvector ── vetores do catálogo, das avaliações e dos documentos
               ├─ Redis ───── vistos, carrinho, cache, ranking, limite de login e cache dos embeddings
               └─ Gemini ──── embeddings e respostas do assistente

n8n (Docker, opcional) ──► Flask (texto do produto) ──► Gemini (embedding) ──► pgvector
```

| Arquivo | O que faz |
|---|---|
| `app.py` | Cria a aplicação, conecta os bancos, filtros de template e páginas de erro |
| `loja.py` | Rotas públicas e API JSON do carrinho, do pedido, da busca e das avaliações |
| `admin.py` | Login, dashboard, CRUD de produtos, pedidos e configurações |
| `assistente.py` | API do chat "Pergunte à NOMA" (pergunta, histórico, avaliação da resposta) e as rotas internas que o n8n usa |
| `admin_ia.py` | Tela Assistente IA do painel: visão geral, laboratório, documentos e perguntas dos clientes |
| `bancos/mongo.py` | Consultas, filtros, `aggregate`, GridFS e validação de escrita |
| `bancos/supabase.py` | Supabase Auth (GoTrue), pool de conexões e chamadas SQL |
| `bancos/vetorial.py` | Consultas ao pgvector: trechos, documentos, perguntas e indexações |
| `bancos/redis_store.py` | Listas, hashes, sorted sets, cache-aside com versão e contadores com TTL |
| `ia/` | `gemini.py` (embeddings e respostas), `textos.py` (texto de cada produto e divisão dos documentos em trechos), `indexador.py`, `busca.py` (busca vetorial, filtros e peças parecidas) e `rag.py` (da pergunta à resposta) |
| `database/supabase.sql` | Tabelas, função `registrar_pedido`, view `vw_resumo_vendas` e RLS |
| `database/rag.sql` | Extensão pgvector, tabelas do assistente, índice HNSW e as funções `buscar_conhecimento` e `produtos_parecidos` |
| `conhecimento/` | Documentos da base: políticas, guia de tamanhos, cuidados com as peças e sobre a NOMA |
| `n8n/` | Os dois workflows e a credencial do Postgres sem senha |
| `scripts/` | `setup_supabase.py` (tabelas + admin), `seed.py` (catálogo), `otimizar_imagens.py` (WebP), `setup_rag.py`, `indexar.py`, `avaliar_rag.py` e `configurar_n8n.py` |
| `testes/` | Perguntas da avaliação (`perguntas.json`) e testes dos filtros, das citações e da divisão em trechos |
| `templates/`, `static/` | Telas (Jinja2), CSS e JavaScript puro (`static/js/ui.js` e `static/css/ui.css` têm os controles de formulário próprios) |

Segurança do login: Supabase Auth, proteção CSRF, sessão nova a cada login, bloqueio por 15 min após 5 tentativas erradas (contador no Redis) e registro de cada tentativa na tabela `acessos_admin`.

### Modelo de dados

#### MongoDB — documento de um produto

Cada produto pode ter campos diferentes em `atributos` (uma polo tem "Gola"; um óculos, "Proteção UV"), sem migração de esquema. As avaliações ficam embutidas no documento.

```json
{
  "slug": "camisa-polo-masculina-classica",
  "nome": "Camisa Polo Masculina Clássica",
  "categoria": "Roupas", "genero": "Masculino",
  "preco": 299.0, "preco_promocional": 239.0, "preco_final": 239.0,
  "estoque": 18, "vendidos": 672,
  "cores": [{"nome": "Dust Beige", "hex": "#b8a7a2"}],
  "tamanhos": ["P", "M", "G", "GG", "XGG"],
  "imagens": ["/static/img/produtos/polo-1.webp", "/imagem/6730f…"],
  "atributos": {"Gola": "Polo com 3 botões", "Tecnologia": "Controle térmico com grafeno"},
  "destaques": {"oferta": true, "queridinho": false, "novidade": false},
  "avaliacoes": [{"nome": "André L.", "nota": 5, "titulo": "Ótimo caimento", "…": "…"}],
  "ativo": true
}
```

#### MongoDB — coleção `banners`

```json
{
  "chapeu": "Black Friday", "titulo": "Até 30% off", "subtitulo": "na coleção primavera",
  "botao_texto": "Ver ofertas", "botao_link": "/ofertas",
  "imagem": "/imagem/6731a…", "imagem_celular": "/imagem/6731b…",
  "cor_fundo": "#1d3a52", "tema": "claro", "alinhamento": "esquerda",
  "inicio": null, "fim": "ISODate", "ativo": true, "ordem": 1
}
```

#### Supabase — PostgreSQL

| Objeto | Uso |
|---|---|
| `administradores` | Perfil de quem pode entrar (ligado a `auth.users`) |
| `acessos_admin` | Auditoria de cada tentativa de login |
| `pedidos` + `itens_pedido` | Pedido enviado ao WhatsApp e seus itens (`produto_id` aponta para o `_id` do MongoDB) |
| `configuracoes` | Número do WhatsApp, nome da loja, faixa promocional (texto, link, cores, contagem e término) e tempo do carrossel |
| `registrar_pedido(cliente, obs, itens jsonb)` | Função PL/pgSQL que grava pedido e itens numa transação e gera o código `NOMA-00001` |
| `vw_resumo_vendas` | Pedidos, faturamento, ticket médio e pedidos do dia |
| `conhecimento` | Vetores do assistente: fonte (`produto`, `avaliacao` ou `documento`), referência, título, texto, hash sha256 e `embedding vector(768)` com índice HNSW |
| `documentos` | Textos da base: arquivos de `conhecimento/` e os enviados pelo painel |
| `interacoes_ia` | Cada pergunta do chat, da busca e do laboratório: trechos usados, melhor similaridade, resposta, tempos e avaliação do cliente |
| `indexacoes` | Histórico das indexações (script, painel, n8n ou automática) com os trechos novos, iguais e removidos |
| `buscar_conhecimento(vetor, qtd, fontes)` | Os trechos mais perto do vetor da pergunta, com a similaridade (1 − distância de cosseno) |
| `produtos_parecidos(referencia, qtd)` | As peças de vetor mais perto do vetor de um produto, sem chamar a API de IA |

Todas as tabelas têm **RLS ligado e nenhuma política**, então ninguém as lê pela API pública com a chave anon. O servidor acessa direto pelo Postgres.

#### Redis — chaves

| Chave | Tipo | TTL | Uso |
|---|---|---|---|
| `noma:vistos:{visitante}` | LIST | 30 dias | `LREM` + `LPUSH` + `LTRIM` mantêm os 12 últimos produtos abertos |
| `noma:carrinho:{visitante}` | HASH | 7 dias | `produto|cor|tamanho` → quantidade |
| `noma:cache:v{N}:{consulta}` | STRING | 5 min | Cache-aside das vitrines, listagens e produtos |
| `noma:cache:v{N}:banners:no-ar` | STRING (JSON) | 60 s | Banners no ar agora (cache curto para respeitar o horário agendado) |
| `noma:cache:versao` | STRING | — | `INCR` quando o admin salva: invalida todo o cache de uma vez |
| `noma:ranking:views` | ZSET | — | `ZINCRBY` a cada visita, para os mais vistos |
| `noma:login:falhas:{ip}` | STRING | 15 min | Bloqueio após 5 tentativas erradas |
| `noma:stats` | HASH | — | Consultas e faltas do cache (taxa de acerto no dashboard) |
| `noma:ia:emb:{hash da pergunta}` | STRING (JSON) | 7 dias | Vetor da pergunta: a mesma pergunta não chama o Gemini de novo |
| `noma:ia:chat:{visitante}` | LIST | 2 h | `RPUSH` + `LTRIM` guardam as 8 últimas mensagens do chat |
| `noma:ia:limite:{visitante}` | STRING | 10 min | `INCR`: até 15 perguntas por visitante |
| `noma:ia:cota:{data}` e `noma:ia:cota:busca:{data}` | STRING | 48 h | Teto do dia: 400 respostas do chat e 400 buscas por significado |

### Desempenho

Otimizações para aparelhos fracos e redes lentas:

| Medida (página inicial) | Antes | Depois |
|---|---|---|
| HTML transferido | 35 KB | 7 KB (brotli) |
| CSS + JS transferidos | 83 KB | 20 KB |
| Imagens baixadas no celular | 874 KB | 184 KB |
| Tempo de resposta do servidor | 230 ms | 55 ms |

- **Imagens em WebP** com dois tamanhos (`srcset`): cards e carrinho usam a versão de 480 px; a página do produto usa 900 px só quando a tela pede. O banner do celular é uma imagem vertical própria e o segundo banner só baixa depois que a página carregou. Fotos enviadas pelo admin também viram WebP. Script: `python scripts/otimizar_imagens.py`.
- **Compressão brotli/gzip** (Flask-Compress) e **cache no navegador**: CSS e JS por 1 ano (o endereço muda a cada versão), imagens por 30 dias.
- **Fonte sem bloquear a página** (uma única fonte variável, carregada em paralelo).
- **Menos idas ao Redis**: configurações da loja guardadas 30 s na memória do servidor, visitante novo não consulta carrinho nem vistos, e "registrar visita + listar vistos" é um único comando (pipeline).
- **Modo leve automático**: com economia de dados, rede 2G/3G ou aparelho com pouca memória/processador, o site desliga desfoques, animações contínuas, troca de foto no hover e o carrossel automático. Em telas de toque a segunda foto do card nem é baixada. Partes longe da primeira tela (rodapé, avaliações, vistos) só são desenhadas quando chegam perto.

## Documentação

- [Planejamento completo e roteiro do vídeo](docs/PLANEJAMENTO.md)
- [Planejamento do banco vetorial e do RAG](docs/PLANEJAMENTO-RAG.md)
- [Avaliação da recuperação](docs/avaliacao-rag.md)
- [Workflows do n8n](n8n/README.md)
- [Briefing de telas enviado para o design](docs/briefing/Briefing%20de%20Telas.pdf)

## Grupo

- Emanuel Cândido da Silva Lima
- João Pedro Melo Xavier
