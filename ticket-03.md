# Ticket #03 — Pay-out FAILED sem motivo informado

---

## Entendimento do Problema

O cliente PayoutFlow realizou 6 envios de dinheiro via Pix. Todos foram aprovados normalmente na primeira etapa, mas alguns minutos depois chegou uma notificação dizendo que todos os 6 falharam.

O problema tem duas camadas distintas:

1. **Os envios falharam** — e o motivo ainda é desconhecido. Pode ter sido chave Pix inválida, limite atingido, banco destinatário fora do ar — mas não dá pra saber.
2. **Os campos que deveriam explicar o erro vieram vazios** — sem código de erro, sem descrição, sem nada. Isso impede o cliente de entender o que aconteceu e de dar uma resposta ao usuário final dele.

---

## Plano de Investigação

1. **Buscar o histórico de cada envio pelos IDs informados** — verificar o que aconteceu com cada transação nos registros internos e identificar se há algum motivo de rejeição salvo lá, mesmo que não tenha chegado na notificação.
2. **Investigar por que as informações de erro vieram vazias** — entender se houve uma falha no processo que deveria preencher esses campos antes de enviar a notificação. Esse é um problema separado das falhas em si.
3. **Verificar os dados dos destinatários** — checar se as chaves Pix informadas nos envios existem e estão ativas.
4. **Checar saldo e limites da conta** — confirmar se a conta tinha saldo suficiente e se não havia algum limite de envio atingido no momento.
5. **Verificar se outros clientes tiveram o mesmo problema no mesmo período** — se sim, pode indicar uma instabilidade maior no sistema.
6. **Se não for possível encontrar a resposta internamente**, acionar o time de engenharia com os 6 IDs para buscar o motivo diretamente junto ao banco parceiro.

---

## Hipóteses

1. **(Mais provável) Chave Pix inválida ou inexistente** — uma ou mais chaves dos destinatários podem não estar mais ativas. Confirmada se a consulta às chaves retornar "não encontrada" para algum dos destinatários; descartada se todas as chaves estiverem válidas.

2. **Limite de envio atingido** — a conta pode ter atingido o limite de transferências do período. Confirmada se os registros mostrarem rejeição por limite; descartada se o saldo e os limites estavam dentro do normal.

3. **Banco destinatário fora do ar ou com instabilidade** — o banco de quem ia receber o dinheiro pode ter recusado as transferências por instabilidade temporária. Confirmada se os registros mostrarem que o banco destinatário não respondeu no horário das transações; descartada se o banco estava operando normalmente.

4. **Problema no preenchimento das informações de erro** — mesmo que as falhas tenham um motivo válido, as informações de erro não deveriam vir vazias na notificação. Pode ser um erro no sistema da Woovi que monta essa notificação. Confirmada se os registros internos tiverem o motivo salvo mas ele não tiver sido incluído na notificação; descartada se os registros também estiverem sem motivo.

---

## Mensagem para o Cliente

Olá! Tudo bem?

Entendemos a situação, vocês precisam de uma resposta para dar ao cliente final e as informações que deveriam explicar o erro vieram completamente vazias. Isso não deveria acontecer e já estamos investigando com prioridade.

Estamos analisando o histórico dos 6 envios para identificar o motivo real das falhas. Ao mesmo tempo, também estamos apurando por que as informações de erro não chegaram na notificação, esse é um problema separado que precisa ser corrigido.

Retorno com uma resposta definitiva até o final do dia. Assim que tivermos o motivo de cada falha, passo tudo detalhado para vocês poderem orientar o cliente final com precisão.

---

## Ações Internas

- **Abrir chamado para investigar as falhas** — com os 6 IDs das transações, para o time de engenharia identificar o motivo real das rejeições nos registros do banco parceiro.
- **Abrir chamado separado para o problema das informações vazias** — o fato de a notificação de falha chegar sem nenhuma descrição de erro é um problema independente e precisa ser corrigido, para que todos os clientes recebam informações úteis quando um envio falhar.
- **Verificar se outros clientes foram afetados no mesmo período** — se sim, tratar como um incidente mais amplo e comunicar proativamente.
- **Após identificar o motivo das falhas**, avaliar se vale documentar os erros mais comuns de envio Pix em uma base de conhecimento, para que clientes consigam entender e resolver casos simples por conta própria no futuro.