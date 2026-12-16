# meta-ads-garimpobot

Skill (playbook operacional) de Meta Ads para SaaS de nicho, escrita a partir de um caso real: a estruturação e a subida da primeira campanha paga do **GarimpoBot**, um SaaS de automação de ofertas para grupos de achadinhos no WhatsApp.

## O que tem aqui

O arquivo [`SKILL.md`](SKILL.md) reúne o passo a passo completo:

- Regra-mãe **NUNCA CHUTE** e o protocolo de trabalho em 9 etapas (pesquisar → analisar → planejar → configurar → validar → aprovar → executar → monitorar → otimizar)
- Estrutura de conta: portfólio, conta de anúncios, Página, Instagram e domínio verificado
- Pixel e conjunto de dados: configurações que importam (Correspondência Avançada, permissões de tráfego, eventos automáticos desligados) e por quê
- Funil de eventos com os nomes oficiais da Meta (`PageView`, `CompleteRegistration`, `StartTrial`, `Subscribe`/`Purchase`) e a regra de deduplicação com a API de Conversões
- Como adicionar uma Página e uma conta do Instagram a um portfólio (caminho oficial da Meta)
- Estrutura da campanha de teste: 3 conjuntos comparáveis, objetivo de cadastros, orçamento de aprendizado
- Formatos de criativo: por que o Feed pede 4:5 além do 9:16, e como anexar por posicionamento
- Visualização **Métricas de Escala** para leitura de resultados na ordem do funil
- Regras de copy pelo método Leandro Ladeira (Light Copy + VTSD)
- Checklist completo antes de publicar

## Como usar

É uma skill no formato de agentes de IA (frontmatter `name`/`description` + instruções em Markdown): pode ser instalada na pasta de skills do seu agente ou lida como manual por qualquer pessoa que vá montar a primeira campanha de um SaaS.

## Aviso

Versão pública e educativa: IDs de conta, pixel, valores de faturamento e dados internos foram removidos. Orçamentos e prazos citados são os do caso real e servem como referência de método, não como recomendação universal.
