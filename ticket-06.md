# Ticket #06 — Reembolso Pix aparece no extrato sem informações de identificação

---

## Entendimento do Problema

O cliente CreditFin está fazendo a conciliação do extrato de abril e encontrou um lançamento de R$24,91 descrito apenas como "Reembolso Pix", sem nome do destinatário, CPF, identificador da transação ou qualquer outra informação que permita rastrear de onde veio esse valor.

O cliente só conseguiu identificar a origem porque a cliente final ligou para ele. Se não fosse isso, seria impossível saber a qual cobrança esse reembolso se referia. Com 30 dias de extrato para conciliar e várias linhas assim, o trabalho vira um processo manual e muito suscetível a erros.

Vale destacar: esse é o **terceiro contato** sobre o mesmo problema. Isso mostra que a situação não foi resolvida nas vezes anteriores e exige mais atenção e urgência desta vez.

---

## Plano de Investigação

1. **Consultar o histórico dos contatos anteriores** — entender o que já foi investigado, o que foi prometido ao cliente e por que o problema não foi resolvido antes. Esse passo é fundamental antes de qualquer ação.
2. **Verificar se as informações existem internamente** — checar se o identificador da transação e os dados do destinatário estão salvos nos registros do reembolso do dia 20/04, mesmo que não apareçam no extrato.
3. **Investigar por que essas informações não aparecem no extrato** — verificar se é um problema no sistema que exibe o extrato ou se os dados realmente não estão sendo salvos no momento do reembolso.
4. **Verificar se isso acontece com todos os reembolsos ou só em casos específicos** — checar se outros clientes têm o mesmo problema para entender se é algo pontual ou uma limitação mais ampla do sistema.

---

## Hipóteses

1. **(Mais provável) As informações existem internamente mas não aparecem no extrato** — o sistema pode estar salvando os dados corretamente, mas a tela do extrato não foi configurada para mostrar essas informações em lançamentos de reembolso. Confirmada se os registros internos tiverem os campos preenchidos mas eles não aparecerem na visualização do extrato; descartada se os campos também estiverem vazios internamente.

2. **As informações não estão sendo salvas no momento do reembolso** — quando um reembolso é processado, o sistema pode não estar guardando os dados da transação original, perdendo o vínculo entre o reembolso e a cobrança que o originou. Confirmada se os registros internos também não tiverem o identificador nem os dados do destinatário; descartada se os dados existirem internamente.

3. **Limitação conhecida do produto ainda não corrigida** — pode ser que o time de produto já saiba dessa lacuna mas ainda não tenha priorizado a correção. Confirmada se houver um chamado aberto sobre isso nos registros internos; descartada se ninguém tiver registrado o problema antes.

---

## Mensagem para o Cliente

Olá, Customer F! Tudo bem?

Antes de tudo, pedimos desculpas, esse é o seu terceiro contato sobre o mesmo problema e ele ainda não foi resolvido. Isso não deveria acontecer e vamos tratar com a prioridade que merece desta vez.

Estamos verificando agora se as informações que faltam no extrato existem nos nossos registros internos. Se existirem, te envio os dados do lançamento do dia 20/04 para te ajudar a fechar a conciliação de abril.

Em paralelo, estamos abrindo um chamado formal para corrigir esse problema de forma definitiva, lançamentos de reembolso precisam trazer todas as informações necessárias para a conciliação, sem depender de uma ligação para identificar a origem.

Retorno com uma resposta concreta até amanhã de manhã.

---

## Ações Internas

- **Consultar o histórico dos dois contatos anteriores** — entender o que foi investigado, o que foi prometido e por que o problema não foi resolvido. Isso precisa ser feito antes de qualquer resposta ao cliente.
- **Verificar internamente se os dados do reembolso do dia 20/04 existem** — se sim, enviar as informações ao cliente para ajudar na conciliação de abril imediatamente.
- **Abrir chamado no Jira** com prioridade alta — título sugerido: *"Lançamentos de reembolso Pix no extrato sem identificador de transação, nome e CPF do destinatário"* — incluindo o histórico dos três contatos como evidência de recorrência.
- **Escalar para o time de produto** com contexto de impacto real: o cliente tem 30 dias de extrato para conciliar e várias linhas com esse problema, o que torna o processo inviável sem uma correção definitiva.
- **Registrar o cliente como prioritário no acompanhamento** — dado o histórico de três contatos sem resolução, esse cliente precisa de atenção especial até a correção ser entregue.