# FacturaExpress — estrutura final e roadmap E2E

**Repositório:** `acjl-mz/facturaexpress`  
**Backend exclusivo:** Supabase  
**Frontend actual:** Next.js / TypeScript  
**Mercado e enquadramento:** Moçambique  
**Estado desta estrutura:** baseline de governação; não representa implementação funcional adicional.

## 1. Definição do produto

O FacturaExpress é um sistema de facturação centrado em preparar, validar, emitir quando legalmente autorizado, reproduzir, imprimir, arquivar e acompanhar documentos e os respectivos recebimentos. As integrações online devem alimentar o mesmo núcleo documental e fiscal.

O produto não deve evoluir para ERP genérico. CRM, contabilidade geral, inventário, compras, fornecedores, tesouraria autónoma, reconciliação bancária autónoma, BI e gestão administrativa geral ficam fora do âmbito. Permanecem apenas dados e operações estritamente necessários ao ciclo de facturação.

## 2. Arquitectura lógica final

```text
Interfaces
  └─ Web (actual) / futura Mobile (adiada)
       │
       ▼
API versionada / camada de aplicação
  ├─ autenticação, tenant activo e autorização
  ├─ validação de contratos e idempotência
  └─ orquestração de casos de uso
       │
       ▼
Domínio central (regras no servidor)
  ├─ documentos e rascunhos
  ├─ motor fiscal versionado
  ├─ emissão, séries e numeração transaccional
  ├─ pagamentos e recebimentos ligados a documentos
  ├─ rectificações, anulações e reembolsos
  └─ auditoria e eventos
       │
       ▼
Supabase — backend único
  ├─ PostgreSQL / Data API / RPC
  ├─ Auth
  ├─ RLS e políticas por tenant
  ├─ Storage privado
  └─ Edge Functions / Realtime quando necessários
       │
       ▼
Serviços externos
  ├─ AT: apenas interfaces/especificações oficialmente confirmadas
  ├─ M-Pesa, e-Mola, mKesh e outros providers
  ├─ bancos e gateways
  └─ websites, lojas online e marketplaces
```

Vercel aloja a aplicação web; não é backend nem fonte de verdade fiscal. Não usar ligação PostgreSQL directa ou backend alternativo.

## 3. Domínios e responsabilidades

### 3.1 Identidade e contexto multiempresa
- Utilizador, membership, papel, tenant activo e estabelecimento.
- Tenant resolvido a partir da sessão/membership validada, nunca apenas do payload.
- RLS em todas as tabelas expostas; RPCs privilegiadas verificam actor, papel, tenant e permissões.
- Auditoria de acessos e operações críticas.

### 3.2 Cadastros mínimos de facturação
- Emitente/organização, estabelecimentos, clientes/adquirentes e artigos/serviços.
- NUIT, contactos e campos obrigatórios conforme legislação confirmada.
- Snapshots documentais não mudam quando o cadastro é actualizado.
- Não expandir para CRM ou gestão comercial autónoma.

### 3.3 Documentos e emissão
- Rascunho, validação, emissão, consulta, impressão, arquivo e histórico.
- Tipos documentais apenas quando regras, modelos e transições estejam confirmados.
- Séries e numeração atómicas, com controlo de concorrência e idempotência.
- Documento emitido imutável; alterações posteriores por fluxo legal próprio.

### 3.4 Motor fiscal
- Perfil fiscal por tenant: IVA ou ISPC, mutuamente exclusivos.
- Regras versionadas por vigência, natureza da operação, classificação e fundamento.
- Retenções IRPS/IRPC determinadas pela natureza da operação e papel das partes, não pelo canal de pagamento.
- Nenhuma taxa ou menção é inferida sem base legal confirmada.
- Mapas internos são auxiliares; não se apresentam como formulários oficiais, DUC ou comprovativos.

### 3.5 Pagamentos e recebimentos
- Entidade pagamento separada da factura, do comprovativo e do recibo fiscal.
- Um documento pode ter vários pagamentos e canais, incluindo pagamentos parciais.
- Canais: carteira móvel, banco/transferência, numerário, cheque e outros configuráveis.
- Guardar provider/método original e normalizado, referência, identificador transaccional, valor, moeda, data/hora, estado, operador e origem.
- Comprovativo é evidência, não prova automática de liquidação.
- Cheque só é liquidado após compensação confirmada.
- Separar bruto, fees, retenções e líquido. Reembolso/reversão cria evento ligado à transacção original e documento legal aplicável.
- Estado do pagamento não reescreve o documento fiscal.

### 3.6 Integrações
- Conectores de checkout, e-commerce, marketplaces, carteiras móveis, bancos e gateways.
- Credencial da integração identifica tenant; payload externo não escolhe tenant.
- HMAC/assinatura, timestamp, anti-replay, idempotência, inbox/outbox, retries, dead-letter e auditoria.
- Identificar vendedor jurídico/merchant of record; não facturar em nome da plataforma por defeito.
- Emissão automática por webhook permanece desligada até validação legal/AT e autorização expressa.

### 3.7 Documentos e Storage
- PDF, anexos e comprovativos em Storage privado, com tenant/documento, MIME, tamanho, hash, autor e data.
- URLs assinadas de curta duração; políticas de acesso tenant-scoped.
- PDF fiscal reproduz snapshot imutável e versão do renderer.
- Templates por organização não podem omitir menções obrigatórias.

## 4. Milestones finais

Os milestones organizam a execução e os critérios funcionais. **Não introduzem novos pesos**: a ponderação oficial continua a ser a do `docs/PAINEL-PROGRESSO-100.md`, até decisão expressa do responsável do produto.

### M1 — Fundação, identidade, tenant e segurança
**Inclui:** autenticação, membership, tenant activo explícito, papéis, RLS, RPCs privilegiadas, auditoria, configuração Supabase e contratos base.

**Aceitação E2E**
- Sessão identifica tenant activo de forma explícita e validada.
- Utilizador sem membership não acede a dados nem executa RPC.
- Testes negativos entre dois tenants e entre papéis.
- Todas as tabelas expostas têm RLS e políticas justificadas.
- SECURITY DEFINER tem search_path fixo, grants mínimos e validação interna.
- Nenhum segredo é exposto no cliente/logs.

**Dependências:** nenhuma; é gate para todos os restantes milestones.

### M2 — Preparação, validação e emissão transaccional
**Inclui:** cadastros mínimos, rascunhos, linhas, cálculos no servidor, validação, série, autorização, numeração e emissão.

**Aceitação E2E**
- Criar, editar, guardar, recuperar e validar rascunho.
- Rejeitar payload inválido, referências cross-tenant e alterações a documento emitido.
- Cálculos finais exclusivamente no servidor.
- Validar regime fiscal, campos obrigatórios, série e autorização AT aplicável.
- Emissão atómica: número, snapshot, estado e auditoria na mesma transacção.
- Concorrência/retry não duplica documento nem consome números indevidamente.
- Sem autorização AT válida, emissão de produção fica bloqueada.

**Dependências:** M1; matriz fiscal validada de M3 para regras aplicáveis.

### M3 — Motor fiscal e conformidade AT
**Inclui:** IVA/ISPC, classificação, taxas, isenções, retenções, arredondamentos, vigências, comunicação, SAF-T (Moz), dossier e procedimento de autorização.

**Aceitação E2E**
- IVA e ISPC mutuamente exclusivos no perfil fiscal.
- Cada regra tem fonte, artigo, vigência, versão, condições e testes.
- Retenção depende da natureza da operação e partes; canal não altera incidência.
- Casos de teste fiscais aprovados por revisão fiscal competente.
- Layouts, schemas, canais e prazos AT só implementados após especificação oficial.
- Dossier técnico e evidência da decisão formal aplicável.
- Nunca declarar certificação/autorização sem prova formal.

**Dependências:** M1; integração com M2 e M4. Dependências externas da AT devem permanecer visíveis.

### M4 — Ciclo documental, PDF, impressão e arquivo
**Inclui:** snapshot imutável, FT/FR e outros tipos legalmente confirmados, rectificações/anulações, PDF, templates, Storage e comprovativos.

**Aceitação E2E**
- Documento emitido não é editável nem apagável.
- Snapshot contém os dados e regras aplicados na emissão.
- PDF é gerado do snapshot e tem hash/versão de renderer.
- Arquivo privado tenant-scoped e acesso cross-tenant negado.
- Reimpressão mantém conteúdo original; cópia/segunda via segue regra confirmada.
- NC/ND/anulação só habilitadas após validação legal.
- Comprovativo de pagamento não é apresentado como recibo fiscal.

**Dependências:** M1 e M2; M3 para modelos e menções legais.

### M5 — Pagamentos, recebimentos e integrações online
**Inclui:** registo manual e por API, pagamentos parciais, canais, comprovativos, webhooks, gateways, reconciliação associada a facturas e reembolsos.

**Aceitação E2E**
- Factura e pagamento são entidades distintas, ligadas por relação auditável.
- Uma factura aceita múltiplos pagamentos e canais; saldo recalculado transaccionalmente.
- M-Pesa/e-Mola/mKesh e providers configurados preservam método original e canal normalizado.
- Transferência manual exige canal/banco e referência; comprovativo não confirma liquidação.
- Numerário regista operador/data/hora; cheque mantém estado pendente até compensação.
- Pagamento tem estado, origem, referência, timestamp, moeda, montante e idempotency key.
- Webhooks validados por assinatura, timestamp, anti-replay e idempotência.
- Fees, retenções e líquido são campos distintos; canal não determina tratamento fiscal.
- Refund/chargeback/reversão cria evento; nunca altera factura emitida.
- Storage privado e isolamento de comprovativos por tenant.
- Emissão automática por webhook permanece desactivada até gate legal/AT.

**Dependências:** M1, M2 e M4; M3 para classificação fiscal e retenções.

### M6 — Testes integrados, release e operação
**Inclui:** testes E2E, segurança, regressão, observabilidade, backups, recuperação, build e release.

**Aceitação E2E**
- Percurso autenticado: rascunho → validação → emissão autorizada → PDF → arquivo → consulta.
- Percurso de pagamento: registo/API → confirmação → saldo → recibo quando legalmente aplicável → reversão/refund.
- Testes multi-tenant e por papel com resultados negativos.
- Testes de concorrência, idempotência, timeout, retry, duplicação e falha parcial.
- Build, lint, typecheck e testes automatizados aprovados.
- Logs sem falhas críticas; runtime observado.
- Backup/restauro e procedimentos de operação documentados.
- Deploy apenas com milestone aplicável a 100% e autorização individual explícita.

**Dependências:** M1–M5.

### M7 — Preparação para API/mobile, sem iniciar aplicação
**Inclui:** contratos versionados, OpenAPI, erros estáveis, idempotência e independência da UI.

**Aceitação**
- Web consome contratos versionados e regras centrais do backend.
- Contratos documentados e testados.
- Nenhuma regra fiscal, numeração ou transição exclusiva do browser.
- Nenhuma aplicação nativa, sincronização offline de documentos emitidos ou publicação em lojas nesta fase.
- Início de mobile depende de decisão expressa, produção validada e licença/autorização AT confirmada.

**Dependências:** desenho de M1–M6; implementação mobile permanece adiada.

## 5. Gates globais de lançamento

1. Segurança e isolamento multiempresa comprovados.
2. Emissão bloqueada quando autorização legal/AT não estiver confirmada.
3. Regras fiscais e documentos suportados revistos e versionados.
4. E2E de emissão e reprodução aprovados.
5. Pagamentos e integrações não alteram indevidamente documentos ou impostos.
6. Storage privado e integridade documental comprovados.
7. Observabilidade, recuperação e release aprovados.
8. Autorização formal AT aplicável confirmada antes de declarar produção fiscal autorizada.

## 6. Ordem de execução

M1 → M2 → M3/M4 em integração → M5 → M6 → M7 (preparação contratual, sem app). A ordem pode ter trabalho paralelo de documentação, mas dependências e gates não podem ser ignorados.

## 7. Fora de âmbito

- CRM, ERP, contabilidade geral e inventário.
- Tesouraria e reconciliação bancária autónomas.
- Gestão de compras/fornecedores.
- BI e mapas financeiros gerais.
- Emissão offline e numeração local.
- Aplicação mobile antes dos gates expressos.
- Integrações de produção ou emissão automática sem validação legal, técnica e autorização.

## 8. Documentos de referência

- `docs/FACTURAEXPRESS_MASTER_DIRECTIVE.md` — directiva vinculativa.
- `docs/PAINEL-PROGRESSO-100.md` — pesos e progresso oficial.
- `docs/DESENHO-FUNCIONAL.md` — experiência e regras funcionais.
- `docs/ARCHITECTURE.md` — arquitectura técnica.
- `docs/PLANO-FECHO-EMISSAO-FACTURAS-MOBILE-READY.md` — fecho de emissão e preparação mobile.
- `docs/INTEGRACAO-PLATAFORMAS-COBRANCAS-ONLINE-AT.md` — integração de plataformas e cobrança.
- `docs/LEGAL-COMPLIANCE-MZ.md` — matriz legal, sujeita a validação das fontes e vigências.

## 9. Plano de entrega por fases — MVP e Fase 2 (actualização 02/01/2027)

### Fase 1 — MVP obrigatório
O MVP é uma aplicação web de facturação multiempresa para Moçambique, centrada em preparar, validar, emitir quando legalmente autorizado, imprimir, arquivar e acompanhar facturas e recebimentos. Inclui obrigatoriamente canais de integração com websites/lojas online e WhatsApp Business.

**M1 — Fundação e segurança:** organização/emitente, utilizadores, memberships, tenant activo explícito, perfis IVA ou ISPC mutuamente exclusivos, séries, RLS, RPCs privilegiadas e auditoria.

**M2 — Núcleo de facturação e emissão:** clientes e artigos/serviços mínimos, rascunhos, edição/recuperação, linhas e cálculos no servidor, validações, séries, numeração transaccional, autorização aplicável e emissão imutável.

**M3 — Fiscalidade e AT:** regras IVA/ISPC versionadas, classificações, retenções quando legalmente aplicáveis, menções e validações documentais, dossier técnico e preparação da aprovação. Comunicação/SAF-T só segundo especificação oficial confirmada.

**M4 — Documentos e impressão:** snapshots, templates por organização, PDF, impressão, arquivo privado, hash, reimpressão e comprovativos associados.

**M5 — Recebimentos e integrações MVP:** registo de pagamentos ligados a facturas; canais numerário, cheque, banco/transferência e carteiras móveis declaradas; pagamentos parciais e saldo. Inclui dois conectores/canais obrigatórios:
- Website/loja: API versionada para receber encomendas/vendas/pedidos, resolver tenant por credencial, validar e mapear dados, criar rascunho, consultar estado e devolver PDF/link seguro após emissão.
- WhatsApp Business: API oficial, recepção de pedidos, recolha guiada de dados, identificação do tenant, criação de rascunho, revisão humana, consulta e envio de PDF/link após emissão.
- Segurança transversal: scopes mínimos, assinatura/HMAC quando aplicável, timestamp, anti-replay, idempotência, inbox/outbox, retries, limites de payload, redacção de dados sensíveis e auditoria.
- Ambos os canais usam o mesmo motor de facturação e fiscalidade; nenhum conector calcula impostos, cria numeração ou altera documentos emitidos.
- Emissão automática a partir de canais externos ou eventos de pagamento fica desligada até validação legal/AT e autorização expressa.

**M6 — Testes, dossier e fecho do MVP:** E2E web e por ambos os canais externos; testes multi-tenant, papéis, idempotência, falhas/retries, emissão autorizada, PDF, arquivo, pagamentos, segurança, build, runtime, observabilidade e dossier AT. Fecho técnico e aprovação AT são gates separados.

**M7 — Preparação arquitectural:** contratos API versionados e OpenAPI reutilizáveis. Não desenvolver aplicação mobile nesta fase.

### Critérios específicos de aceitação das integrações no MVP
- Um website autorizado consegue submeter uma venda/pedido sem escolher livremente o tenant no payload.
- Um evento repetido não cria encomenda, rascunho, pagamento ou factura duplicada.
- Dados incompletos ou fiscalmente ambíguos geram estado de revisão, com erro recuperável.
- Um pedido WhatsApp fica associado à empresa correcta e conserva referência/conversa sem expor dados entre empresas.
- A factura é sempre preparada e emitida pelo motor central; o canal externo recebe apenas estado e documento a que tem direito.
- PDF/link enviado pelo WhatsApp ou devolvido ao website usa acesso privado e temporário.
- A emissão não ocorre automaticamente por simples recepção de encomenda, mensagem ou pagamento.

### Fase 2 — apenas após fecho do MVP e aprovação/autorização AT aplicável
- Expansão para marketplaces, múltiplos vendedores e regras de merchant of record.
- Conectores específicos adicionais para plataformas de e-commerce.
- Integrações avançadas com gateways, carteiras móveis e bancos, confirmação automática de liquidação e reconciliação.
- Automação avançada de reembolsos, chargebacks, retenções e operações digitais.
- Comunicação AT e SAF-T adicionais, quando os formatos/canais oficiais estiverem confirmados.
- Aplicação mobile, apenas após produção validada e decisão expressa.

### Fora de âmbito
CRM, ERP, contabilidade geral, inventário, compras/fornecedores, tesouraria autónoma, reconciliação bancária autónoma, BI e gestão administrativa geral permanecem fora do produto. Só se mantêm dados e operações estritamente necessários à facturação.

Esta secção actualiza e prevalece sobre a colocação genérica de integrações online em M5 quando tal possa sugerir que website ou WhatsApp são adiados para a Fase 2.