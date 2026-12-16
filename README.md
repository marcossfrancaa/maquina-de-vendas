# maquina-de-vendas

Sistema de Meta Ads (Facebook e Instagram) em formato de skill para agentes de IA. Você fala o produto e um conselho de especialistas conduz do começo à escala: criação e validação do produto, pesquisa, conta de CPA, oferta, copy, criativos prontos ou prompts, fábrica semanal de criativos, página e checkout, venda no WhatsApp, pós-venda e recompra, rastreamento, estrutura do teste, leitura diária, corte, escala e lançamento. Serve para qualquer produto (físico, infoproduto, serviço, venda avulsa, assinatura, SaaS, app), no Brasil ou no exterior.

Nasceu de um caso real, a primeira campanha paga do **GarimpoBot** (SaaS de automação de ofertas para grupos de WhatsApp), e foi generalizado para qualquer produto.

## O que tem aqui

- [`SKILL.md`](SKILL.md): o fluxo em etapas, do produto ao checklist, e as regras que valem sempre (NUNCA CHUTE, tudo pausado até o sim do dono, segredo nunca em texto, verdade no anúncio).
- [`referencias/conselho.md`](referencias/conselho.md): o conselho de especialistas, com os princípios públicos de Leandro Ladeira (copy e funil), Pedro Sobral (tráfego), Érico Rocha e Jeff Walker (lançamento), Ícaro de Carvalho (posicionamento), Thiago Finch (escala) e Camila Porto (estratégia Meta), resumidos com palavras próprias e com as fontes.
- [`referencias/produto.md`](referencias/produto.md): criar e validar produto antes de anunciar (ideia, filtro, validação barata, preço, produto físico e regulado).
- [`referencias/economia.md`](referencias/economia.md): quanto dá para pagar por um cliente, em venda avulsa (margem, CPA, ROAS, ticket, LTV de recompra) e em recorrência (CAC, LTV, churn, ativação, payback).
- [`referencias/oferta-e-copy.md`](referencias/oferta-e-copy.md): oferta, níveis de consciência, ângulos e copy no estilo Light Copy e VTSD (Leandro Ladeira).
- [`referencias/criativos.md`](referencias/criativos.md): matriz de criativos, estrutura de vídeo curto, formatos 9:16 e 4:5, modo pronto e modo prompt.
- [`referencias/fabrica-de-criativos.md`](referencias/fabrica-de-criativos.md): produção semanal de criativos com banco de ganchos, iteração dos vencedores, hook rate, hold rate e diário de testes.
- [`referencias/pagina-e-checkout.md`](referencias/pagina-e-checkout.md): página de venda que continua o anúncio, checkout, leitura do funil e obrigações legais.
- [`referencias/whatsapp.md`](referencias/whatsapp.md): venda pelo WhatsApp com anúncio de conversa, roteiro, rastreamento e regras de autorização.
- [`referencias/pos-venda.md`](referencias/pos-venda.md): order bump, upsell, recuperação de carrinho, recompra e indicação.
- [`referencias/rastreamento.md`](referencias/rastreamento.md): pixel, API de Conversões, eventos por tipo de negócio, deduplicação e UTM.
- [`referencias/teste-e-escala.md`](referencias/teste-e-escala.md): estrutura do teste, fase de aprendizado, colunas, diagnóstico pelo funil, regras de corte, escala vertical e horizontal, relatório diário.
- [`referencias/lancamento.md`](referencias/lancamento.md): lista, as quatro sequências, os três conteúdos, tipos de lançamento e o tráfego de cada fase.
- [`referencias/internacional.md`](referencias/internacional.md): vender em outro país.
- [`referencias/politicas.md`](referencias/politicas.md): o que mais derruba anúncio e conta.
- [`referencias/conta.md`](referencias/conta.md): portfólio, conta de anúncios, Página, Instagram e domínio.
- [`referencias/casos/saas-garimpobot.md`](referencias/casos/saas-garimpobot.md): o caso real que deu origem à skill.

## Como instalar

- **Claude Code:** copie a pasta para `~/.claude/skills/maquina-de-vendas/` (fica `~/.claude/skills/maquina-de-vendas/SKILL.md`).
- **Claude.ai:** compacte a pasta em `.zip` e envie em Configurações → Capacidades → Skills.
- **Outros agentes:** use a pasta de skills do seu agente, ou leia os arquivos como manual.

A versão está no arquivo `VERSAO` e o que mudou em cada uma, no `CHANGELOG.md`.

## Leituras que fundamentam o método

Os princípios estão resumidos com palavras próprias, a partir de material público. Nenhum texto de livro ou curso foi copiado, e nenhuma das referências endossa esta skill. Para aprofundar, vá ao material original: *Launch* (*A Fórmula do Lançamento*), de Jeff Walker, trazido ao Brasil por Érico Rocha; Light Copy e VTSD, de Leandro Ladeira; o blog de Pedro Sobral; *Transformando Palavras em Dinheiro*, de Ícaro de Carvalho; *Facebook Marketing*, de Camila Porto; *Breakthrough Advertising*, de Eugene Schwartz; *$100M Offers*, de Alex Hormozi; "SaaS Metrics 2.0", de David Skok.

## Aviso

A skill traz método, metas e regras de decisão, não promessa de resultado. Toda campanha nasce pausada e nenhum gasto acontece sem a aprovação de quem paga a conta. A interface e as políticas da Meta mudam com frequência: confira sempre na tela e na documentação oficial antes de configurar. Versão pública: sem IDs de conta, pixel ou dados internos.
