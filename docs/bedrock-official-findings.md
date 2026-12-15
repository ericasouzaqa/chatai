# Evidências oficiais usadas na trilha Amazon Bedrock

Consulta realizada em 15/12/2026. Os links são referências externas; a página não faz chamadas à AWS.

## Pontos confirmados

- A documentação de criação manual descreve o Agent Builder, nome/descrição, service role, foundation model, instruções, configurações opcionais, action groups, Knowledge Bases, Guardrails e o preparo do agente: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-create.html>.
- Para preparar e testar um agente, a configuração mínima documentada inclui uma função de recurso, um foundation model e instruções. Action group ou Knowledge Base é recomendado para ampliar o agente, mas não é necessário para o agente mínimo baseado apenas no modelo e nas instruções.
- O teste no Console usa a janela Test; depois de alterar o working draft, é necessário usar Prepare novamente. A janela permite selecionar draft/versão e mostrar o trace com etapas de orquestração, prompts, configurações e uso de recursos: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-test.html>.
- A página de permissões confirma que a service role precisa de confiança para o serviço Bedrock e acesso aos foundation models; permissões adicionais são condicionais para S3, Knowledge Bases, Guardrails, KMS, colaboradores e Lambda: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-permissions.html>.
- A disponibilidade de modelos depende da conta, região, provedor e pré-requisitos. Em regiões comerciais, muitos modelos são habilitados no primeiro uso; Anthropic e alguns modelos podem exigir formulário ou condições adicionais. A página de Model access deve ser interpretada conforme a região, e o usuário deve conferir o model card: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html>.
- A página de preços informa que o custo depende da modalidade, provedor e modelo. Também há preços separados para recursos como Knowledge Bases, Guardrails, tiers e throughput: <https://aws.amazon.com/bedrock/pricing/>.
- Os termos atuais do AWS Free Tier informam créditos promocionais, expiração e limites de planos. Eles não equivalem a uma promessa de uso ilimitado ou custo zero; ofertas podem ser limitadas e alguns serviços/recursos exigem Paid Plan: <https://aws.amazon.com/free/terms/>.
- AWS Budgets permite orçamento, alertas de custo real/previsão e AI cost budgets para Bedrock; alertas podem atrasar e não são garantia de bloqueio retroativo: <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html>.
- A documentação atual informa que Bedrock Agents Classic não está aberto a novos clientes desde 30/07/2026. Contas sem uso anterior podem receber AccessDeniedException em CreateAgent; a AWS recomenda AgentCore para novos agentes: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html>.
- Knowledge Bases é um fluxo RAG separado, com ingestão, indexação, armazenamento e recuperação próprios; por isso foi deixado como etapa opcional, não como requisito do primeiro exercício: <https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html>.

## Decisões de conteúdo

1. Começar pela elegibilidade do caminho Classic/AgentCore, para não orientar uma conta nova a procurar um botão que pode estar indisponível.
2. Se o caminho Classic estiver disponível, usar um agente mínimo sem Lambda, Action Group, S3, KMS ou Knowledge Base na primeira rodada.
3. Exigir conferência de preço, região, modelo, créditos e Budget antes do primeiro teste.
4. Ensinar evidência: nome da região, model ID, agente, horário, Last prepared, alias/versão, entrada, saída, trace e erro sem registrar segredos ou dados pessoais.
5. Diferenciar “resposta apareceu” de “ação real foi concluída”. O exercício mínimo não executa ações externas.
6. Encerrar com limpeza e checagem posterior de custos; nenhum conteúdo afirma que o exercício será gratuito.
