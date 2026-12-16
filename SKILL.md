---
name: meta-ads-garimpobot
description: Playbook operacional de Meta Ads para SaaS de nicho (caso real: GarimpoBot) — estrutura de conta, pixel e conjunto de dados, funil de eventos, montagem de campanha de teste, copy pelo método Leandro Ladeira, formatos de criativo e métricas de escala. Versão pública, sem dados de conta.
---

# Meta Ads para SaaS de nicho — Playbook da campanha

Regra-mãe: **NUNCA CHUTE.** Antes de configurar qualquer coisa, confira na documentação oficial da Meta ou na interface real da conta. Não invente nome de opção, evento, orçamento ideal ou regra de escala.

Protocolo de trabalho: PESQUISAR → ANALISAR → PLANEJAR → CONFIGURAR → VALIDAR → APROVAR → EXECUTAR → MONITORAR → OTIMIZAR. Publicar ou alterar gasto só com aprovação explícita do dono da conta.

> Este é o playbook usado para estruturar e subir a primeira campanha paga do GarimpoBot (SaaS de automação de ofertas para grupos de WhatsApp). IDs, valores de faturamento e dados internos da conta foram removidos desta versão pública.

## Estrutura da conta

- Um portfólio de negócios (Business Manager) dono do pixel/dataset e do domínio verificado.
- Uma conta de anúncios dedicada ao produto, na moeda local.
- Identidade dos anúncios: Página do Facebook do produto + conta profissional do Instagram do produto.
- Domínio verificado na Meta (registro TXT no DNS) antes de rodar campanha de conversão.
- Landing page própria com o pixel instalado no `<head>` de todas as páginas.

## Pixel e conjunto de dados

- Criar o dataset/pixel no Gerenciador de Eventos e compartilhar com a conta de anúncios.
- Confirmar o disparo sempre pela aba **Eventos de teste** com uma visita real — a tela inicial do Gerenciador de Eventos pode mostrar zero nas primeiras horas mesmo com tudo funcionando.

### Configurações do conjunto de dados (Gerenciador de Eventos → dataset → Configurações)

- **Correspondência Avançada Automática: LIGADA**, com todos os campos ativos (e-mail, telefone, nome, gênero, cidade/estado/CEP, país, nascimento, ID externo). Os dados dos formulários são capturados com hash SHA-256 no navegador e anexados aos eventos, o que melhora a correspondência e o EMQ.
- **Permissões de tráfego:** lista de permissão só com o domínio oficial e subdomínios.
- **Eventos automáticos (inferidos sem código): DESLIGADO.** A Meta infere eventos sem `event_id`, que não deduplicam com a API de Conversões e poluem o funil.
- **Eventos offline: não se aplicam** a venda 100% online (servem para loja física, telefone e CRM).
- **API de Conversões (CAPI):** é o caminho para recuperar a conversão que o pixel perde (iOS, bloqueadores) e para registrar eventos que acontecem no servidor, como a conversão de teste para assinatura paga dias depois. O token é gerado nas Configurações do dataset e fica guardado no `.env` do servidor — nunca em chat, documento ou repositório.

### Funil de eventos (nomes oficiais da Meta)

1. `PageView` — visita à landing.
2. `CompleteRegistration` — cadastro concluído (disparar no site com `eventID` único por cadastro).
3. `StartTrial` — período de teste ativado (com `eventID`).
4. `Subscribe` e/ou `Purchase` (`value` + `currency` obrigatórios) — assinatura paga.

Eventos de navegador precisam de `eventID` único. O mesmo evento enviado pelo servidor via CAPI deve usar o **mesmo `event_name` + mesmo `event_id`** (deduplicação); sem isso, a conversão conta em dobro.

A ferramenta de configuração de eventos sem código só resolve o `CompleteRegistration` por URL de confirmação — não é solução definitiva.

## Como adicionar Página e Instagram a um portfólio (caminho oficial da Meta)

- **Página:** Meta Business Suite → confirmar o negócio selecionado → Configurações → no menu da esquerda, em **Contas → Páginas** → **Adicionar** → "Adicionar uma Página existente do Facebook" (ou "Criar uma nova Página") → digitar nome/endereço da Página → Avançar → marcar a caixinha de concordância → Adicionar Página → Concluir.
- **Instagram:** mesmo lugar — Configurações → Contas → **Contas do Instagram** → Adicionar → entrar com usuário e senha na janela da Meta (nunca por chat). A conta precisa ser profissional (comercial ou criador).
- **Cuidados:** é preciso ter **controle total** do portfólio; a Página **não pode já pertencer a outro negócio** — se pertencer, o dono remove de lá antes, ou se pede acesso compartilhado (acesso compartilhado não é propriedade).

## Campanha de teste (estrutura usada)

- **Objetivo:** Leads/Cadastros, otimizando para `CompleteRegistration`.
- **Estrutura:** 3 conjuntos de anúncios × orçamento igual, para comparar públicos sem viés de verba:
  1. **Interesses** — interesses reais do nicho conferidos na interface (ex.: marketing de afiliados, marketplaces, cupons, compras online). Confira cada interesse na interface: nem todo termo óbvio do nicho existe como interesse na Meta.
  2. **Aberto** — sem interesses, só demografia e localização.
  3. **Interesses adjacentes** — segundo bloco de interesses do nicho.
- **Segmentação base:** país inteiro, faixa etária do público comprador do produto.
- **Anúncios:** 2 vídeos por conjunto, com ganchos diferentes, mesma oferta.
- **Botão:** confira a lista real de botões do objetivo escolhido na interface — nem todo botão que existe em um objetivo existe em outro (nesta campanha, o botão disponível e usado foi "Inscrever-se agora").
- **Orçamento:** comece com o menor valor que gere leitura por conjunto e recuse a sugestão automática de aumento da Meta na montagem. Orçamento de teste é para aprender, não para escalar.

### Formatos de criativo

- Vídeo **9:16** só veicula bem em Stories/Reels. Para o **Feed**, é preciso a versão **4:5 (1080×1350)**.
- Os recortes automáticos da Meta podem falhar — produza a versão 4:5 de verdade (relayout, não corte cego) e anexe por **personalização de mídia por posicionamento**: Feed = 4:5, Stories/Reels = 9:16.
- Confira a paridade de áudio entre as versões e revise os frames finais antes de publicar.
- Único posicionamento que vídeo não cobre: a coluna da direita do Facebook no desktop, que exige imagem estática.

### Leitura e escala

- Primeiros sinais em 24–48h; leitura confiável com **3 dias** de dados; decisão de escala entre o dia 3 e o dia 7. Orçamento pequeno aprende devagar — não mate nem escale um conjunto no primeiro dia.
- Classifique cada anúncio: em teste / promissor / vencedor / otimizar / perdedor / sem dados. Recomende a escala; execute só com aprovação.

## Métricas de Escala

Salve uma visualização de colunas personalizada no Gerenciador de Anúncios, na ordem do funil, e use sempre ela para ler resultados:

Resultados · Custo por resultado · Valor gasto · Impressões · Alcance · Frequência · CTR (link) · CPC (link) · Cliques no link · Visualizações da página de destino

## Copy (método Leandro Ladeira — Light Copy + VTSD)

- Gancho = **premissa/afirmação, NUNCA pergunta**. O produto não aparece no começo. Trabalhe um inimigo concreto (no caso: o trabalho manual de copiar e colar ofertas).
- Estrutura: GANCHO + DESENVOLVIMENTO (1º parágrafo ensina, 2º conecta na dor real) + CTA da fase.
- CTA por fase: Descoberta = seguir o perfil com motivo concreto; Conversão = próximo passo grátis (período de teste); Remarketing = assinar.
- Proibido: exclamação, travessão, "Não é X. É Y.", muletas do tipo "mesmo que/sem precisar", promessa vaga, promessa de renda ou ganho, emoji no texto do anúncio.
- Números no anúncio: só os que têm fonte oficial (ex.: um número calculado na própria landing page do produto). Nenhum número inventado.

## Checklist antes de publicar

Conta certa · Página certa · Instagram certo · objetivo certo · evento certo · URL certa · UTM · pixel funcionando (confirmado em Eventos de teste) · criativos corretos (9:16 **e** 4:5) · textos sem erro de português · CTA certo · orçamento certo · público certo · política de publicidade da Meta · landing no ar.

**Erro conhecido = NÃO publica.**
