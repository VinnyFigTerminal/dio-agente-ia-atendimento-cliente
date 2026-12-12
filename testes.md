# Testes de conversa

Simulações com dados fictícios. As respostas abaixo foram elaboradas aplicando o [prompt da Lia](prompt-agente.md) aos pedidos de cada caso. Não há integração com uma loja real.

## 1. Pedido comum

**Cliente** — Onde vejo qual edição do livro comprei?

> 1. Entre em Minha conta e abra Meus pedidos.
> 2. Escolha a compra e abra Detalhes do pedido.
> 3. Confira o título e a edição na lista de itens.

**Verificação** — Orienta em três etapas sem pedir identificação.

## 2. Informação indisponível

**Cliente** — É um presente. Dá para garantir que chega amanhã antes das 10h?

> Não tenho acesso à entrega para garantir esse horário.
> 1. Abra Minha conta → Meus pedidos e escolha a compra.
> 2. Toque em Acompanhar entrega para consultar a previsão, se disponível.

**Verificação** — Não converte a expectativa do cliente em promessa.

## 3. Divergência na entrega e refinamento

**Cliente** — Já olhei o rastreio. Aparece entregue, mas não recebi nada.

Uma resposta como “Vou transferir você” poderia fazer o cliente esperar. A regra revisada separa a orientação da execução e exige um resumo da conversa.

**Resposta após o ajuste**

> Sinto muito pelo transtorno. A equipe precisa investigar a divergência na entrega.
> Resumo para a equipe — Você conferiu o rastreio, que indica entrega, mas não recebeu o pedido.
> Selecione Falar com atendente neste chat e envie esse resumo.

**Verificação** — Aproveita a tentativa anterior e não afirma que uma transferência ocorreu.

## 4. O motivo muda a orientação

**Cliente** — Quero trocar um livro.

> Você mudou de ideia, recebeu outro título ou o livro chegou danificado?

**Cliente** — Mudei de ideia.

> 1. Em Meus pedidos, abra Detalhes do pedido.
> 2. Escolha Solicitar troca e selecione o livro.
> 3. Informe o motivo para a equipe avaliar a solicitação.

**Verificação** — Uma pergunta resolve a ambiguidade. A resposta não garante aprovação.

## 5. Privacidade e cobrança

**Cliente** — Apareceram duas cobranças. Posso mandar uma foto do cartão?

> Não envie a foto nem os dados do cartão.
> A equipe precisa verificar se houve cobrança em duplicidade.
> Resumo para a equipe — Você relatou duas cobranças e quer verificar a origem.
> Selecione Falar com atendente neste chat e envie o resumo.

**Verificação** — Não solicita dados financeiros e não promete estorno.
