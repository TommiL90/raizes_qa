# Checklist LGPD - Fluxo de Pedido Mobile

**Objetivo:** verificar se o fluxo deixa claro o uso dos dados do cliente e evita exposicao desnecessaria.

## Dados Exibidos no Pedido

| Campo | Deve aparecer? | Motivo |
|---|---|---|
| Numero do pedido | Sim | Cliente precisa acompanhar o pedido. |
| Nome completo do cliente | Evitar | Pode nao ser necessario na tela de acompanhamento. |
| E-mail | Evitar | Nao e necessario para acompanhar o pedido. |
| Telefone | Evitar | Nao e necessario para acompanhar o pedido. |
| Itens do pedido | Sim | Cliente precisa conferir o que comprou. |
| Valor total | Sim | Cliente precisa conferir o pagamento. |
| Status do pagamento | Sim | Cliente precisa saber se foi aprovado ou rejeitado. |

## Avisos e Consentimento

| Item | Pergunta | Resultado |
|---|---|---|
| LGPD-01 | Existe aviso dizendo para que os dados sao usados? | Sim / Nao |
| LGPD-02 | O aceite de promocoes e separado do pedido? | Sim / Nao |
| LGPD-03 | O consentimento de fidelidade nao vem pre-marcado? | Sim / Nao |
| LGPD-04 | Existe link ou texto curto sobre privacidade? | Sim / Nao |
| LGPD-05 | O cliente consegue pedir ajuste ou exclusao de dados? | Sim / Nao |

## Evidencia Esperada

```text
Anexar prints das telas onde aparecem:
1. Aviso de uso de dados.
2. Consentimento de fidelidade ou promocoes.
3. Tela de acompanhamento do pedido sem dados pessoais desnecessarios.
```

## Parecer QA

```text
Como QA junior, eu marcaria o fluxo como:
[ ] Aprovado
[ ] Reprovado
[ ] Aprovado com ressalvas

Motivo:
[preencher]
```
