# Ticket #04 — Taxa de cobrança PIX acima do contrato

---

## Entendimento do Problema

O cliente MicroPay, uma fintech pequena, identificou que as taxas cobradas no mês passado estão muito acima do que está previsto no contrato. Pelo contrato, a taxa deveria ser de R$0,80 por cobrança paga ou 0,80% do valor mas o extrato do mês passado mostra uma taxa efetiva de 1,38%, quase o dobro.

O cliente está claramente frustrado e já mencionou a possibilidade de trocar de plataforma. Além da questão financeira, há um risco real de perder esse cliente se a situação não for tratada com atenção e rapidez.

---

## Plano de Investigação

1. **Buscar o extrato detalhado de todas as transações do mês passado** — analisar transação por transação para entender como a taxa foi aplicada em cada uma e identificar onde a discrepância aparece.
2. **Consultar o contrato vigente do cliente** — confirmar exatamente quais são as condições acordadas, incluindo a taxa mínima por transação e o percentual.
3. **Verificar se há tipos de transação com tarifas diferentes** — checar se alguma movimentação do período (estorno, reembolso, cobrança expirada, etc.) foi tarifada de forma diferente da prevista no contrato.
4. **Simular o cálculo esperado** — com base no volume de R$312.000,00 e no número de cobranças do período, calcular qual deveria ser o valor total de taxas segundo o contrato e comparar com o que foi cobrado.
5. **Se não for possível identificar a causa internamente**, acionar o time financeiro com o extrato e o contrato do cliente para uma análise mais aprofundada.

---

## Hipóteses

1. **(Mais provável) Taxa mínima inflando a média** — se o cliente processou muitas cobranças de valor baixo, a taxa mínima de R$0,50 por transação pode ter sido aplicada com frequência, puxando a média para cima. Confirmada se a análise transação por transação mostrar muitas cobranças onde R$0,50 foi maior que 0,80% do valor; descartada se a maioria das cobranças tiver valor alto o suficiente para a taxa percentual ser maior que o mínimo.

2. **Tipos de transação com tarifas diferentes** — algumas movimentações do período podem ter sido tarifadas com taxas diferentes das previstas no contrato do cliente. Confirmada se o extrato mostrar categorias de transação com tarifas acima de 0,80%; descartada se todas as transações estiverem dentro da mesma categoria tarifária.

3. **Erro no faturamento** — o sistema pode ter aplicado uma tarifa errada ao cliente, diferente da que está no contrato. Confirmada se o contrato e as configurações do sistema mostrarem valores divergentes; descartada se as configurações estiverem corretas e a diferença for explicada pelas hipóteses anteriores.

4. **Plano desatualizado no sistema** — o cliente pode ter mudado de plano em algum momento e o sistema estar aplicando as taxas do plano antigo. Confirmada se o histórico de contratos mostrar alguma alteração que não foi refletida corretamente no faturamento; descartada se o plano vigente no sistema bater com o contrato atual.

---

## Mensagem para o Cliente

Olá, Customer D! Tudo bem?

Obrigado por trazer isso com os números detalhados, isso nos ajuda a investigar o problema.

Entendemos a preocupação. Essa disparidade entre o que está no contrato e o que foi cobrado é algo que levamos muito a sério, e você tem razão em querer uma explicação clara.

Já iniciamos a análise do seu extrato do mês passado transação por transação para entender exatamente onde essa diferença aparece. Uma possibilidade que já estamos verificando é se a taxa mínima por cobrança pode ter impactado o total dependendo do valor de cada transação, isso pode puxar a média para cima. Mas só vamos confirmar isso com a análise completa.

Retorno com uma resposta detalhada até amanhã. Se identificarmos qualquer cobrança incorreta, já acionamos o time financeiro para o ajuste.

---

## Ações Internas

- **Solicitar ao time financeiro o extrato detalhado** do cliente referente ao mês passado, com a tarifa aplicada em cada transação.
- **Confrontar o extrato com o contrato vigente** e simular o valor correto de taxas para o período — se houver diferença, abrir solicitação de estorno imediatamente.
- **Verificar as configurações do plano do cliente no sistema** — confirmar se as taxas configuradas batem com o contrato assinado.
- **Checar se outros clientes do mesmo plano estão com problema parecido** — se sim, pode ser um erro de configuração mais amplo que afeta mais clientes.
- **Se confirmado erro de faturamento**, abrir chamado classificado como erro financeiro com prioridade alta e acionar o time responsável pelo estorno.
- **Documentar o caso** para que a equipe de CS saiba que esse cliente está em risco de cancelamento — pode ser necessário um contato mais próximo após a resolução para reconquistar a confiança.