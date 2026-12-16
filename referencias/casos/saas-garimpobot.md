# Caso real: primeira campanha de um SaaS (GarimpoBot)

Como foi estruturada e subida a primeira campanha paga do GarimpoBot, um SaaS de automação de ofertas para grupos de WhatsApp. Serve de modelo para qualquer SaaS ou produto de assinatura com teste grátis. IDs, valores de faturamento e dados internos da conta não fazem parte desta versão pública. Orçamentos e prazos são os do caso, como referência de método.

## Funil e evento

- Funil: `PageView` → `CompleteRegistration` (cadastro aceito) → `StartTrial` → `Subscribe`/`Purchase`.
- Otimização para `CompleteRegistration`, porque é o evento com volume no começo. A conversão do teste para pago acontece dias depois e vai pela API de Conversões.
- Detalhes de pixel, CAPI e deduplicação em `../rastreamento.md`.

## Estrutura usada

- **Objetivo:** Cadastros, local de conversão no site, otimizando para `CompleteRegistration`.
- **3 conjuntos com orçamento igual**, para comparar públicos sem viés de verba:
  1. **Interesses:** interesses reais do nicho conferidos na interface (no caso: marketing de afiliados, marketplaces, cupons, compras online).
  2. **Aberto:** sem interesses, só idade e país.
  3. **Interesses adjacentes:** segundo bloco de interesses do nicho.
- **Segmentação base:** país inteiro, faixa etária do público comprador.
- **Anúncios:** 2 vídeos por conjunto, com ganchos diferentes, mesma oferta.
- **Botão:** o disponível e usado no objetivo foi "Inscrever-se agora". Confira sempre a lista real do objetivo.
- **Orçamento:** o menor que gerasse leitura por conjunto, recusando a sugestão automática de aumento da Meta.
- **Criativos:** versão 9:16 para Stories/Reels e versão 4:5 feita de verdade para o Feed, anexadas por posicionamento.

## Copy do caso

- Inimigo concreto: o trabalho manual de copiar e colar ofertas nos grupos.
- CTA de conversão: o próximo passo grátis (período de teste).
- Número no anúncio: só o calculado na própria página do produto.

## Leitura

- Primeiros sinais em 24 a 48 horas, leitura confiável com 3 dias, decisão entre o dia 3 e o dia 7.
- Cadastros da Meta comparados com o banco do SaaS antes de qualquer decisão.

## O que levar para outro SaaS

- Otimize para o cadastro até ter volume de assinatura paga, e só então teste otimizar para `StartTrial` ou `Subscribe`.
- Mande `value`, `currency` e, se tiver, `predicted_ltv` nos eventos de assinatura, para poder otimizar por valor depois.
- Para o CPA máximo, use a margem que o cliente deixa nos meses que o dono aceita esperar para recuperar o investimento.
