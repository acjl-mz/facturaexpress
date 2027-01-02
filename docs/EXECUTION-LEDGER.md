# FacturaExpress — ledger único de execução

**Última revisão:** 30/12/2026  
**Branch de governação:** `governance/e2e-milestones-and-directives`  
**HEAD observado antes desta actualização:** `b5b6d75a9bc263b56747b99a10150a1bb5469bad`  
**Baseline global oficial:** 47% conforme painel histórico; não recalculado nesta actualização.

Este ledger é a fonte única do estado de execução. Um item só passa a `completed` com evidência verificável (commit, migration, teste/run, observação runtime ou documento oficial, conforme aplicável). A criação de documentação não prova implementação funcional.

## Estados
- `not_started`: ainda não executado.
- `in_progress`: execução iniciada, sem aceitação completa.
- `completed`: critérios satisfeitos e evidência registada.
- `blocked`: depende de resolução técnica/externa.
- `deferred`: adiado por decisão de âmbito.

## Registo

| ID | Milestone | Trabalho / critério | Estado | Dependências | Evidência disponível | Próxima acção |
|---|---|---|---|---|---|---|
| GOV-001 | Governação | Directiva mestra | completed | — | `docs/FACTURAEXPRESS_MASTER_DIRECTIVE.md`, SHA `8406abd7e0aa090a572565ee7935e3dfa799413f` | Rever em cada bulk |
| GOV-002 | Governação | Instruções AGENTS | completed | GOV-001 | Verificado em GitHub; blob SHA `31b2e804b69fc1149f8dbef68039ff8f7d59b410` | Manter actualizado |
| GOV-003 | Governação | Roadmap E2E M1–M7 | completed | GOV-001 | Verificado em GitHub; blob SHA `7fc65343557f61d85048215227feb9e8a1b37cad` | Usar como estrutura funcional |
| GOV-004 | Governação | Ledger único | completed | GOV-001 | Verificado em GitHub; blob SHA `17b46ced9771f4f188ce9f3959f67d95264ceba1` | Actualizar em cada bulk |
| M1-001 | M1 | Auditoria actual de tenant activo em sessão, API e RPC | not_started | — | Evidência histórica: `docs/PLANO-FECHO-EMISSAO-FACTURAS-MOBILE-READY.md` identifica selecção implícita da primeira membership; estado actual não revalidado | Auditar código e funções Supabase |
| M1-002 | M1 | Auditoria integral de RLS, SECURITY DEFINER e grants | not_started | M1-001 | Painel histórico regista 30 tabelas/83 policies/5 funções SECURITY DEFINER em 23/11; não é evidência actual | Inventariar schema e testar isolamento |
| M2-001 | M2 | E2E de rascunho, edição e recuperação | not_started | M1 | APIs POST/PATCH documentadas historicamente; runtime autenticado não demonstrado | Inspeccionar código e executar testes isolados |
| M2-002 | M2 | Emissão transaccional, autorização AT e numeração | blocked | M1, M3 | Histórico indica 0 autorizações em `tenant_fiscal_authorizations`; consultar estado actual antes de qualquer conclusão | Revalidar autorização, RPC e sequência |
| M3-001 | M3 | Regras IVA/ISPC/retencões versionadas e testadas | in_progress | M1, M2 | Documentação legal existe; confirmação técnica/fiscal actual incompleta | Inventariar regras e validar fontes oficiais |
| M3-002 | M3 | Especificações AT, comunicação e SAF-T | blocked | M2 | Layout/schema/canal técnico oficial não demonstrado nos registos consultados | Obter documentação oficial aplicável |
| M4-001 | M4 | Snapshot imutável e PDF/arquivo privado | not_started | M1, M2, M3 | Histórico indica impressão via browser; arquivo final Storage não demonstrado | Auditar código, Storage e RLS |
| M4-002 | M4 | Comprovativos privados tenant-scoped | not_started | M1, M5 | Requisitos documentados; implementação actual não revalidada | Auditar buckets, metadata, policies e rotas |
| M5-001 | M5 | Modelo unificado de pagamentos/canais/parciais | in_progress | M1, M2, M4 | Requisitos documentados na directiva mestra; schema/código actual não revalidado | Auditar tabelas, RPCs e APIs antes de migration |
| M5-002 | M5 | Integrações, webhook, HMAC, idempotência e reconciliação | not_started | M1, M2, M5-001 | Arquitectura descrita em `docs/INTEGRACAO-PLATAFORMAS-COBRANCAS-ONLINE-AT.md`; integração funcional não demonstrada | Auditar desenho e preparar sandbox |
| M6-001 | M6 | Suite E2E, segurança, observabilidade e release | not_started | M1–M5 | Não existe evidência actual de suite completa aprovada | Inventariar CI e testes e definir cobertura |
| M7-001 | M7 | Contratos API versionados e OpenAPI | in_progress | M1–M6 | Preparação arquitectural descrita; contratos actuais não revalidados | Auditar rotas e formalizar contratos |
| M7-002 | M7 | Aplicação mobile | deferred | M6 e aprovação AT | Adiamento explícito na directiva mestra | Não iniciar até autorização expressa e gates |

## Bloqueios e cautelas activos

1. Estado actual de Supabase e schema não foi revalidado nesta actualização documental.
2. Autorização AT e especificações oficiais devem ser confirmadas; não presumir disponibilidade.
3. Tenant implícito e funções privilegiadas são riscos históricos que exigem reauditoria.
4. E2E autenticado, isolamento multiempresa, concorrência, Storage e runtime não estão comprovados por este ledger.
5. Não criar utilizadores Auth artificiais nem emitir documentos fiscais reais de teste.
6. Nenhum deployment foi autorizado por esta actualização.

## Registo de alterações

| Data | Alteração | Commit | Resultado |
|---|---|---|---|
| 30/12/2026 | Estrutura final de governação, roadmap M1–M7, ledger e alinhamento do painel | Commits `772fbd9`, `8301dcc`, `503ce22`, `e17beb1`, `c7194fc` | Documentação verificada na branch; sem alteração funcional, migration ou deploy |

## Regra de actualização
Actualizar este ledger no mesmo bulk em que se executa trabalho. Guardar IDs estáveis; não apagar histórico. Ligar cada item a commit, migration, workflow/run, deployment ou evidência externa. Não mudar para `completed` por mera existência de código ou build.

## Actualização de âmbito — MVP com Website e WhatsApp (02/01/2027)

Decisão do responsável do produto: website/lojas online e WhatsApp Business integram obrigatoriamente a Fase 1 (MVP). A Fase 2 fica condicionada ao fecho do MVP e à aprovação/autorização AT aplicável.

| ID | Milestone | Trabalho / critério | Estado | Dependências | Evidência disponível | Próxima acção |
|---|---|---|---|---|---|---|
| M5-003 | M5 | Integração MVP de websites/lojas: API versionada, credencial por tenant, validação, mapeamento, rascunho, estado e retorno PDF/link | not_started | M1, M2, M4 | Requisito aprovado e arquitectura descrita no roadmap; implementação não verificada | Auditar rotas, schema e contratos; implementar em sandbox após auditoria |
| M5-004 | M5 | Integração MVP WhatsApp Business oficial: recepção de pedidos, recolha de dados, rascunho, revisão e envio de documento | not_started | M1, M2, M4, M5-003 | Requisito aprovado; integração funcional não demonstrada | Confirmar fornecedor/API oficial e requisitos de conta/webhooks; desenhar adapter seguro |
| M6-002 | M6 | E2E de website e WhatsApp, incluindo isolamento, duplicação, revisão, emissão autorizada e entrega segura de PDF | not_started | M5-003, M5-004, M2, M3, M4 | Sem evidência de execução | Acrescentar suite de integração e fixtures sintéticas |

**Fase 2 (deferred):** marketplaces multi-vendedor; conectores avançados de e-commerce; gateways/bancos/carteiras com liquidação automática; reconciliação avançada; automação de refunds/chargebacks/retenções digitais; expansão AT/SAF-T conforme especificações; aplicação mobile. A integração básica com website e WhatsApp não pode ser marcada como deferred.

**Limites de segurança e conformidade:** os canais externos criam pedidos/rascunhos no motor central; não executam cálculo fiscal ou numeração. Emissão automática fica desligada até validação legal/AT e autorização expressa. Não usar automação não oficial de WhatsApp Web.

Esta actualização altera o âmbito e a prioridade, não o estado de implementação nem as percentagens. Baseline global oficial permanece 47% até avaliação técnica baseada em evidências.