# Ticket #10 — Saldo preso nas contas internas, operação parada

---

## Entendimento do Problema

O cliente WhitePay usa a Woovi como base para oferecer serviços financeiros aos próprios clientes, ou seja, um problema na Woovi afeta diretamente a operação da WhitePay e de todos os clientes finais dela.

O problema é o seguinte: 14 contas internas estão mostrando saldo no extrato, mas esse dinheiro não pode ser sacado. Quando tentam retirar, o sistema diz que não há saldo suficiente mesmo com o valor aparecendo na tela. No total, são R$280.000 presos entre todas as contas afetadas.

O cliente perguntou se algo mudou recentemente, isso é uma pista importante. A operação está completamente parada e os clientes finais deles já estão cobrando. É o ticket de maior urgência até agora.

---

## Plano de Investigação

1. **Verificar se houve alguma mudança recente no sistema** — o cliente perguntou explicitamente se algo mudou, o que sugere que o problema pode ter começado após alguma atualização. Checar o que foi alterado nas últimas 24 a 48 horas.
2. **Entender por que o dinheiro aparece no extrato mas não pode ser sacado** — verificar se há valores sendo processados, conciliações pendentes ou algum tipo de bloqueio nessas 14 contas.
3. **Verificar se há algum bloqueio por questões regulatórias** — em alguns casos, valores podem ser bloqueados por exigências do Banco Central sem aviso prévio.
4. **Checar se outros clientes estão com o mesmo problema** — se mais pessoas estiverem afetadas, isso confirma um problema maior que precisa de resposta imediata para todos.
5. **Avaliar o pedido de transferência para a conta principal** — verificar se isso é possível e seguro antes de prometer qualquer coisa ao cliente.

---

## Hipóteses

1. **(Mais provável) Uma atualização recente causou o problema** — alguma mudança no sistema pode ter afetado a forma como o saldo disponível é calculado. Confirmada se o histórico de atualizações mostrar alguma mudança recente que coincida com o início do problema; descartada se nenhuma atualização relevante tiver sido feita no período.

2. **Dinheiro reservado por transações ainda em processamento** — parte do saldo pode estar reservada por pagamentos que ainda não foram concluídos, fazendo o valor disponível para saque ser menor que o mostrado no extrato. Confirmada se os registros mostrarem transações pendentes nessas contas; descartada se todas as movimentações estiverem concluídas.

3. **Erro no cálculo do saldo disponível** — o sistema pode estar mostrando um valor no extrato mas bloqueando o saque sem nenhum motivo real. Confirmada se os registros internos mostrarem um saldo real diferente do que está sendo apresentado; descartada se o bloqueio tiver uma causa identificável.

4. **Bloqueio por questão regulatória** — os valores podem ter sido bloqueados por alguma exigência do Banco Central. Confirmada se houver algum alerta regulatório associado às contas afetadas; descartada se não houver nenhuma restrição registrada.

---

## Mensagem para o Cliente

Bom dia, Customer J!

Recebemos e já estamos tratando com prioridade máxima, sabemos que a operação está parada e que seus clientes estão aguardando.

Estamos verificando agora o que está causando a diferença entre o que aparece no extrato e o que está disponível para saque, e também se houve alguma mudança recente no sistema que possa ter gerado isso.

Sobre o pedido de transferência para a conta principal: estamos avaliando se é possível fazer isso com segurança enquanto investigamos a causa. Te retorno sobre isso junto com a atualização da investigação.

Dou um retorno em até 2 horas com o que encontrarmos. Qualquer novidade antes disso, já aviso aqui no grupo.

---

## Ações Internas

- **Acionar o time de engenharia imediatamente** como urgência máxima — 14 contas com R$280.000 bloqueados e a operação de um cliente inteiro parada exige resposta em horas.
- **Verificar o que foi atualizado recentemente no sistema** — checar se alguma mudança nas últimas 48 horas pode ter afetado o cálculo de saldo disponível.
- **Verificar se outros clientes estão com o mesmo problema** — se sim, tratar como um incidente mais amplo e avisar todos os afetados proativamente.
- **Avaliar o pedido de transferência para a conta principal** — confirmar com o time de engenharia e o time jurídico se isso é possível e seguro antes de responder ao cliente.
- **Abrir chamado registrando como urgência máxima** — com todos os detalhes: número de contas afetadas, valor total bloqueado e histórico da conversa.
- **Manter o cliente atualizado a cada novidade** — em situações de crise, ficar em silêncio é pior do que dar uma atualização sem resposta definitiva.