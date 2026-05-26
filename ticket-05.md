# Ticket #05 — Boleto pago via Pix QR não dá baixa no DDA do banco

---

## Entendimento do Problema

O cliente Padaria Central emitiu 5 boletos pela Woovi que podiam ser pagos tanto pelo código de barras quanto pelo QR Code Pix. Os clientes finais pagaram via QR Code Pix, e os pagamentos aparecem como concluídos no painel da Woovi. Até aqui tudo certo.

O problema é que, mesmo após o pagamento, esses boletos continuaram aparecendo como "em aberto" no aplicativo do banco dos clientes finais. Um deles, achando que não tinha pago, efetuou o pagamento novamente gerando uma cobrança duplicada que agora precisa ser devolvida.

Há dois problemas para resolver: o imediato, que é devolver o valor pago duas vezes, e o estrutural, que é entender por que o banco não está sendo avisado que o boleto já foi pago.

---

## Plano de Investigação

1. **Confirmar os comprovantes enviados pelo cliente** — verificar se os dois pagamentos realmente se referem à mesma cobrança, cruzando as informações do comprovante Pix do dia 27/04 com o boleto pago novamente no dia 30/04.
2. **Verificar se a Woovi está avisando o banco após o pagamento via Pix** — quando alguém paga um boleto pelo QR Code Pix, a Woovi precisa avisar o sistema do banco para que o boleto seja marcado como pago. Checar se esse aviso foi enviado para os 5 boletos em questão.
3. **Verificar se houve atraso nesse aviso** — se o aviso foi enviado, confirmar se demorou mais do que o normal para chegar ao banco.
4. **Verificar se outros clientes estão com o mesmo problema** — se mais pessoas estiverem passando por isso, o problema pode ser maior do que um caso isolado.
5. **Se não for possível identificar a causa** — acionar o time de engenharia com os IDs das 5 cobranças para uma análise mais aprofundada.

---

## Hipóteses

1. **(Mais provável) A Woovi não está avisando o banco que o boleto foi pago via Pix** — quando o pagamento é feito pelo QR Code, o sistema pode não estar disparando o aviso necessário para o banco atualizar o status do boleto. Confirmada se os registros não mostrarem nenhum aviso enviado após os pagamentos; descartada se os avisos estiverem sendo enviados normalmente.

2. **O aviso está sendo enviado com atraso** — a notificação pode estar sendo gerada, mas demorando muito para chegar ao banco, fazendo o boleto continuar aparecendo como em aberto por um tempo. Confirmada se os registros mostrarem avisos enviados horas depois do pagamento; descartada se o aviso foi enviado logo após o pagamento.

3. **Problema específico do banco do cliente** — o banco pode não estar processando os avisos corretamente. Confirmada se o problema for exclusivo de clientes desse mesmo banco e outros bancos estiverem atualizando o status normalmente; descartada se clientes de outros bancos também estiverem com o mesmo problema.

---

## Mensagem para o Cliente

Olá, Customer E! Tudo bem?

Obrigado pelos comprovantes, ficou bem claro o que aconteceu e entendemos que resolver uma situação dessas com o cliente final é bem chato.

Já estamos providenciando a devolução do valor pago duas vezes com prioridade, assim que for processado, te aviso aqui.

Em paralelo, estamos investigando por que o boleto continuou aparecendo como "em aberto" no banco mesmo após o pagamento. Esse ponto precisa ser corrigido para não se repetir. Retorno com mais detalhes até amanhã de manhã.

---

## Ações Internas

- **Acionar o time financeiro imediatamente** para processar a devolução do pagamento duplicado, usando os comprovantes enviados pelo cliente como referência.
- **Abrir chamado no Jira** para investigar se a Woovi está enviando o aviso de quitação ao banco após pagamentos via Pix QR Code — verificar se o problema está no envio, no atraso ou no processamento pelo banco.
- **Verificar se outros clientes estão com o mesmo problema** se sim, escalar o chamado como um problema mais amplo e acionar o time de engenharia com prioridade.
- **Após a resolução**, avaliar se vale criar um material explicando como funciona a atualização do status do boleto quando o pagamento é feito via Pix, para que clientes entendam o fluxo e saibam o que esperar.