# Ticket #02 — Pix Automático trimestral some entre painel e API

---

## Entendimento do Problema

O cliente Helix SaaS está tentando configurar o Pix Automático com frequência trimestral. No painel da Woovi, a opção "Trimestral" aparece normalmente e o fluxo segue sem nenhum erro. Mas quando ele tentou fazer a mesma coisa via API, o sistema recusou — a documentação só lista quatro frequências disponíveis, e trimestral não está entre elas.

Ele quer saber, de forma simples: qual dos dois está certo, o painel ou a API? E precisa de uma resposta antes da sexta-feira, quando tem um prazo para fechar essa integração.

---

## Plano de Investigação

1. **Consultar as regras do Banco Central** — o Pix Automático é um produto regulado. Antes de qualquer coisa, precisamos verificar se o próprio Bacen permite cobranças trimestrais nessa modalidade. Se não permitir, o problema está no painel, que não deveria exibir essa opção.
2. **Checar a documentação interna da API** — verificar se existe algum valor aceito pelo sistema para frequência trimestral que simplesmente não foi incluído na documentação pública.
3. **Entender de onde vem o botão "Trimestral" no painel** — descobrir se ele está conectado a algum valor real da API ou se é uma opção que foi criada na tela mas nunca chegou a ser implementada no sistema.
4. **Se nenhum dos passos anteriores resolver** — conversar diretamente com o time de engenharia ou produto com os prints do cliente em mãos e uma pergunta objetiva: *"Trimestral funciona ou o botão está errado?"*

---

## Hipóteses

1. **(Mais provável) O painel foi atualizado antes da API** — alguém adicionou a opção "Trimestral" na tela, mas o time que cuida da API ainda não implementou essa frequência. Confirmada se o botão do painel não tiver correspondência real no sistema; descartada se a API tiver o valor implementado, mas sem documentação.

2. **O Banco Central não permite cobrança trimestral no Pix Automático** — nesse caso, o botão no painel seria um erro de produto que nunca deveria ter sido criado. Confirmada se as regras do Bacen só listarem as frequências que já constam na API; descartada se o regulador permitir trimestral e a limitação for só da Woovi.

3. **A API aceita trimestral, mas com um nome diferente** — pode ser que o sistema aceite essa frequência usando um valor diferente de `QUARTERLY`, e isso simplesmente não está na documentação. Confirmada se testarmos variações do nome e alguma funcionar; descartada se todas retornarem erro.

4. **O botão "Trimestral" é um item órfão no painel** — existe visualmente, mas nunca foi conectado a nada no sistema. Confirmada se o código do painel não tiver nenhuma ligação com um valor de API real para essa frequência.

---

## Mensagem para o Cliente

Olá, Customer B! Tudo bem?

Obrigado pelos prints, ficaram bem claros e nos ajudaram muito a entender o que está acontecendo.

Você encontrou uma inconsistência real: o painel mostra "Trimestral" como opção, mas a API não reconhece esse valor. Estamos verificando agora se essa frequência é de fato suportada e, caso seja, qual o valor correto a usar na integração.

Sabemos do seu prazo na sexta e vamos priorizar isso. Retorno com uma resposta definitiva até amanhã de manhã — assim você ainda tem tempo para ajustar a integração. Qualquer novidade antes disso, já aviso aqui.

---

## Ações Internas

- **Abrir chamado no Linear/Jira** descrevendo a inconsistência entre painel e API na frequência trimestral do Pix Automático, com os prints do cliente anexados.
- **Consultar o time de produto ou regulatório** para confirmar se o Bacen permite essa frequência no Pix Automático.
- **Se for um bug de descompasso** (painel à frente da API): acionar o time de engenharia com prioridade, dado o prazo do cliente.
- **Se o Bacen não permitir frequência trimestral**: remover a opção do painel e criar tarefa para atualizar a documentação com uma explicação clara.
- **Após resolução**: atualizar a documentação pública — seja adicionando a frequência trimestral com o valor correto, seja deixando explícito que essa opção não é suportada.