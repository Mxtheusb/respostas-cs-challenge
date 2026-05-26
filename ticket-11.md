# Ticket #11 - Cobrança com divisão de valores retorna diferente do esperado

---

## Entendimento do Problema

O cliente NexoPay, uma plataforma recém integrada à Woovi, está criando cobranças com divisão de valores, ou seja, quando um pagamento entra, parte vai para uma conta e parte vai para outra automaticamente. O problema é que os valores que aparecem na resposta são completamente diferentes dos que foram enviados, e apareceu uma divisão extra que o cliente não configurou.

Há três problemas distintos acontecendo ao mesmo tempo:

1. **O valor da divisão é maior que o valor da cobrança** - ele criou uma cobrança de R$500, mas pediu uma divisão de R$510. Não é possível dividir mais do que o total disponível.
2. **Apareceu uma divisão automática que ele não configurou** - um `SPLIT_PARTNER` de R$100 apareceu na resposta sem que ele tivesse pedido. Provavelmente é uma configuração já existente na conta que desconta automaticamente de toda cobrança, e como a plataforma é nova, eles ainda não sabiam disso.
3. **O identificador da cobrança tem um caractere problemático** - o campo `correlationID` foi preenchido com `text&22miSubaccount`, onde o `&` é um caractere que pode causar comportamentos inesperados nas requisições.

---

## Plano de Investigação

1. **Verificar se há uma divisão automática configurada na conta do cliente** - checar se o `SPLIT_PARTNER` de R$100 é uma configuração existente na conta da NexoPay ou se apareceu por engano.
2. **Entender como o sistema se comporta quando o valor da divisão excede o total da cobrança** - verificar se o sistema deveria retornar um erro nesse caso em vez de ajustar o valor silenciosamente.
3. **Verificar o impacto do caractere especial no `correlationID`** - checar se o `&` no identificador causou algum efeito colateral na requisição ou se é apenas uma má prática sem impacto direto aqui.
4. **Confirmar com o cliente se ele tinha conhecimento do `SPLIT_PARTNER` configurado** - se não sabia, explicar de onde veio e como funciona.

---

## Hipóteses

1. **(Mais provável) Havia uma divisão automática configurada na conta que o cliente desconhecia** - o `SPLIT_PARTNER` de R$100 provavelmente é uma comissão ou configuração feita no momento da integração da NexoPay à Woovi. Confirmada se os registros da conta mostrarem esse split configurado; descartada se não houver nenhuma configuração desse tipo associada à conta.

2. **O sistema ajustou o valor da divisão automaticamente por exceder o total** - como o valor pedido (R$510) era maior que a cobrança (R$500), e ainda havia o desconto automático de R$100, o sistema pode ter recalculado o valor disponível e aplicado o que sobrou. Confirmada se a lógica de cálculo mostrar que R$50 é o resultado após descontar o split automático e aplicar alguma regra de limite; descartada se o valor R$50 não tiver explicação matemática clara.

3. **O caractere especial no `correlationID` causou algum comportamento inesperado** - o `&` pode ter interferido na forma como a requisição foi processada. Confirmada se refazer a requisição com um `correlationID` sem caracteres especiais retornar um resultado diferente; descartada se o resultado for o mesmo.

---

## Mensagem para o Cliente

Olá, Customer K! Tudo bem?

Obrigado por mandar o payload e a resposta, ficou muito mais fácil de entender o que aconteceu. Vou te explicar ponto a ponto:

**A divisão automática que apareceu**
O `SPLIT_PARTNER` de R$100 que apareceu na resposta provavelmente é uma configuração já existente na conta da NexoPay, uma divisão que é aplicada automaticamente em toda cobrança. Estamos confirmando isso aqui, mas é bem provável que ela tenha sido configurada durante a integração de vocês com a Woovi. Assim que confirmar, te explico exatamente de onde veio e como funciona.

**O valor da divisão maior que o total**
O valor que você enviou no split (R$510) é maior do que o valor da própria cobrança (R$500). O sistema não consegue dividir mais do que o total disponível, então ele ajustou o valor automaticamente. O ideal é sempre garantir que a soma das divisões não ultrapasse o valor da cobrança.

**O identificador com caractere especial**
O `correlationID` que você usou (`text&22miSubaccount`) contém o caractere `&`, que pode causar comportamentos inesperados. Recomendo usar apenas letras, números e hífens nesse campo.

Me confirma se faz sentido e qualquer dúvida é só chamar aqui!

---

## Ações Internas

- **Verificar as configurações da conta da NexoPay** - confirmar se o `SPLIT_PARTNER` de R$100 está de fato configurado e desde quando, para explicar ao cliente de forma precisa.
- **Avaliar se o sistema deveria retornar um erro** - quando o valor da divisão excede o total da cobrança, em vez de ajustar silenciosamente, um erro claro evitaria confusões como essa, especialmente para integrações novas. Registrar como sugestão de melhoria de produto.
- **Verificar a documentação sobre o `correlationID`** - se não estiver claro que caracteres especiais devem ser evitados, adicionar essa informação para evitar o mesmo problema com outros clientes.
- **Registrar o caso como referência para onboarding de novos clientes** - a NexoPay não sabia do split automático configurado na conta. Isso sugere que o processo de integração pode precisar de uma etapa de revisão das configurações iniciais com o cliente, para que ele entre em produção ciente de tudo que está ativo na conta.