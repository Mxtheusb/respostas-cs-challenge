# Ticket #09 — Cliente perdeu acesso ao 2FA / autenticador

---

## Entendimento do Problema

A cliente trocou de celular sem realizar o backup do Google Authenticator e agora não consegue acessar a plataforma, pois o sistema pede o código de 6 dígitos que o app gerava. Ela tem R$47.000 em saldo na conta e precisa realizar um pagamento urgente amanhã.

O desafio aqui é duplo: resolver com rapidez por causa do prazo, mas sem abrir mão da segurança — esse tipo de situação é frequentemente usado por golpistas para tentar acessar contas de terceiros.

---

## Plano de Investigação

O foco desse atendimento não é investigar um bug, mas sim **verificar com segurança se a pessoa que está pedindo o acesso é realmente a dona da conta**. CNPJ e e-mail já foram enviados, mas essas informações sozinhas não são suficientes — qualquer pessoa poderia tê-las.

As verificações necessárias são:

1. **Confirmar os dados cadastrais da conta** — razão social, data de abertura da conta na Woovi, últimas movimentações realizadas.
2. **Solicitar foto do documento oficial com foto** (RG ou CNH) da sócia administradora.
3. **Solicitar uma selfie da cliente segurando o documento**, com as informações legíveis — isso confirma que a pessoa que está pedindo o acesso é a mesma do documento.
4. **Cruzar tudo com os dados cadastrais internos** antes de qualquer ação na conta.

> ⚠️ Nunca solicitar a senha da cliente — nenhuma empresa séria pede senha por suporte. Isso é uma má prática de segurança.

---

## Hipóteses

1. **(Mais provável) A cliente realmente perdeu o acesso ao trocar de celular** — situação comum e legítima. Confirmada se os documentos enviados baterem com os dados cadastrais da conta e a selfie confirmar a identidade; descartada se houver inconsistências nos documentos ou nos dados informados.

2. **É um golpista tentando se passar pela cliente** — esse tipo de ataque é comum e explora situações de urgência para pressionar o suporte a agir rápido sem verificar. Confirmada se os documentos não baterem com os dados cadastrais ou se houver inconsistências na identificação; descartada se todas as verificações passarem sem nenhuma suspeita.

---

## Mensagem para o Cliente

Bom dia! Tudo bem?

Entendemos a situação e sabemos que o prazo de amanhã torna isso ainda mais urgente. Vamos te ajudar a recuperar o acesso com segurança.

Para garantir que sua conta está protegida e que estamos falando com a pessoa certa, precisamos fazer uma verificação de identidade antes de qualquer alteração. Por favor, nos envie:

1. Uma foto do seu documento oficial com foto (RG ou CNH), com as informações legíveis
2. Uma selfie sua segurando esse mesmo documento

Assim que recebermos e confirmarmos os dados, seguimos imediatamente com a recuperação do acesso. Estamos priorizando seu caso pelo prazo de amanhã.

---

## Ações Internas

- **Não realizar nenhuma alteração na conta antes de concluir a verificação de identidade** — independente da urgência relatada.
- **Cruzar os documentos enviados com os dados cadastrais internos** — razão social, CNPJ, e-mail e histórico de movimentações da conta.
- **Se a identidade for confirmada**, seguir o processo interno de reset de 2FA — que deve ser autorizado por um responsável antes de ser executado.
- **Se houver qualquer suspeita**, suspender o atendimento, não realizar nenhuma alteração e acionar o time de segurança imediatamente.
- **Registrar o caso internamente** — independente do desfecho, casos de recuperação de 2FA devem ser documentados para monitoramento de tentativas de fraude.
- **Avaliar se existe um fluxo oficial de recuperação de 2FA documentado** — se não existir, registrar como necessidade de processo interno para que casos futuros sejam tratados de forma padronizada e segura.