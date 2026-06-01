# Fluxo de Conversas — Aimê

Este documento descreve o fluxo completo de conversas do chatbot Aimê, detalhando as intenções, frases de gatilho, parâmetros coletados e respostas configuradas.

---

## Fluxo Geral

```
Usuário entra no chat
        │
        ▼
┌─────────────────────┐
│  Welcome Intent      │
│  Saudação da Aimê   │
└─────────────────────┘
        │
        ├──── "ver cardápio"        ──▶  ver_cardapio
        ├──── "quero encomendar"    ──▶  fazer_encomenda
        ├──── "casamento"           ──▶  encomenda_casamento
        ├──── "aniversário"         ──▶  encomenda_aniversario
        ├──── "buffet"              ──▶  encomenda_buffet
        └──── "falar com alguém"   ──▶  falar_atendente
```

---

## Intenções

### 1. Default Welcome Intent

**Descrição:** Primeira mensagem exibida ao usuário ao iniciar o chat.

**Resposta:**
> Olá! 👋 Bem-vindo à Doce Encanto! Sou a Aimê, e estou aqui para te ajudar. Como posso te ajudar hoje? Digite 1 para ver o cardápio, 2 para fazer uma encomenda ou 3 para falar com atendente.
![alt text](image.png)
---

### 2. ver_cardapio

**Descrição:** Exibe os produtos disponíveis da doceria.

**Frases de gatilho:**
- quero ver o cardápio
- cardápio
- o que vocês têm
- ver produtos
- quais doces têm
- me mostra o menu

**Parâmetros:** nenhum

**Resposta:**
> Aqui estão nossos produtos mais pedidos! 🍫 Brigadeiros gourmet — R$45 (cx 20un) 🎂 Bolo naked cake — a partir de R$180 🧁 Cupcakes decorados — R$60 (cx 12un) 🍬 Bem-casados — R$90 (cx 30un) 🍮 Pudim artesanal — R$35. Quer fazer uma encomenda?
![alt text](image-1.png)

---

### 3. fazer_encomenda

**Descrição:** Coleta os dados gerais de uma encomenda.

**Frases de gatilho:**
- quero encomendar
- fazer pedido
- encomenda
- quero pedir

**Parâmetros coletados:**

| Parâmetro | Entidade | Prompt |
|---|---|---|
| nome | @sys.any | Qual o seu nome? |
| evento | @sys.any | É para qual ocasião? Casamento, aniversário ou buffet? |
| data_evento | @sys.date | Qual a data do evento? |
| quantidade | @sys.number | Quantas pessoas serão atendidas? |
| produto | @sys.any | Qual produto você deseja encomendar? |

**Output context:** `encomenda_ativa`

**Resposta:**
> Anotado! ✅ Encomenda de $produto para $evento em $data_evento para $quantidade pessoas. Em breve nossa equipe entra em contato para confirmar. Obrigada, $nome!
![alt text](image-2.png)
---

### 4. encomenda_casamento

**Descrição:** Fluxo específico para encomendas de casamento.

**Frases de gatilho:**
- casamento
- encomenda para casamento
- bem-casados
- doces para casamento

**Input context:** `encomenda_ativa`
**Output context:** `encomenda_casamento_ativa`

**Parâmetros coletados:**

| Parâmetro | Entidade | Prompt |
|---|---|---|
| nome | @sys.any | Qual o seu nome? |
| data_evento | @sys.date | Qual a data do casamento? |
| quantidade | @sys.number | Quantos convidados terão? |
| produto | @sys.any | Quais doces você tem interesse? Bem-casados, brigadeiros, cupcakes? |
| contato | @sys.phone-number | Qual o seu WhatsApp para contato? |

**Resposta:**
> Que lindo! 💍 Recebemos sua solicitação, $nome. Nossa equipe vai entrar em contato pelo $contato para fechar todos os detalhes. Mal podemos esperar para fazer parte do seu dia especial!
![alt text](image-3.png)
---

### 5. encomenda_aniversario

**Descrição:** Fluxo específico para encomendas de aniversário.

**Frases de gatilho:**
- aniversário
- festa de aniversário
- bolo de aniversário
- encomenda para festa

**Input context:** `encomenda_ativa`
**Output context:** `encomenda_aniversario_ativa`

**Parâmetros coletados:**

| Parâmetro | Entidade | Prompt |
|---|---|---|
| nome | @sys.any | Qual o seu nome? |
| data_evento | @sys.date | Qual a data da festa? |
| quantidade | @sys.number | Quantas pessoas na festa? |
| produto | @sys.any | O que você gostaria de encomendar? Bolo, cupcakes, brigadeiros? |
| contato | @sys.phone-number | Qual o seu WhatsApp? |

**Resposta:**
> Que festa vai ser incrível! 🎉 Anotamos tudo, $nome. Nossa equipe entra em contato pelo $contato em breve!
![alt text](image-4.png)
---

### 6. encomenda_buffet

**Descrição:** Fluxo específico para encomendas corporativas e buffets.

**Frases de gatilho:**
- buffet
- evento corporativo
- encomenda para buffet
- empresa

**Input context:** `encomenda_ativa`
**Output context:** `encomenda_buffet_ativa`

**Parâmetros coletados:**

| Parâmetro | Entidade | Prompt |
|---|---|---|
| nome | @sys.any | Qual o seu nome? |
| empresa | @sys.any | É para qual empresa ou evento? |
| data_evento | @sys.date | Qual a data do evento? |
| quantidade | @sys.number | Quantas pessoas serão atendidas? |
| contato | @sys.any | Qual o seu WhatsApp ou e-mail para contato? |

**Resposta:**
> Perfeito! 🍽️ Recebemos sua solicitação para $empresa em $data_evento. Entraremos em contato pelo $contato para montar a proposta ideal para vocês!
![alt text](image-5.png)
---

### 7. falar_atendente

**Descrição:** Transfere o usuário para atendimento humano.

**Frases de gatilho:**
- falar com alguém
- atendente
- humano
- pessoa real

**Parâmetros:** nenhum

**Resposta:**
> Claro! 😊 Vou te transferir para nossa equipe agora. Se preferir, também pode nos chamar diretamente pelo WhatsApp: (XX) XXXXX-XXXX.
![alt text](image-6.png)
---

## Contexts — Memória entre Intenções

Os contexts permitem que o bot lembre informações de etapas anteriores, tornando a conversa mais natural.

| Intenção | Input Context | Output Context |
|---|---|---|
| fazer_encomenda | — | encomenda_ativa |
| encomenda_casamento | encomenda_ativa | encomenda_casamento_ativa |
| encomenda_aniversario | encomenda_ativa | encomenda_aniversario_ativa |
| encomenda_buffet | encomenda_ativa | encomenda_buffet_ativa |
| falar_atendente | — | — |