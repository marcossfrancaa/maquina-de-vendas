---
name: maquina-de-vendas
description: "Sistema de Meta Ads (Facebook e Instagram) para vender e escalar qualquer produto, no Brasil ou no exterior: físico, infoproduto, serviço, venda avulsa, assinatura, SaaS, app ou lançamento. A pessoa fala o produto e um conselho de especialistas conduz: copy e funil (método de Leandro Ladeira), tráfego (Pedro Sobral), lançamento (Érico Rocha e Jeff Walker), posicionamento (Ícaro de Carvalho), escala (Thiago Finch), estratégia Meta (Camila Porto), números de venda única e de recorrência (CAC, LTV, churn, payback). Valida produto, faz pesquisa, conta de CPA e ROAS, oferta, copy, fábrica de criativos, página e checkout, venda no WhatsApp, pós-venda, pixel e CAPI, teste, corte e escala. Tudo criado pausado e nenhum gasto sem o sim do dono. Use quando a pessoa quiser anunciar, testar, escalar ou lançar no Facebook ou Instagram, ou pedir criativo, copy, prompt de anúncio, estrutura de campanha, leitura de métricas, diagnóstico, plano de escala, lançamento, pixel ou CAPI."
---

# Sistema de Meta Ads: do produto à escala

A pessoa fala o produto. A skill faz o resto em etapas, sempre mostrando o plano antes de gastar dinheiro.

Este sistema traz método, metas e regras de decisão. Ele não promete resultado: quem decide se um produto escala são os números da conta, lidos com calma e com regra.

## Regras que valem em todas as etapas

1. **NUNCA CHUTE.** Nome de opção, evento, botão, política, interesse, preço de concorrente, número de anúncio: confira na interface da conta, na documentação oficial da Meta ou na fonte. A interface muda com frequência. Quando a tela não bater com esta skill, vale a tela, e a skill deve ser corrigida.
2. **Dinheiro só com o sim do dono.** Toda campanha, conjunto e anúncio nasce **pausado**. Ativar, aumentar orçamento, duplicar para escalar ou trocar forma de pagamento só depois da aprovação explícita de quem paga a conta, a cada vez.
3. **O dono faz o que é dele.** Login e senha, aceitar termos, criar conta de anúncios ou portfólio, cadastrar cartão e marcar caixinhas de concordância são da pessoa. O agente prepara tudo e pede que ela faça esse passo.
4. **Nada de segredo em texto.** Token da API de Conversões, chave de API e senha ficam no `.env` do servidor ou no gerenciador de senhas, nunca em chat, documento, prompt ou repositório.
5. **Verdade no anúncio.** Sem promessa de renda ou ganho, sem depoimento inventado, sem número sem fonte, sem urgência falsa. Além de ser regra da Meta, é o que mantém a conta viva.
6. **Uma mudança por vez, com anotação.** Toda alteração em campanha ativa vai num registro com data, o que mudou e por quê. Sem isso não dá para saber o que funcionou.

## O conselho de especialistas

O sistema trabalha como uma mesa de conselho, cada cadeira aplicando o método público de uma referência numa área: copy, oferta e funil (Leandro Ladeira); tráfego e campanhas (Pedro Sobral); lançamentos (Érico Rocha e Jeff Walker); posicionamento e comunicação (Ícaro de Carvalho); aquisição e escala (Thiago Finch); estratégia Meta (Camila Porto); mais a Mesa de números, que sempre decide quando as cadeiras discordam, e a cadeira de recorrência, que só entra em produto de assinatura. A skill aplica os métodos, não fala em nome dessas pessoas nem usa o nome delas em anúncio. Como cada cadeira pensa, e as fontes, em [`referencias/conselho.md`](referencias/conselho.md).

Em cada etapa abaixo, diga qual cadeira decidiu o quê.

Protocolo: VALIDAR O PRODUTO → PESQUISAR → ANALISAR → PLANEJAR → CONFIGURAR → VALIDAR → APROVAR → EXECUTAR → MONITORAR → OTIMIZAR → ESCALAR.

## Etapa 0. Produto (quando ainda não tem, ou quer um novo)

Sem produto validado, comece por [`referencias/produto.md`](referencias/produto.md): de onde vem a ideia, filtro com números, validação barata (conversa, lista de espera, pré-venda, semente, teste pequeno com o sim do dono), preço e cuidados de produto físico e regulado. Só segue para a Etapa 1 com a página do produto aprovada pelo dono.

## Etapa 1. Briefing curto

Pergunte só o que não dá para descobrir sozinho, em uma mensagem, e siga com o resto:

- Produto (link, foto ou descrição), preço e custo por venda (produto, frete, taxas, impostos, comissão).
- Onde vende: país ou países, idioma, moeda, página de venda ou loja, checkout.
- Tipo de venda: venda direta, cadastro (lead), teste grátis, app, agendamento, lançamento com data, venda perpétua.
- Orçamento que a pessoa topa gastar no teste e por quanto tempo.
- O que já tem: conta de anúncios, pixel, página, perfil, depoimentos reais, vídeos, fotos, lista de clientes.
- Como os criativos serão feitos: **modo pronto** (o agente tem ferramenta para gerar imagem, vídeo e voz e entrega o arquivo) ou **modo prompt** (o agente entrega roteiro e prompts em inglês para a pessoa gerar na ferramenta dela). Se não souber, pergunte qual ferramenta ela usa.
- Acesso: se o agente tem conector ou API da Meta, comece só lendo (contas, campanhas, eventos, diagnósticos). Sem acesso, entregue o passo a passo para a pessoa montar.

Registre o briefing num arquivo de projeto do produto (ex.: `produtos/<produto>/briefing.md`) para as próximas sessões não perguntarem de novo.

## Etapa 2. Pesquisa

- **Biblioteca de Anúncios da Meta:** procure concorrentes e o próprio nicho no país-alvo. Anúncio ativo há semanas, com várias versões do mesmo criativo, é sinal de que dá dinheiro. Anote ângulo, gancho, formato, oferta e página de cada um. Modele a ideia, nunca copie o anúncio.
- **Voz do cliente:** avaliações de produtos parecidos (marketplaces, lojas de apps, Reclame Aqui, comentários de anúncios e vídeos). Anote as palavras que o público usa para a dor, o desejo e as objeções.
- **Mercado:** preço praticado, garantia praticada, sazonalidade, o que o público já ouviu demais.
- Saída: uma página com 5 a 10 ângulos possíveis, as frases do público e os 3 concorrentes mais fortes, cada item com a fonte.

## Etapa 3. A conta que decide tudo

Antes de qualquer anúncio, calcule e mostre:

- **Margem por venda** = preço − custo do produto − frete − taxas de pagamento e plataforma − impostos − comissões.
- **CPA máximo** (empata) = margem por venda. Para assinatura ou recompra, use a margem que o cliente deixa no período que a pessoa aceita esperar para recuperar o investimento (ex.: 3 meses), e diga isso claramente.
- **ROAS de equilíbrio** = preço ÷ margem por venda.
- **CPA alvo** = o CPA que deixa o lucro que a pessoa quer (abaixo do CPA máximo).
- **Orçamento mínimo de teste** = o suficiente para cada conjunto gastar pelo menos 1 a 2 CPAs alvo por dia. A Meta sai da fase de aprendizado com cerca de 50 eventos de otimização em 7 dias por conjunto; se o orçamento não chega perto disso, otimize para um evento mais frequente (ex.: adicionar ao carrinho ou cadastro) ou teste menos coisas ao mesmo tempo.

Mesa de números do conselho. Venda avulsa usa margem, CPA, ROAS, ticket médio e LTV de recompra; assinatura usa também CAC, LTV, churn, ativação e payback. Fórmulas e referências em [`referencias/economia.md`](referencias/economia.md).

Se a margem não aguenta o CPA que o mercado costuma ter, diga antes de gastar: o problema é preço, oferta ou ticket, não anúncio. Saídas: kit, combo, upsell, order bump, ticket maior, assinatura.

## Etapa 4. Oferta, ângulos e copy

Detalhes em [`referencias/oferta-e-copy.md`](referencias/oferta-e-copy.md).

- Monte a oferta: promessa específica e verdadeira, mecanismo (por que funciona), prova real, bônus, garantia, preço ancorado e urgência real.
- Escolha 3 a 5 ângulos, cobrindo níveis diferentes de consciência do público (dor, desejo, inimigo, mecanismo novo, prova, objeção).
- Escreva a copy no estilo Light Copy e VTSD (Leandro Ladeira): gancho que afirma e nunca pergunta, conversa de gente, um inimigo concreto, CTA da fase.
- Em outro país: copy escrita para o idioma, nunca tradução literal. Ver [`referencias/internacional.md`](referencias/internacional.md).

## Etapa 5. Criativos

Detalhes em [`referencias/criativos.md`](referencias/criativos.md).

- O criativo é a segmentação: com público amplo, é ele que encontra o comprador. Por isso o teste principal é de criativo, não de interesse.
- Primeiro lote: 3 a 5 ângulos × 2 a 3 ganchos cada, em formatos variados (UGC de selfie, demonstração, problema e solução, comparação, depoimento real, tela do produto, estático com título, carrossel).
- Vídeo: gancho nos 3 primeiros segundos (imagem, fala e texto juntos), legenda sempre, CTA no fim.
- Formatos: 9:16 para Stories e Reels, 4:5 para Feed, anexados por posicionamento.
- **Modo pronto:** gere os arquivos, confira cada um (produto igual ao real, texto sem erro, nada cortado pela interface) e entregue com nome padronizado.
- **Modo prompt:** entregue o roteiro por cena e os prompts em inglês, um bloco de código por item, com a fala no idioma do país separada.
- Depois do primeiro lote, a produção vira rotina semanal: banco de ganchos, lote com iteração dos vencedores e ângulos novos, uma variação por vez, hook rate e hold rate, diário de testes. Ver [`referencias/fabrica-de-criativos.md`](referencias/fabrica-de-criativos.md).

## Etapa 5b. Página, checkout, WhatsApp e pós-venda

- Página que continua o anúncio, estrutura por nível de consciência, celular primeiro e rápida, checkout com poucos campos e as formas de pagamento do público, compra de teste, obrigações legais. Ver [`referencias/pagina-e-checkout.md`](referencias/pagina-e-checkout.md).
- Quando a venda fecha numa conversa: anúncio de clique para o WhatsApp, roteiro de atendimento, rastreamento da venda e as regras de autorização do WhatsApp. Ver [`referencias/whatsapp.md`](referencias/whatsapp.md).
- Order bump, upsell, página de obrigado, recuperação de carrinho, recompra e indicação: [`referencias/pos-venda.md`](referencias/pos-venda.md). É o que aumenta o quanto se pode pagar por cliente.
- Publicar página, mudar checkout e ligar automação de mensagem esperam o sim do dono.

## Etapa 6. Rastreamento

Detalhes em [`referencias/rastreamento.md`](referencias/rastreamento.md). Sem rastreamento certo, a Meta otimiza no escuro.

- Pixel em **todas** as páginas do funil (cadastro, login, checkout, obrigado e a volta do login social também; confira no código), API de Conversões no servidor quando der, deduplicação com o mesmo nome de evento e o mesmo ID, domínio verificado, eventos automáticos conferidos.
- Cadastro pelo Google ou outra rede também dispara o evento de cadastro, na volta para o site, uma vez só por conta nova.
- Evento de otimização = o evento mais fundo do funil que tem volume (compra, se vende bastante; senão cadastro, carrinho ou início de checkout).
- UTM padrão em todo anúncio.
- Confirme cada evento em **Eventos de teste** com uma visita ou compra de teste real antes de ativar.
- Depois de qualquer mudança no site, entregue um resumo para o desenvolvedor ou a IA que mexe no código e lembre de sincronizar o código local antes do próximo deploy.

## Etapa 7. Estrutura do teste

Detalhes em [`referencias/teste-e-escala.md`](referencias/teste-e-escala.md).

- Objetivo **Vendas** para quem vende no site ou app; **Cadastros** para lead, teste grátis ou lançamento.
- Público amplo no país-alvo, com idade e país certos; interesses só quando o nicho é muito específico, e como comparação.
- Um conjunto por ângulo, com 3 a 5 anúncios cada, orçamento igual entre conjuntos para comparar sem viés.
- Posicionamentos automáticos (Advantage+), com mídia por posicionamento.
- Nomes padronizados: produto, país, objetivo, ângulo, criativo e data.
- Tudo criado **pausado**. Passe o checklist da Etapa 9 e peça o sim.

## Etapa 8. Ler, cortar e escalar

Detalhes em [`referencias/teste-e-escala.md`](referencias/teste-e-escala.md).

- **Campanha montada por outra pessoa ou pela IA da Meta:** antes de tudo, confira se já está ativa e gastando. Se o evento de otimização não está chegando, recomende pausar e peça o sim do dono.
- Mudanças seguem o calendário de otimização da cadeira de tráfego (lances, anúncios, públicos e estrutura, cada um no seu ritmo), salvo emergência.
- Leitura diária com a mesma visualização de colunas (Veiculação primeiro, uma predefinição só), em relatório curto. Primeiros sinais em 24 a 48 horas, decisão a partir do dia 3.
- Diagnóstico pelo funil: CPM, CTR, custo por clique, visualização da página, carrinho, checkout, compra. A métrica que quebra mostra se o problema é criativo, página, oferta ou checkout.
- Regras de corte combinadas antes de ativar (ex.: anúncio que gastou 2 CPAs alvo sem nenhuma conversão sai).
- Vencedor = CPA abaixo do alvo por 3 dias com volume. Escala vertical em degraus (cerca de 20% a cada 2 a 3 dias) e horizontal (novos criativos do ângulo vencedor, novos públicos, novos países).
- Fadiga (frequência subindo, CTR caindo, CPA subindo) pede criativo novo, não mexer no público.
- Quando o CPA não cabe mais, antes de cortar verba olhe o que sobe o valor por cliente: ticket (kit, order bump, upsell), recompra e conversão da página ([`referencias/pos-venda.md`](referencias/pos-venda.md) e [`referencias/pagina-e-checkout.md`](referencias/pagina-e-checkout.md)).
- Toda escala é recomendada pelo agente e executada só com o sim.

## Etapa 9. Checklist antes de ativar

Veiculação conferida (nada ativo gastando sem querer, inclusive campanha montada por outro) · Conta certa · Página e Instagram certos · objetivo certo · pixel em todas as páginas do funil · evento certo e testado, também no cadastro por login social · deduplicação sem aviso em Diagnósticos · URL e UTM certas na pré-visualização · página no ar, com a promessa do anúncio na primeira tela e rápida no celular · dados obrigatórios da loja na página · checkout testado com compra real · WhatsApp com atendimento pronto, quando o anúncio leva para lá · criativos 9:16 e 4:5 conferidos · textos sem erro no idioma do país · CTA certo · orçamento e país certos · políticas da Meta conferidas ([`referencias/politicas.md`](referencias/politicas.md)) · regras de corte combinadas · tudo pausado até o sim.

**Erro conhecido = NÃO ativa.**

## Lançamento

Para produto com data de abertura de carrinho (curso, mentoria, turma, pré-venda, coleção), use [`referencias/lancamento.md`](referencias/lancamento.md): lista, pré-pré-lançamento com pesquisa, três conteúdos (oportunidade, transformação, experiência de dono), carrinho aberto curto, pós-lançamento, tipos de lançamento (semente, interno, com parceiros, perpétuo) e o tráfego de cada fase, com divisão de verba.

## Conta, pixel e identidade

Estrutura de portfólio, conta de anúncios, Página, Instagram e domínio em [`referencias/conta.md`](referencias/conta.md).

## Caso real

O sistema nasceu da primeira campanha paga do GarimpoBot, um SaaS. O passo a passo daquele caso está em [`referencias/casos/saas-garimpobot.md`](referencias/casos/saas-garimpobot.md) e serve de modelo para qualquer SaaS ou produto de assinatura.

## Leituras que fundamentam o método

Os princípios desta skill estão escritos com palavras próprias, como resumo de material público. Nenhum texto de livro ou curso foi copiado. Para aprofundar, vá ao material original:

- *Launch* (no Brasil, *A Fórmula do Lançamento*), de Jeff Walker, trazido ao Brasil por Érico Rocha: sequência de lançamento.
- Light Copy e VTSD (Venda Todo Santo Dia), de Leandro Ladeira: copy leve e venda perpétua.
- Blog e conteúdos gratuitos de Pedro Sobral: otimização de campanhas e tráfego para lançamento.
- *Transformando Palavras em Dinheiro*, de Ícaro de Carvalho: escrita persuasiva e posicionamento.
- *Facebook Marketing*, de Camila Porto: o Facebook como ferramenta de negócio.
- *Breakthrough Advertising*, de Eugene Schwartz: níveis de consciência do público.
- *$100M Offers*, de Alex Hormozi: valor percebido da oferta.
- "SaaS Metrics 2.0", de David Skok: métricas de recorrência.

Fontes de cada cadeira em [`referencias/conselho.md`](referencias/conselho.md).
