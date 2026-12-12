# Entrelinhas · Atendimento ao cliente

**[Abrir o prompt final da Lia](prompt-agente.md)**

“Meu pedido aparece como entregue, mas não recebi o livro.” Nessa situação, repetir o caminho de rastreamento só faz o cliente voltar à tela que já consultou. A Lia reconhece a divergência e prepara um resumo para a equipe investigar.

Este projeto do Desafio Criativo da DIO define o atendimento de uma livraria fictícia pelo chat do site. A entrega é um prompt reutilizável. As telas e os botões fazem parte da simulação.

## Decisões de projeto

| Situação | Conduta da Lia |
| --- | --- |
| O cliente quer encontrar uma opção no site | Indicar o caminho em etapas curtas |
| A orientação depende do motivo da troca | Perguntar o motivo antes de indicar uma rota |
| A resposta exige acesso ao pedido | Explicar a limitação e indicar onde conferir |
| O cliente já tentou a orientação ou relata uma divergência | Resumir o caso e indicar como falar com a equipe |

## Como experimentar

1. Copie o [prompt completo](prompt-agente.md) para uma conversa nova com um assistente de IA.
2. Envie uma mensagem dos [casos de teste](testes.md). Para testar o uso do histórico, mantenha as mensagens do mesmo caso na mesma conversa.
3. Confira se a resposta tem até cinco linhas, respeita a privacidade e apresenta uma ação possível. A redação pode variar.

## O que mudou durante os testes

A instrução inicial “encaminhe para um atendente” deixava em aberto quem iniciaria a transferência. A versão final dá ao cliente o nome do botão e um resumo que ele pode usar. Isso evita que a pessoa espere por um atendimento que ainda não começou.
