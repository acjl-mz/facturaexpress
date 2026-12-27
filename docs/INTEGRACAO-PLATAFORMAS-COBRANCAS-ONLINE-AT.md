# Integração do FacturaExpress com plataformas de venda e cobrança online

**Data:** 27 de Dezembro de 2026  
**Âmbito:** preparação e emissão de facturas a partir de vendas/cobranças originadas em websites, lojas online, marketplaces, aplicações e plataformas de pagamento.  
**Backend:** Supabase. **API:** Next.js server routes, com contratos independentes da interface web e reutilizáveis pela futura app mobile.

## 1. Objectivo de produto

Permitir que uma venda/cobrança iniciada num website ou plataforma seja recebida automaticamente pelo FacturaExpress, validada, associada ao emitente correcto e transformada num documento fiscal quando o momento e os requisitos legais de emissão estiverem satisfeitos.

O sistema deve eliminar a redigitação manual de dados de facturação, reduzir omissões e duplicações, manter rastreabilidade entre encomenda, pagamento, liquidação, factura e eventual reembolso e preparar informação organizada para as obrigações fiscais aplicáveis.

**A integração não significa que todo o pagamento online gera automaticamente uma factura, nem que todo o pagamento está sujeito às mesmas retenções.** A classificação depende da operação, natureza do bem/serviço, residência e estatuto das partes, papel de cada entidade na cadeia de pagamento e regras legais aplicáveis.

## 2. Enquadramento regulamentar observado em 27/12/2026

### 2.1 Comunicação de facturas à AT
O Decreto n.º 72/2026, de 11 de Novembro, altera e republica o Regulamento do CIVA e prevê submissão à AT das facturas/documentos equivalentes por ficheiro padronizado, com requisitos técnicos a definir em regulamentação complementar. A EY reporta entrada em vigor 60 dias após publicação. A especificação técnica oficial do ficheiro, canal, validações e recibos não foi localizada nesta auditoria; não codificar um formato próprio como se fosse oficial. Fonte: EY Moçambique, alerta de 18/11/2026 (ver ligações no relatório de fontes).

### 2.2 Operações de bens e serviços digitais e entidades de pagamento/intermediação
A AT emitiu o Comunicado n.º 11/2026 em 04/12/2026 sobre tributação de bens e serviços digitais. As fontes secundárias consultadas descrevem obrigações de retenção, liquidação e entrega por entidades envolvidas no processamento, facilitação, liquidação, compensação, intermediação ou pagamento de operações tributáveis relativas a bens/serviços digitais, com taxas legais referidas de 16% para IVA e 10% para IRPS ou IRPC, conforme a natureza do beneficiário/rendimento e enquadramento. Os Decretos n.º 70/2026 (IRPC), 72/2026 (IVA) e 73/2026 (IRPS) são indicados como instrumentos regulamentares relevantes. Fontes: KPMG TaxNewsFlash de 18/12/2026; FMA Advogados de 04/12/2026; comunicado noticiado por Club of Mozambique/MzNews.

**Cautelas legais a preservar no software:**
- Não aplicar automaticamente 16% + 10% a todas as vendas online, a todos os pagamentos ou a todos os comerciantes.
- A regra descrita está ligada a operações tributáveis de bens/serviços digitais e ao papel funcional das entidades intervenientes. A mera existência de checkout online não prova que o comerciante ou o gateway é agente de retenção para aquela operação.
- A cadeia pode conter vários intermediários; fontes profissionais identificam dúvidas sobre qual entidade retém, sobreposição com autoliquidação B2B e risco de dupla retenção. O sistema deve registar os papéis e permitir reconciliação, sem duplicar retenções.
- A classificação de IVA, IRPS e IRPC depende dos factos da operação e do estatuto do fornecedor/beneficiário. A taxa de 10% não deve ser tratada como uma retenção universal aplicável simultaneamente em IRPS e IRPC.
- Datas exactas de início, interpretação do Comunicado n.º 11/2026 e procedimentos de entrega devem ser confirmados no texto oficial integral e junto da AT. As fontes consultadas apontam para aplicação a partir de Janeiro de 2027, mas a implementação deve ser parametrizada por vigência e fonte oficial, não por constantes fixas.
- O motor de facturação e o registo de retenções são conceitos distintos. O evento de pagamento pode ser evidência de liquidação/retenção, mas não substitui a factura do fornecedor nem a obrigação declarativa do agente, salvo regra expressa aplicável.

### 2.3 Licenciamento de operadores digitais
O INTIC publicou aviso relativo ao registo/licenciamento de provedores intermediários e operadores de plataformas digitais, com referência ao Decreto n.º 59/2023 e alterações pelo Decreto n.º 44/2025. Este enquadramento é distinto da autorização AT de software de facturação. O FacturaExpress deve funcionar como software de facturação/integrador técnico, sem se assumir operador de marketplace, processador de pagamentos ou agente de retenção sem análise do modelo contratual e regulatório. Fontes: INTIC, aviso de 25/02/2026 e notícia de 22/10/2026.

## 3. Modelos de integração a suportar

1. **Website/loja do próprio comerciante:** encomenda e confirmação de pagamento entram no FacturaExpress; a factura é emitida pelo NUIT/empresa que vendeu.
2. **Marketplace/intermediário:** identificar plataforma, vendedor efectivo, merchant of record, comissões, montante bruto, valor pago ao vendedor e retenções. Nunca emitir automaticamente a factura de todo o marketplace em nome do operador se o vendedor for terceiro.
3. **Gateway/processador de pagamento:** receber eventos de pagamento/liquidação/reembolso, relacionando-os com a encomenda original. O gateway não é necessariamente o vendedor.
4. **Fornecedor de bens/serviços digitais não residente:** recolher país/residência, natureza digital, estatuto do fornecedor, localização/estatuto do adquirente, cadeia de pagamento e retenções efectuadas; classificar para revisão fiscal.
5. **Importação de dados em lote:** CSV/JSON assinado ou importação controlada para plataformas sem webhooks, com validação e reconciliação.

## 4. Arquitectura proposta

```
Website / Loja / Marketplace / App
              |
       API ou Webhook assinado
              |
    Gateway de integração FacturaExpress
    - autenticação da integração
    - tenant resolvido pela credencial
    - validação de assinatura e timestamp
    - idempotência / anti-replay
    - validação de esquema
              |
     Caixa de entrada de eventos (inbox)
              |
   Normalização + classificação fiscal
              |
  Correspondência encomenda / pagamento
              |
      Motor de facturação central
      - cliente / emitente
      - artigos / linhas / IVA / retenções
      - rascunho e aprovação
      - emissão autorizada
              |
   PDF / arquivo / reconciliação / auditoria
              |
     Resposta à plataforma de origem
     - estado
     - número/data
     - link seguro do documento
```

A integração deve usar o mesmo motor central da interface web e da futura app mobile. Nunca duplicar cálculo fiscal ou numeração nos conectores.

## 5. Contratos API propostos (v1)

### 5.1 Registar encomenda / operação de venda
`POST /api/v1/integrations/orders`

Headers obrigatórios:
- `Authorization: Bearer <integration-token>`
- `Idempotency-Key: <uuid>`
- `X-Integration-Timestamp: <unix-seconds>`
- `X-Integration-Signature: <HMAC-SHA256>`

Payload lógico:
- `source.platform`, `source.store_id`, `source.event_id`, `source.order_id`
- `transaction.occurred_at`, `transaction.currency`, `transaction.gross_amount`, `transaction.discount_amount`, `transaction.shipping_amount`
- `seller.legal_name`, `seller.nuit`, `seller.country`, `seller.is_resident`, `seller.merchant_of_record`
- `buyer.name`, `buyer.nuit`, `buyer.country`, `buyer.customer_type`, `buyer.email`
- `items[].external_item_id`, `items[].description`, `items[].quantity`, `items[].unit`, `items[].unit_price`, `items[].discount`, `items[].tax_category`, `items[].supply_type` (goods, service, digital_goods, digital_service)
- `fulfilment.status`, `fulfilment.occurred_at`
- `tax_context.supplier_residency`, `tax_context.buyer_status`, `tax_context.digital_supply`, `tax_context.tax_included`, `tax_context.tax_reference`

A credencial determina o tenant. Os campos seller/tenant do payload são comparados com o tenant autorizado; não podem transferir a operação para outro tenant.

### 5.2 Evento de pagamento
`POST /api/v1/integrations/payments/events`

Campos:
- `source.event_id`, `source.payment_id`, `source.order_id`, `source.provider`
- `payment.status` (authorized, captured, settled, failed, refunded, partially_refunded, chargeback)
- `payment.amount`, `payment.currency`, `payment.occurred_at`, `payment.reference`
- `settlement.gross_amount`, `settlement.fees`, `settlement.net_amount`, `settlement.payout_reference`
- `withholding[].tax_type` (VAT, IRPS, IRPC), `withholding[].rate`, `withholding[].amount`, `withholding[].certificate_reference`, `withholding[].withheld_by`, `withholding[].period`
- `refund.original_payment_id`, `refund.amount`, `refund.reason`

Um webhook de pagamento nunca altera silenciosamente uma factura emitida. Reembolso/chargeback cria um caso de reconciliação e só origina NC/anulação após validação do procedimento legal e vínculo ao documento original.

### 5.3 Consultar resultado
- `GET /api/v1/integrations/events/{eventId}`
- `GET /api/v1/integrations/orders/{externalOrderId}`
- `GET /api/v1/integrations/documents/{documentId}`

A resposta distingue: received, validated, needs_review, draft_created, invoice_issued, rejected, duplicate, reconciled. Devolver erros estruturados (`code`, `message`, `retryable`) sem expor dados de outras empresas.

### 5.4 Notificação de retorno
Quando a factura for emitida ou rejeitada, enviar webhook de retorno à plataforma com ID externo, ID interno, estado, número, data e URL assinada de curta duração para PDF, se permitido. Assinar payload e aplicar retries com backoff e fila de falhas.

## 6. Persistência Supabase — entidades propostas

As tabelas seguintes são uma proposta lógica, ainda não aplicada à base de dados. Todas as tabelas expostas devem ter RLS e tenant_id obrigatório.

- `integration_connections`: tenant_id, nome, tipo de plataforma, estado, scopes, secret_hash, signing_secret_ref, created_by, rotated_at, last_seen_at.
- `integration_events`: tenant_id, connection_id, provider_event_id, event_type, idempotency_key, payload_hash, payload_redacted, received_at, processed_at, status, retry_count, error_code, error_message. Unique(connection_id, provider_event_id) e unique(connection_id, idempotency_key).
- `external_orders`: tenant_id, connection_id, external_order_id, seller_reference, customer_id, external_status, currency, gross_amount, discount_amount, shipping_amount, fulfilment_status, tax_classification_status, linked_document_id, payload_hash. Unique(connection_id, external_order_id).
- `external_order_lines`: tenant_id, external_order_id, external_line_id, description, quantity, unit, unit_price, discount, supply_type, tax_category, tax_code, tax_rate_snapshot.
- `external_payment_events`: tenant_id, connection_id, external_payment_id, external_event_id, external_order_id, status, gross_amount, fees, net_amount, currency, occurred_at, settlement_reference, refund_of, chargeback_reference. Idempotência por evento e fornecedor.
- `external_withholdings`: tenant_id, payment_event_id, tax_type, rate, taxable_base, amount, withheld_by, certificate_reference, period, legal_rule_id, verification_status.
- `tax_rule_versions`: tax_type, scope, conditions JSONB, rate, calculation_method, effective_from, effective_to, legal_source, confirmation_status, approved_by. Alterações versionadas; nunca editar retroactivamente regra usada por documento emitido.
- `integration_delivery_attempts`: tenant_id, event_id, destination, status, attempts, next_attempt_at, response_code, response_hash.

Não guardar tokens/segredos em texto simples. Preferir referência a segredo protegido; no mínimo, guardar hash de token e manter HMAC secret apenas em ambiente seguro. Não guardar dados completos de cartão, CVV ou credenciais de pagamento. Minimizar dados pessoais e redigir payloads sensíveis.

## 7. Motor de classificação fiscal e prevenção de retenção duplicada

Antes de criar factura ou calcular retenções, classificar:
1. O que foi fornecido: bem físico, serviço, bem digital ou serviço digital.
2. Quem é o fornecedor jurídico e quem é merchant of record.
3. Residência/estatuto fiscal do fornecedor e adquirente.
4. Quem recebeu, processou, facilitou, liquidou ou intermediou o pagamento.
5. Se existe retenção já efectuada e prova/certificado.
6. Se o pagamento é bruto, líquido de comissão, parcial, refund ou chargeback.
7. Se existe autoliquidação ou outra regra concorrente.

Resultado do motor:
- `auto_process`: operação clara, dados completos, sem retenção/ambiguidade legal.
- `needs_tax_review`: dúvida sobre agente de retenção, digitalidade, residência, base, taxa, tratado, B2B/autoliquidação ou dupla retenção.
- `blocked_missing_data`: NUIT, fornecedor, comprador, montante, moeda, origem ou prova em falta.
- `duplicate`: evento já processado.
- `rejected`: assinatura inválida, tenant não autorizado, moeda/valor inválido ou evento incompatível.

As taxas são obtidas de `tax_rule_versions` pela data da operação e âmbito, nunca de constantes embutidas no conector. A regra não deve somar IVA e retenção de IRPS/IRPC cegamente. A retenção já feita deve ser registada como movimento separado com prova e reconciliação.

## 8. Fluxo de emissão automática — controlado

Configuração por tenant e tipo de operação:
- Apenas receber e criar rascunho (padrão inicial).
- Criar rascunho e pedir aprovação humana.
- Emissão automática após confirmação do evento legalmente relevante, somente após validação AT e aprovação explícita do tenant.

O padrão inicial deve ser **receber → validar → rascunho → revisão**. A emissão automática fica desactivada por defeito até confirmar o momento legal da emissão, campos obrigatórios, autorização AT, regras de séries e tratamento de cancelamentos/reembolsos.

O evento `payment.captured` não deve ser universalmente interpretado como momento fiscal da emissão. A regra pode depender da entrega/prestação, adiantamento, factura já emitida e legislação específica.

## 9. Segurança, resiliência e auditoria

- Segredo distinto por integração, scopes mínimos e rotação/revogação.
- HMAC sobre corpo bruto, timestamp curto, comparação constante e protecção anti-replay.
- Limites de taxa, tamanho máximo do payload e validação Zod.
- Idempotência persistente, fila inbox/outbox, retries exponenciais e dead-letter queue.
- Processamento assíncrono; webhook responde 2xx apenas após persistir o evento de forma durável.
- Isolamento multi-tenant validado pela credencial e repetido na camada SQL/RLS.
- Nunca aceitar tenant_id do payload como fonte de autorização.
- Logs sem tokens, cartões ou dados pessoais desnecessários.
- Histórico imutável da transformação payload → operação → documento → retenção → reconciliação.
- Não guardar dados de cartão; usar tokens/referências do PSP.
- Monitorizar eventos pendentes, rejeitados, duplicados, falhas de callback e diferenças de liquidação.

## 10. Experiência de integração para os clientes

No futuro painel da empresa:
- Criar ligação e escolher plataforma/protocolo.
- Gerar credencial uma única vez e mostrar instruções de integração.
- Definir mapeamento de produtos/categorias fiscais.
- Configurar política de emissão (rascunho, aprovação, automática quando autorizada).
- Ver eventos recebidos, erros, duplicados e reconciliação.
- Testar ligação em sandbox com eventos sintéticos.
- Desactivar/rodar credenciais e consultar auditoria.

O painel é ferramenta operacional da facturação, não um novo módulo de gestão autónomo.

## 11. Plano de implementação

### I1 — Contrato e modelo de dados
- Confirmar especificação legal e mapear os papéis das entidades.
- Criar migrations e RLS das tabelas de integração.
- Definir Zod schemas, OpenAPI, códigos de erro e testes de contrato.
- Criar credenciais e HMAC com rotação.

### I2 — Recepção fiável
- Endpoints de encomenda e pagamento.
- Inbox persistente, idempotência, anti-replay, validação e dead-letter.
- Adapter genérico primeiro; conectores específicos só com documentação dos fornecedores.

### I3 — Normalização e reconciliação
- Mapear vendedor, comprador, linhas, produtos, pagamentos, fees, settlement, refunds e retenções.
- Fila de revisão fiscal para casos ambíguos.
- Correspondência exacta com cliente/artigo/tenant.

### I4 — Ligação ao motor de facturação
- Criar rascunho a partir da encomenda validada.
- Evitar duplicação por external_order_id.
- Ligar documento emitido à ordem/pagamento.
- Só activar emissão automática após gate legal/AT e testes E2E.

### I5 — Conectores e certificação
- Priorizar integrações com documentação oficial e procura real: gateways/carteiras, plataformas de e-commerce e marketplaces.
- Testes sandbox, pagamentos parciais, falhados, liquidações, refunds e chargebacks.
- Preparar comunicação padronizada AT e SAF-T quando os esquemas oficiais forem entregues.

## 12. Questões que exigem resposta formal antes de automatizar retenção

Solicitar à AT esclarecimento escrito sobre:
- Definição e exemplos de entidade obrigada em cada papel (banco, carteira móvel, gateway, marketplace, PSP, loja).
- Como atribuir obrigação quando existem vários intermediários no mesmo pagamento.
- Interacção entre retenção do intermediário e autoliquidação B2B do adquirente.
- Tratamento de preço com IVA incluído, preço sem IVA, comissão, fee do gateway, pagamento parcial, chargeback e reembolso.
- Base, momento e taxa para IRPS versus IRPC e documentos/comprovativos de retenção.
- Prazo exacto de início e declaração/guia aplicável, inclusive a referência ao dia 10.
- Campos e formato para reportar transacções digitais e retenções.
- Se a factura é emitida pelo vendedor, plataforma ou merchant of record em cada modelo.

## 13. Critérios de aceitação

- Evento duplicado não duplica encomenda, pagamento, retenção ou factura.
- Assinatura inválida, timestamp fora da janela ou credencial revogada são rejeitados.
- Uma credencial de um tenant não consegue criar/consultar dados de outro.
- Eventos de pagamento falhado não criam factura.
- Pagamento parcial actualiza a reconciliação sem alterar a factura original.
- Reembolso/chargeback não apaga nem edita factura emitida.
- A mesma ordem gera no máximo o documento legalmente devido, com política explícita de emissão.
- Montantes bruto, taxas, comissão, retenções e líquido conciliam com a liquidação.
- Nenhuma retenção é calculada sem regra versionada, âmbito e evidência de aplicabilidade.
- Todos os eventos podem ser rastreados desde o payload de origem até ao documento e respectiva prova.
- O conector não contém regras fiscais nem numeração próprias; usa o motor central.

## 14. Estado da preparação

**Definido:** arquitectura, modelos lógicos, contratos API, segurança, reconciliação e gates fiscais.

**Ainda não implementado:** migrations/tabelas, RLS, credenciais de integração, endpoints, inbox/outbox, conectores e interface de configuração.

**Bloqueio de execução:** a ligação ao Supabase falhou nesta sessão com mensagem de indisponibilidade da base de dados. Por isso, não foram criadas tabelas nem alterado o schema. A implementação deve retomar com verificação de conectividade e auditoria do schema antes de aplicar migrations.

**Regra:** começar com adapter genérico e eventos de sandbox; não ligar produção a gateways reais, nem activar emissão/retensão automática antes da confirmação formal da AT e dos contratos de cada plataforma.


## 15. Actualização da pesquisa legal — 27/12/2026

A pesquisa de fontes publicada em Novembro/Dezembro de 2026 confirmou elementos mais precisos que devem orientar a configuração temporal do motor:

- Decreto n.º 70/2026 (IRPC), publicado em 09/11/2026: entrada em vigor 60 dias após publicação, indicada como **08/01/2027**.
- Decreto n.º 72/2026 (IVA), publicado em 11/11/2026: entrada em vigor 60 dias após publicação, indicada como **10/01/2027**.
- Decreto n.º 73/2026 (IRPS), publicado em 12/11/2026: entrada em vigor 60 dias após publicação, indicada como **11/01/2027**.
- Comunicado AT n.º 11/2026, de 04/12/2026: abrange entidades que, por função, processem, facilitem, liquidem, compensem, intermedeiem ou efectuem pagamentos de operações tributáveis relativas a bens/serviços digitais.
- As fontes profissionais consultadas descrevem IVA a 16% e retenção de IRPS **ou** IRPC a 10%, consoante o estatuto e a natureza do rendimento; não somar IRPS e IRPC sobre o mesmo beneficiário como se fossem dois impostos cumulativos.
- O alerta KPMG identifica expressamente dúvidas de sobreposição entre retenção por intermediários e autoliquidação B2B, bem como duplicação quando existem vários intermediários. Estes casos têm de ser encaminhados para revisão fiscal, não resolvidos por uma regra automática inventada.
- A EY descreve ainda a obrigação de comunicação de facturas à AT através de ficheiro padronizado, cujos requisitos técnicos dependem de regulamentação complementar. Não foi obtido nesta pesquisa o schema oficial.

Fontes consultadas:
1. KPMG TaxNewsFlash, 18/12/2026 — https://kpmg.com/us/en/taxnewsflash/news/2026/12/mozambique-digital-goods-services-vat-income-tax-withholding.html
2. EY Moçambique, 18/11/2026 — https://www.ey.com/pt_mz/technical/tax-alerts/alteracoes-ao-regulamento-do-codigo-do-iva
3. EY Moçambique, 18/11/2026 — https://www.ey.com/pt_mz/technical/tax-alerts/alteracoes-ao-irps
4. PwC, 24/11/2026 — https://www.pwc.pt/pt/pwcinforfisco/flash/mocambique/mocambique-alteracao-republicacao-regulamento-codigo-irps.html
5. PwC, 24/11/2026 — https://www.pwc.pt/pt/pwcinforfisco/flash/mocambique/mocambique-alteracao-republicacao-regulamento-codigo-irpc.html
6. FMA Advogados, 04/12/2026 — https://fma-advogados.com/retencao-imposto-pagamentos-digitais-mocambique/
7. Comunicado AT n.º 11/2026 noticiado pelo Club of Mozambique, 04/12/2026 — https://clubofmozambique.com/news/mozambique-tax-authority-sets-withholding-rules-for-digital-goods-and-services/

**Regra de implementação reforçada:** as datas de vigência devem ser configuradas por imposto, com base no diploma e publicação correspondentes. Não usar uma única data comum para IVA, IRPS e IRPC. A taxa legal é parametrizada por tipo de imposto, estatuto do beneficiário, natureza da operação e período. Se a entidade e a operação não forem inequivocamente abrangidas, encaminhar para revisão fiscal.
