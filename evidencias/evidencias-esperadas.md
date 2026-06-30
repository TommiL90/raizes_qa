# Evidencias Esperadas por Caso de Teste

<a id="ev-ct-01"></a>

## EV-CT-01 - Pedido valido pelo canal APP

**Caso ligado:** CT-01  
**Tipo:** Sistema positivo  
**Status esperado:** Aprovado

Entrada usada no teste:

```text
Unidade: Recife Centro
Cliente: Cliente Teste Mobile
Produto: Tapioca de queijo
Quantidade: 2
Preco unitario: R$ 12,00
Canal: APP
```

Resultado esperado:

```text
Pedido criado com sucesso.
Status do pedido: CREATED
Valor total: R$ 24,00
Itens do pedido: 2 x Tapioca de queijo
```

Evidencia que seria anexada:

- Print da tela de pedido criado.
- Numero do pedido exibido na tela.
- Valor total visivel.

<a id="ev-ct-02"></a>

## EV-CT-02 - Produto indisponivel

**Caso ligado:** CT-02  
**Tipo:** Sistema negativo  
**Status esperado:** Aprovado se o sistema bloquear o pedido.

Entrada usada no teste:

```text
Unidade: Recife Centro
Produto: Bolo de macaxeira
Situacao do produto: indisponivel
Quantidade: 1
```

Resultado esperado:

```text
Pedido nao finalizado.
Mensagem esperada: Produto indisponivel nesta unidade.
```

Evidencia que seria anexada:

- Print da mensagem de erro.
- Registro do produto indisponivel no roteiro de teste.

<a id="ev-ct-03"></a>

## EV-CT-03 - Consulta de pedido criado

**Caso ligado:** CT-03  
**Tipo:** Funcional positivo  
**Status esperado:** Aprovado

Entrada usada no teste:

```text
Numero do pedido: PED-0001
```

Resultado esperado:

```text
Sistema mostra o pedido PED-0001.
Status exibido: CREATED, PAID ou PAYMENT_FAILED, conforme etapa do teste.
Itens exibidos: mesmos itens usados na criacao.
```

Evidencia que seria anexada:

- Print da tela de acompanhamento do pedido.
- Numero do pedido visivel.

<a id="ev-ct-04"></a>

## EV-CT-04 - Status invalido

**Caso ligado:** CT-04  
**Tipo:** Funcional negativo  
**Status esperado:** Aprovado se o sistema bloquear a mudanca.

Entrada usada no teste:

```text
Status atual: CREATED
Status solicitado: DELIVERED
```

Resultado esperado:

```text
Alteracao bloqueada.
Mensagem esperada: Transicao de status nao permitida.
```

Evidencia que seria anexada:

- Print da mensagem de erro.
- Registro do status antes e depois da tentativa.

<a id="ev-ct-05"></a>

## EV-CT-05 - Solicitacao de pagamento simulado

**Caso ligado:** CT-05  
**Tipo:** Integracao positivo  
**Status esperado:** Aprovado

Entrada usada no teste:

```text
Pedido: PED-0001
Valor do pedido: R$ 24,00
Forma de pagamento: Simulada
```

Resultado esperado:

```text
Pagamento solicitado.
Status do pagamento: REQUESTED
Valor do pagamento: R$ 24,00
```

Evidencia que seria anexada:

- Print ou registro da tela de pagamento solicitado.
- Valor do pedido e valor do pagamento comparados.

<a id="ev-ct-06"></a>

## EV-CT-06 - Pagamento simulado aprovado

**Caso ligado:** CT-06  
**Tipo:** Integracao positivo  
**Status esperado:** Aprovado

Entrada usada no teste:

```text
Pedido: PED-0001
Evento de pagamento: APPROVED
Assinatura do evento: valida
```

Resultado esperado:

```text
Evento recebido.
Pedido atualizado para PAID.
```

Evidencia que seria anexada:

- Print da tela com status PAID.
- Registro do evento aprovado.

<a id="ev-ct-07"></a>

## EV-CT-07 - Pagamento simulado rejeitado

**Caso ligado:** CT-07  
**Tipo:** Integracao negativo  
**Status esperado:** Aprovado se o sistema tratar a rejeicao.

Entrada usada no teste:

```text
Pedido: PED-0002
Evento de pagamento: REJECTED
Assinatura do evento: valida
```

Resultado esperado:

```text
Evento recebido.
Pedido atualizado para PAYMENT_FAILED.
Cliente orientado a tentar novamente.
```

Evidencia que seria anexada:

- Print da tela com status PAYMENT_FAILED.
- Mensagem para nova tentativa de pagamento.

<a id="ev-ct-08"></a>

## EV-CT-08 - Assinatura invalida no pagamento

**Caso ligado:** CT-08  
**Tipo:** Seguranca negativo  
**Status esperado:** Aprovado se o sistema rejeitar o evento.

Entrada usada no teste:

```text
Pedido: PED-0003
Evento de pagamento: APPROVED
Assinatura do evento: invalida
```

Resultado esperado:

```text
Evento rejeitado.
Mensagem esperada: Assinatura invalida.
Status do pedido nao deve mudar.
```

Evidencia que seria anexada:

- Print ou registro da rejeicao.
- Status do pedido antes e depois da tentativa.
