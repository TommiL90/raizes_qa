# Pseudocodigo de Testes - Escrita Simples de QA Junior

Este arquivo nao e um teste automatizado real. Ele mostra como um QA junior poderia descrever a logica dos testes antes de transformar isso em automacao.

## CT-15 - Calculo simples do total do pedido

```text
teste: calcular total do pedido

preco_unitario = 12.00
quantidade = 2

total_esperado = 24.00
total_calculado = preco_unitario * quantidade

se total_calculado for igual a total_esperado:
    marcar teste como APROVADO
senao:
    marcar teste como REPROVADO
    escrever: "Total do pedido ficou incorreto"
```

## CT-01 - Pedido valido

```text
teste: criar pedido valido

abrir aplicativo
selecionar unidade "Recife Centro"
selecionar produto "Tapioca de queijo"
informar quantidade 2
finalizar pedido

verificar:
- apareceu numero do pedido
- status ficou "CREATED"
- total ficou "R$ 24,00"

se todos os itens aparecerem:
    teste aprovado
senao:
    teste reprovado
```

## CT-02 - Produto indisponivel

```text
teste: produto indisponivel nao pode ser comprado

abrir aplicativo
selecionar unidade "Recife Centro"
selecionar produto "Bolo de macaxeira"
marcar no roteiro que o produto esta indisponivel
tentar finalizar pedido

verificar:
- pedido nao foi criado
- mensagem apareceu: "Produto indisponivel nesta unidade"

se a mensagem apareceu:
    teste aprovado
senao:
    teste reprovado
```

## CT-08 - Pagamento com assinatura invalida

```text
teste: evento de pagamento invalido

pedido = "PED-0003"
status_evento = "APPROVED"
assinatura = "invalida"

enviar evento de pagamento simulado

verificar:
- sistema recusou o evento
- pedido nao mudou para PAID
- mensagem apareceu: "Assinatura invalida"

se os tres pontos acontecerem:
    teste aprovado
senao:
    teste reprovado
```
