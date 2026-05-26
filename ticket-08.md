# Ticket #08 — Etiqueta de rastreamento ignorada nas operações de subcontas

---

## Entendimento do Problema

O cliente FreelaHub usa subcontas para organizar movimentações financeiras internas. Quando realiza uma operação, como creditar ou debitar uma subconta ele envia junto uma etiqueta de identificação chamada `correlationID`, que funciona como uma ligação entre aquela movimentação e o registro interno do sistema dele. Por exemplo: *"essa movimentação está vinculada ao registro #4521"*.

O problema é que quando ele consulta o extrato depois para fazer a auditoria, essa etiqueta não aparece em lugar nenhum. Ele já testou todos os caminhos possíveis na API e nenhum retornou o `correlationID`. O campo de descrição das transferências também vem vazio, o que agrava ainda mais a situação.

Com uma auditoria pendente, ele precisa urgentemente de uma forma de rastrear cada movimentação até o registro de origem no sistema dele SSe hoje isso não é possível.

---

## Plano de Investigação

1. **Verificar internamente se o `correlationID` está sendo salvo** quando enviado nas operações de crédito e débito em subcontas — o dado pode estar chegando ao sistema mas sendo descartado em algum momento do caminho.
2. **Verificar o campo de descrição das transferências** — checar se o mesmo problema acontece, ou seja, se o campo é ignorado da mesma forma.
3. **Consultar o time de engenharia** para confirmar se existe algum endpoint ou configuração não documentada que retorne essas informações — o cliente já testou todos os endpoints públicos disponíveis sem sucesso.
4. **Verificar se é uma limitação conhecida do produto** — pode ser que essa funcionalidade simplesmente ainda não tenha sido desenvolvida para operações de subconta.
5. **Se confirmada a limitação**, buscar uma alternativa temporária para ajudar o cliente com a auditoria enquanto uma solução definitiva não é entregue.

---

## Hipóteses

1. **(Mais provável) O sistema recebe a etiqueta mas a descarta silenciosamente** — o `correlationID` é enviado, não gera nenhum erro, mas o sistema simplesmente não o guarda. Confirmada se internamente não houver nenhum registro do campo mesmo nas operações onde ele foi enviado; descartada se o campo estiver salvo internamente mas não exposto em nenhuma consulta.

2. **Bug no meio do caminho** — o `correlationID` é recebido e salvo em algum ponto, mas se perde antes de chegar ao extrato. Confirmada se os registros internos mostrarem que o campo foi recebido mas não persistido corretamente; descartada se o campo não aparecer em nenhuma etapa do processo interno.

3. **Limitação atual do produto** — operações de subconta podem simplesmente ainda não ter sido desenvolvidas para guardar e retornar o `correlationID`. Confirmada se o time de engenharia confirmar que essa funcionalidade não existe para esse tipo de operação; descartada se existir um endpoint ou configuração que o cliente não conhecia.

---

## Mensagem para o Cliente

Olá, Customer H! Tudo bem?

Obrigado pela investigação detalhada, ficou muito claro o caminho que você percorreu e isso nos ajuda bastante a entender onde está o problema.

Você chegou num ponto legítimo: o `correlationID` enviado nas operações de subconta realmente não está aparecendo em nenhuma consulta disponível. Estamos verificando agora se esse dado está sendo salvo internamente e, se estiver, por que não está sendo retornado. Se não estiver sendo salvo, isso é um problema que precisa ser corrigido.

Vou confirmar com o time de engenharia e retorno com uma resposta concreta até amanhã. Se existir alguma alternativa para te ajudar com a auditoria enquanto isso, já te passo junto.

---

## Ações Internas

- **Verificar com o time de engenharia** se o `correlationID` está sendo salvo nas operações de crédito e débito em subcontas — e se existe algum endpoint interno ou não documentado que retorne esse dado.
- **Abrir chamado no Jira** — se for bug: *"correlationID enviado em operações de subconta não é retornado em nenhuma consulta de extrato"*; se for limitação de produto: registrar como melhoria de alta prioridade dado o impacto em auditoria.
- **Buscar uma alternativa temporária** para o cliente — por exemplo, verificar se é possível gerar um relatório pontual pelo time de engenharia com os dados da auditoria enquanto a correção não é entregue.
- **Verificar o campo `description`** nas transferências entre subcontas — ele também vem vazio e pode ser parte do mesmo problema.
- **Documentar o caso** como referência, já que outros clientes que usam subcontas para marketplaces provavelmente vão ter a mesma necessidade de rastreamento.