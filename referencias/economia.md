# Economia da venda: quanto dá para pagar por um cliente

Antes de qualquer anúncio, a Mesa de números do conselho ([`conselho.md`](conselho.md)) responde uma pergunta: quanto o negócio pode pagar para conseguir uma venda e ainda sobrar lucro. Escolha o modelo do produto e use só a parte que vale para ele.

Toda conta sai mostrada para o dono com os números que entraram nela. Número que não veio da pessoa ou de dado real é marcado como estimativa.

## 1. Venda avulsa (produto físico, infoproduto, serviço, venda única)

| Métrica | Conta | Para que serve |
|---|---|---|
| Margem por venda | preço − custo do produto − frete − taxas de pagamento e plataforma − impostos − comissões | o que sobra antes do anúncio |
| CPA máximo | = margem por venda | acima disso, cada venda dá prejuízo |
| CPA alvo | margem por venda − lucro que o dono quer por venda | meta do teste |
| ROAS de equilíbrio | preço ÷ margem por venda | ROAS abaixo disso dá prejuízo |
| Ticket médio | faturamento ÷ número de pedidos | kit, combo e order bump sobem o ticket |
| LTV de recompra | margem média por pedido × pedidos médios por cliente no período | só com dado real de recompra |
| MER | faturamento total ÷ gasto total com anúncios | visão do negócio inteiro, além do que o pixel atribui |

Exemplo de conta (números ilustrativos): preço R$ 197, custos e taxas R$ 67 → margem R$ 130 → CPA máximo R$ 130, ROAS de equilíbrio 1,52. Se o dono quer R$ 50 de lucro por venda, o CPA alvo é R$ 80.

Quando a margem não aguenta o CPA do mercado, o problema é oferta, preço ou ticket, não o anúncio. Saídas: kit, combo, order bump, upsell depois da compra, ticket maior, ou passar a assinatura.

## 2. Recorrência (SaaS, app, clube, mensalidade)

| Métrica | Conta | Referência de mercado |
|---|---|---|
| MRR | soma das mensalidades ativas | novo + expansão − cancelado = MRR líquido novo |
| ARPA | MRR ÷ clientes pagantes | receita média por conta |
| Churn de clientes | clientes que cancelaram no mês ÷ clientes no início do mês | acompanhe todo mês |
| Churn de receita | MRR perdido no mês ÷ MRR do início do mês | acima de 2% ao mês é alerta |
| CAC | gasto total de aquisição ÷ clientes novos | inclui anúncio, ferramentas e vendas |
| LTV | ARPA × margem bruta ÷ churn mensal | base do LTV ÷ CAC |
| LTV ÷ CAC | LTV ÷ CAC | acima de 3 é o ponto de partida saudável |
| Payback | CAC ÷ (ARPA × margem bruta), em meses | até uns 12 meses; quanto menor, melhor |
| Ativação | cadastros que chegaram ao primeiro resultado ÷ cadastros | definir o evento de ativação do produto |
| Retenção líquida | (MRR do início + expansão − cancelado − redução) ÷ MRR do início, só da base antiga | acima de 100% a base cresce sozinha |

As referências de mercado vêm de David Skok ("SaaS Metrics 2.0", forentrepreneurs.com) e são pontos de partida, não lei. Cada negócio tem os seus.

Regras da skill para recorrência:

- **CPA máximo de assinatura** = margem que o cliente deixa no prazo de payback que o dono aceita (ex.: 3 meses de ARPA × margem). Diga sempre o prazo usado.
- **Teste grátis:** otimize para o início do teste só enquanto a compra não tem volume, e acompanhe quantos testes viram pagantes. CPA bom de teste com conversão ruim em pagante é prejuízo escondido.
- **Ativação antes de escala.** Se menos da metade dos cadastros chega ao primeiro resultado, conserte o onboarding antes de aumentar a verba.
- **Churn alto mata a escala.** Mais verba só enche um balde furado. Conserte retenção primeiro.
- **Expansão:** plano por uso, por assento ou por módulo faz o cliente pagar mais com o tempo.

## 3. Lançamento

- **CPL máximo** (empata) = faturamento esperado por lead × margem da venda (em fração). O CPL alvo fica abaixo disso.
- Faturamento por lead vem de lançamentos anteriores do próprio negócio. No primeiro, use estimativa conservadora e diga que é estimativa.
- Faturamento bruto não é lucro: tire anúncio, ferramentas, impostos, comissões e reembolsos.

Detalhes em [`lancamento.md`](lancamento.md).
