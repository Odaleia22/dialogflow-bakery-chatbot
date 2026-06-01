# dialogflow-bakery-chatbot

Este projeto se trata de um chatbot para uma doceria artesanal, criado com Dialogflow.
Ao final, foi gerado um widget, que foi publicado em uma landing page prototipada no Lovable e pode ser acessado pelo seguinte link: https://aime-sweet-welcome.lovable.app

Para deixar o bot funcional, foram declaradas várias intenções e definidas frases de gatilho.

## Intenções

| Intenção | Descrição |
|---|---|
| `Default Welcome Intent` | Saudação inicial da Aimê |
| `ver_cardapio` | Exibe os produtos disponíveis |
| `fazer_encomenda` | Coleta dados gerais de encomenda |
| `encomenda_casamento` | Fluxo específico para casamentos |
| `encomenda_aniversario` | Fluxo específico para aniversários |
| `encomenda_buffet` | Fluxo específico para buffets |
| `falar_atendente` | Transfere para atendimento humano |

## Widget

O widget foi gerado pelo **Dialogflow Messenger** e incorporado na landing page via HTML:

```html
<script src="https://www.gstatic.com/dialogflow-console/fast/messenger/bootstrap.js?v=1"></script>
<df-messenger
  intent="WELCOME"
  chat-title="Projeto_1"
  agent-id="30e817e3-a940-4beb-bce3-1b94954c80e9"
  language-code="pt-br">
</df-messenger>
```

## Tecnologias

- Google Dialogflow ES
- Dialogflow Messenger Widget
- Lovable.dev