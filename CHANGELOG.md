# O que mudou

A versão é a data (ano.mês.dia.número).

## 2026.12.16.5
- **Pixel em todas as páginas do funil:** cadastro, login, checkout, obrigado e a volta do login social também. Página sem pixel só aparece olhando o código, então a conferência agora é página por página.
- **Cadastro pelo Google ou outra rede:** o evento de cadastro dispara na volta para o site, uma vez só por conta nova, com o mesmo padrão de `event_id` para deduplicar.
- **Campanha montada por outra pessoa ou pela IA da Meta:** primeiro conferir se já está ativa e gastando; se o evento de otimização não chega, recomendar pausar e pedir o sim do dono.
- **Colunas:** Veiculação como primeira coluna e uma predefinição só, sem duplicadas.
- **Mudança no site:** resumo para o desenvolvedor ou a IA que mexe no código, com o lembrete de sincronizar o código local antes do próximo deploy.

## 2026.12.16.4
- **Nome novo: `maquina-de-vendas`** (antes `meta-ads-garimpobot`), porque a skill virou um sistema completo de venda e escala para qualquer produto. Para quem já instalou: troque o nome da pasta da skill para `maquina-de-vendas`. O caso GarimpoBot continua como exemplo.
- **Criação e validação de produto** (Etapa 0): de onde vem a ideia, filtro com números, validação barata antes de produzir (conversa, lista de espera, pré-venda, semente, teste pequeno), preço, produto físico e categorias reguladas.
- **Fábrica de criativos:** rotina semanal com banco de ganchos, lote dividido entre iteração dos vencedores, ângulos novos e apostas, uma variação por vez, hook rate e hold rate, modelo de briefing, diário de testes e direito de uso de criador.
- **Página de venda e checkout:** primeira tela que repete o anúncio, estrutura por nível de consciência, celular primeiro e velocidade, checkout com as formas de pagamento do público, leitura do funil e obrigações legais da loja virtual.
- **Pós-venda e recompra:** order bump, upsell, downsell, página de obrigado, recuperação de carrinho só com autorização, sequência pós-compra, recompra, indicação e medição do LTV real.
- **Venda no WhatsApp:** anúncio de clique para conversa, roteiro de atendimento, retomadas limitadas, rastreamento da venda de volta para a Meta e as regras de autorização e da janela de 24 horas do WhatsApp.
- Cada guia novo tem as cadeiras do conselho que conduzem, e o checklist da Etapa 9 ganhou página, dados da loja, compra de teste e WhatsApp.

## 2026.12.16.3
- **Conselho de especialistas:** cada área com o método público de uma referência, resumido com palavras próprias e com fonte: copy, oferta e funil (Leandro Ladeira), tráfego e campanhas (Pedro Sobral), lançamentos (Érico Rocha e Jeff Walker), posicionamento e comunicação (Ícaro de Carvalho), aquisição e escala (Thiago Finch), estratégia Meta (Camila Porto). Quando as cadeiras discordam, decidem os números.
- **Economia da venda:** venda avulsa (margem, CPA, ROAS, ticket médio, LTV de recompra, MER) e recorrência só quando é assinatura (MRR, churn, CAC, LTV, LTV ÷ CAC, payback, ativação, retenção).
- **Lançamento completo:** lista como ativo, pré-pré com pesquisa, três conteúdos, carrinho aberto, pós-lançamento, gatilhos com verdade, tipos de lançamento e tráfego de cada fase com divisão de verba.
- **Calendário de otimização** no teste e escala, e revisão de posicionamento (cinco Ps) em toda copy.

## 2026.12.16.2
- **Virou sistema para qualquer produto**, no Brasil ou no exterior: físico, infoproduto, SaaS, app, serviço, lançamento ou venda perpétua. A pessoa fala o produto e a skill conduz em 9 etapas: briefing, pesquisa, conta de CPA e ROAS de equilíbrio, oferta e copy, criativos, rastreamento, estrutura do teste, leitura e escala, checklist.
- **Criativos em dois modos:** pronto (o agente gera os arquivos) ou prompt (roteiro por cena e prompts em inglês para a pessoa gerar).
- **Teste e escala:** fase de aprendizado, colunas fixas, diagnóstico pelo funil, regras de corte combinadas antes de ativar, escala vertical em degraus de cerca de 20% e horizontal com criativos novos, relatório diário.
- **Novos guias:** oferta e níveis de consciência, lançamento, vender em outro país, políticas da Meta, conta e identidade.
- **Copy no estilo Light Copy e VTSD, com crédito ao Leandro Ladeira**, e leituras recomendadas (Jeff Walker e Érico Rocha, Eugene Schwartz, Alex Hormozi), tudo resumido com palavras próprias.
- O caso GarimpoBot virou exemplo em `referencias/casos/`.
- Regras fixas: tudo criado pausado, nenhum gasto sem o sim do dono, login, termos e cartão ficam com o dono, sem promessa de resultado.

## 2026.12.16.1
- **Corrigido:** o cabeçalho do `SKILL.md` era YAML inválido (dois-pontos solto na descrição), o que podia impedir a skill de carregar. A descrição agora vai entre aspas.
- **Descrição nova:** diz quando usar a skill (pixel, CAPI, eventos, primeira campanha, criativo, copy, leitura, checklist) e que vale para qualquer SaaS.
- **Eventos automáticos:** agora são dois controles para conferir (o novo, em que a IA da Meta cria eventos sozinha e pode vir ligado em pixel novo, e o antigo "sem código").
- **Funil:** `value` + `currency` obrigatórios só no `Purchase`; no `Subscribe` e no `StartTrial` são recomendados, com `predicted_ltv`. `CompleteRegistration` dispara no cadastro aceito, nunca no clique.
- **Deduplicação:** mesmo `event_name`, mesmo `event_id`, mesmo pixel, até 48 horas; conferir Diagnósticos.
- **Novo:** padrão de UTM com parâmetros dinâmicos, conta do orçamento mínimo pela fase de aprendizado (cerca de 50 eventos em 7 dias), tudo criado pausado até a aprovação, comparar cadastros da Meta com o banco do SaaS, CPM e taxa de gancho nas métricas.
- **Formatos:** 4:5 recomendado no Feed e 1:1 aceito; trocada a afirmação sobre o único posicionamento sem vídeo por uma conferência na lista de posicionamentos.
- **Segurança:** a caixinha de concordância e o login do Instagram ficam com o dono da conta.
- Sem nome de pessoa real nas regras de copy; README com instalação; `VERSAO`, `CHANGELOG.md` e `LICENSE` adicionados.
