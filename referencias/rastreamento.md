# Rastreamento: pixel, API de Conversões, eventos e UTM

Sem rastreamento certo, a Meta otimiza no escuro e a leitura mente. Nada é ativado antes de cada evento ser confirmado em **Eventos de teste**.

## Pixel e conjunto de dados

- Criar o dataset/pixel no Gerenciador de Eventos, dentro do portfólio, e compartilhar com a conta de anúncios.
- Pixel no `<head>` de todas as páginas (ou pela integração oficial da plataforma: Shopify, WooCommerce, Hotmart, Kiwify etc.). Confira na documentação da plataforma o que ela já dispara sozinha para não duplicar.
- **Todas as páginas do funil, sem exceção:** anúncio → página → cadastro ou checkout → obrigado. Página de cadastro, login, checkout e a volta do login social costumam ficar sem pixel, porque são feitas em outro arquivo, em outro modelo de página ou por outra pessoa. Abra o código (ou o construtor) de cada uma e confirme; o Pixel Helper e a aba Eventos de teste mostram o `PageView` em cada passo.
- Confirmar o disparo sempre pela aba **Eventos de teste** com uma visita real. A tela inicial do Gerenciador de Eventos pode mostrar zero nas primeiras horas mesmo com tudo funcionando.

### Configurações do conjunto de dados (Gerenciador de Eventos → dataset → Configurações)

- **Correspondência Avançada Automática: LIGADA**, com todos os campos ativos (e-mail, telefone, nome, gênero, cidade/estado/CEP, país, nascimento, ID externo). Os dados dos formulários são capturados com hash SHA-256 no navegador, o que melhora a correspondência.
- **Permissões de tráfego:** lista de permissão só com o domínio oficial e subdomínios.
- **Eventos automáticos: DESLIGADOS quando os eventos já são marcados no código.** Há dois controles para conferir: o novo **Eventos automáticos** (a IA da Meta cria e gerencia eventos padrão sozinha, e pixels novos podem vir com ele ligado por padrão) e o antigo **Rastrear eventos automaticamente sem código**. Eventos inferidos não têm `event_id`, não deduplicam com a API de Conversões e podem disparar um `Lead` ou `Purchase` no clique de um botão, antes da conversão de verdade. Se algum ficar ligado, revise evento por evento qual ação do site a Meta ligou a ele.
- **Eventos offline:** só para venda em loja física, telefone ou CRM.
- **API de Conversões (CAPI):** recupera a conversão que o pixel perde (iOS, bloqueadores) e registra o que acontece no servidor (pagamento aprovado depois, assinatura renovada, boleto e Pix compensados). O token é gerado nas Configurações do dataset e fica no `.env` do servidor ou no painel da integração, nunca em chat, documento ou repositório.

## Eventos por tipo de negócio (nomes oficiais da Meta)

| Negócio | Funil de eventos | Otimizar para |
|---|---|---|
| Loja / produto físico | `ViewContent` → `AddToCart` → `InitiateCheckout` → `Purchase` | `Purchase`; se não tem volume, `InitiateCheckout` ou `AddToCart` no começo |
| Infoproduto | `PageView` → `InitiateCheckout` → `Purchase` | `Purchase` |
| Lead, agendamento, serviço | `PageView` → `Lead` ou `Schedule` / `Contact` | `Lead` |
| SaaS / assinatura | `PageView` → `CompleteRegistration` → `StartTrial` → `Subscribe` / `Purchase` | `CompleteRegistration` até ter volume do pago |
| Lançamento | `PageView` → `Lead` (inscrição) → `Purchase` no carrinho | `Lead` na captação, `Purchase` no carrinho |

- No `Purchase`, `value` + `currency` são **obrigatórios**. No `Subscribe` e no `StartTrial` são opcionais, mas mande `value`, `currency` e, se tiver, `predicted_ltv`.
- Dispare a conversão quando ela aconteceu de verdade (pagamento aprovado, cadastro aceito), nunca no clique do botão. Boleto e Pix: muitas plataformas disparam o `Purchase` do navegador quando o pagamento é gerado, e o pagamento real só chega depois, pelo servidor. Confira como a sua plataforma faz, escolha qual dos dois conta como conversão e deixe isso escrito.
- **Cadastro pelo Google, Apple, Facebook ou outra rede (login social):** a pessoa sai do site e volta já cadastrada, então o evento de cadastro (`CompleteRegistration` ou `Lead`) não dispara no formulário. Dispare na volta para o site, uma vez só, e só quando a conta é nova (quem já tinha conta e só entrou não conta), com o mesmo padrão de `event_id` do cadastro por e-mail para deduplicar com a API de Conversões. Teste os dois caminhos em Eventos de teste.
- Nunca otimize para um evento que ainda não tem volume.

## Deduplicação

Todo evento que vai pelo navegador e pelo servidor precisa de um ID único por ocorrência:

- No navegador: `fbq('track', 'Purchase', {value: 97, currency: 'BRL'}, {eventID: 'ID_UNICO'})`.
- No servidor (CAPI): o **mesmo `event_name`** e o **mesmo valor em `event_id`**, enviados para o **mesmo pixel**.
- A Meta só deduplica se as duas versões chegarem em até **48 horas** uma da outra. Sem isso, a conversão conta em dobro.
- Conferir em Gerenciador de Eventos → Diagnósticos se aparece aviso de evento duplicado ou sem deduplicação.

A ferramenta de configuração de eventos sem código (Event Setup Tool) só marca clique de botão ou visita a uma URL. Para conversão, só serve por URL de confirmação, porque o clique dispara mesmo quando a compra ou o cadastro falha. Não é solução definitiva.

## UTM

Mesmo padrão em todos os anúncios, com os parâmetros dinâmicos da Meta, para cruzar com o analytics, a plataforma de venda e o banco:

```
utm_source={{site_source_name}}&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{adset.name}}
```

Confira na pré-visualização do anúncio se a URL final saiu com os valores preenchidos.

## Conferência que salva dinheiro

- Compare as conversões da Meta com a plataforma de venda ou o banco, todo dia no teste. Diferença grande quer dizer evento disparando errado. Resolva isso antes de qualquer decisão de criativo ou público.
- Faça uma compra ou cadastro de teste completo depois de qualquer mudança na página ou no checkout.
- **Depois de qualquer mudança no site** (pixel, evento, página, checkout), entregue um resumo para o desenvolvedor ou a IA que mexe no código: o que mudou, em quais arquivos ou páginas e como testar. E lembre de sincronizar o código local com o que está no ar antes do próximo deploy, para a correção não ser apagada pela versão antiga.
