# Ticket #07 — Reivindicação de chave Pix recebida, confirmar ou cancelar?

---

## Entendimento do Problema

A cliente Pizzaria do Bairro recebeu uma notificação da Woovi informando que alguém está pedindo a transferência da chave Pix dela, um e-mail cadastrado na conta para outro banco. Ela ficou assustada achando que estava sendo hackeada e não sabe o que fazer.

O que está acontecendo é um processo oficial do Banco Central chamado reivindicação de chave Pix. A cliente tem um prazo de 7 dias para contestar esse pedido, se não fizer nada, a chave é transferida automaticamente para quem solicitou. A urgência aqui é real.

O foco desse atendimento é menos técnico e mais humano: acalmar a cliente, explicar o que está acontecendo de forma simples e orientá-la sobre o que fazer agora.

---

## Plano de Investigação

1. **Verificar no sistema da Woovi se há uma reivindicação registrada para essa chave** — confirmar se o pedido é real e identificar quem o iniciou, se essa informação estiver disponível.
2. **Checar se a própria cliente pode ter iniciado o processo** — às vezes o cliente pede a portabilidade da chave e esquece, ou alguém da empresa fez isso sem avisar.
3. **Avaliar se o pedido parece suspeito** — verificar se há algum indício de fraude, como uma tentativa de reivindicação vindo de uma conta sem histórico ou com dados inconsistentes.
4. **Se parecer suspeito**, acionar o time de segurança imediatamente com os dados da reivindicação.

---

## Hipóteses

1. **(Mais provável) Alguém de má fé está tentando tomar a chave Pix da cliente** — pode ser uma tentativa de fraude onde outra pessoa tenta registrar a chave em outra conta. Confirmada se a reivindicação vier de uma conta sem vínculo com a cliente; descartada se vier de uma conta reconhecida por ela.

2. **A própria cliente ou alguém da empresa iniciou o processo sem perceber** — pode ter pedido a transferência da chave para outro banco e esquecido. Confirmada se a cliente reconhecer o banco de destino da reivindicação; descartada se ela não tiver nenhuma conta naquele banco.

3. **Erro no sistema** — em casos raros, uma reivindicação pode ser aberta de forma equivocada. Confirmada se não houver nenhuma solicitação identificável por trás do pedido; descartada se houver um solicitante claro.

---

## Mensagem para o Cliente

Bom dia, Customer G! Tudo bem?

Fique tranquila, você não foi hackeada. Vou te explicar o que está acontecendo de forma simples.

Quando alguém tenta transferir uma chave Pix que já está cadastrada em outro banco, o sistema do Banco Central envia uma notificação para o dono atual da chave avisando sobre esse pedido. É exatamente isso que você recebeu.

O mais importante agora é: não ignore essa mensagem. Você tem 7 dias para contestar esse pedido — se não fizer nada dentro desse prazo, a chave pode ser transferida automaticamente.

Para garantir que sua chave fique com você, siga esses passos no app do banco onde ela está cadastrada atualmente:

1. Vá até a área do Pix
2. Procure por "Minhas Chaves" ou "Reivindicação de Chave"
3. Clique em "Contestar" ou "Recusar"

Feito isso, a chave continua com você e o pedido é cancelado.

Me confirma quando fizer isso, e qualquer dúvida no caminho é só chamar aqui que te ajudo no passo a passo. 😊

---

## Ações Internas

- **Verificar no sistema se a reivindicação está registrada** e identificar de qual instituição o pedido partiu, isso ajuda a confirmar se é fraude ou um pedido legítimo da própria cliente.
- **Se parecer suspeito**, acionar o time de segurança imediatamente com os dados da reivindicação e os prints enviados pela cliente.
- **Acompanhar o caso até a conclusão** — confirmar com a cliente se ela conseguiu contestar e se a chave foi mantida.
- **Avaliar a mensagem automática enviada pela Woovi** — a notificação assustou a cliente a ponto de ela achar que estava sendo hackeada. Vale revisar o texto para deixá-lo mais claro e menos alarmante para clientes com perfil menos técnico.
- **Se confirmada tentativa de fraude**, registrar o caso no time de segurança para monitoramento e verificar se outros clientes receberam tentativas parecidas.