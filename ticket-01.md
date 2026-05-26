# Ticket #01 — Webhook não chegou após pagamento confirmado

---

## Entendimento do Problema

O cliente Acme Gateway, parceiro de alto volume (~R$2M/mês), identificou que três cobranças aparecem como `COMPLETED` no painel da Woovi, mas o webhook `OPENPIX:TRANSACTION_RECEIVED` não foi disparado para nenhuma delas em mais de 40 minutos.

O impacto é direto no cliente final: o saldo não é creditado enquanto o webhook não chega, gerando reclamações de "paguei e não caiu". O endpoint deles está saudável, outros webhooks chegam normalmente e o reenvio manual da primeira cobrança funcionou. O problema está no disparo automático, não na recepção.

---

## Plano de Investigação

1. **Logs de webhook nos IDs informados** — verificar se houve tentativa de envio para cada uma das três cobranças, qual o status retornado (erro, timeout, sem tentativa) e o timestamp exato.
2. **Fila de eventos no horário do incidente** — checar se houve acúmulo, lentidão ou queda no processamento entre o momento do `COMPLETED` e agora.
3. **Histórico de status das cobranças** — confirmar se a transição para `COMPLETED` ocorreu normalmente ou se houve alguma inconsistência no estado que possa ter impedido o enfileiramento do evento.
4. **Se os logs não estiverem acessíveis via painel interno** — escalar para a engenharia com os três IDs, o timestamp dos pagamentos e o resultado do reenvio manual, solicitando acesso direto aos logs do serviço de webhooks.

---

## Hipóteses

1. **(Mais provável) Fila de webhooks congestionada no momento do pagamento** — as mensagens foram geradas mas ficaram presas ou descartadas sob pico de carga. Confirmada se os logs mostrarem mensagens acumuladas naquele intervalo; descartada se a fila estava vazia e os eventos simplesmente nunca foram enfileirados.

2. **Falha silenciosa no enfileiramento do evento** — a cobrança transitou para `COMPLETED` mas o evento não chegou a ser criado na fila. Confirmada se os logs não registrarem nenhuma tentativa de envio para esses IDs, mesmo sem erro explícito.

3. **Instabilidade de rede/timeout no envio** — o evento foi disparado mas não chegou ao endpoint por falha de conectividade no momento do envio. Confirmada se os logs mostrarem tentativas com erro de timeout ou connection refused; descartada se não há registro de tentativa alguma.

4. **Problema isolado por característica dessas cobranças** — algum atributo específico desses três registros (valor, chave Pix, horário) triggou um caminho de código com bug. Confirmada se as cobranças compartilharem alguma característica incomum ausente nas que funcionaram normalmente.

---

## Mensagem para o Cliente

Bom dia! Tudo bem?

Entendemos o impacto que isso causa, seu cliente pagou e o saldo não caiu, e sabemos que cada minuto conta nesse tipo de situação.

Já realizamos o reenvio forçado das notificações para as outras duas cobranças (`1f2e3d4c5b6a7980a1b2c3d4e5f60718` e `9988776655443322ffeeddccbbaa1100`). Pode confirmar se o saldo foi creditado com sucesso?

Estamos investigando o que causou o atraso no disparo automático para essas três cobranças, especificamente se houve alguma instabilidade na fila de eventos naquele horário. Retorno com mais detalhes em até 2 horas.

Qualquer novidade antes disso, já aviso aqui no grupo.

---

## Ações Internas

- **Abrir bug no Jira por exemplo** com os IDs, timestamp e resultado do reenvio manual anexados.
- **Notificar o time de engenharia** (canal de on-call ou equivalente) para investigação dos logs do serviço de webhooks naquele intervalo de tempo.
- **Verificar se outros clientes foram afetados** no mesmo período, se sim, pode ser incidente mais amplo e exige comunicação proativa.
- **Se confirmado bug recorrente:** avaliar a criação de um mecanismo de retry automático com alertas para webhooks não entregues após X minutos.