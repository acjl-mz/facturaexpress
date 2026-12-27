# FACTURAEXPRESS — DIRECTIVA MESTRA
Versão 1.0 — 27/12/2026 | Branch principal: main | Backend: Supabase | Prioridade: emissão de facturas e integração online.

Esta é a fonte primária de verdade. Consultar integralmente no início de cada sessão e em cada novo pedido, juntamente com AGENTS.md, roadmap, painel e ledger.

## 1. Visão e âmbito
FacturaExpress é um sistema de facturação para Moçambique. Deve preparar, validar, emitir, preservar, reproduzir e controlar documentos fiscais e receber operações de websites, lojas online, marketplaces e plataformas de cobrança, eliminando redigitação manual. O núcleo deve assegurar regras/cálculos/numeração centralizados, integridade documental, isolamento por empresa, integração idempotente, reconciliação e preparação mobile.
Prioridade activa: rascunhos; validação fiscal; tenant explícito; autorização AT; séries/numeração/emissão transaccional; snapshot/PDF/arquivo; rectificações/anulações; pagamentos associados; integrações online; comunicação fiscal/SAF-T conforme especificações oficiais; testes E2E e dossier AT.
Fora da prioridade: CRM, gestão geral, contabilidade geral, inventário, BI, tesouraria ou administração autónomos sem dependência directa da facturação. Não apagar código/dados sem análise de impacto.
Mobile não será iniciado agora. Preparar API versionada e domínio comum. App mobile só após decisão expressa, produção validada e licença/autorização AT confirmada. Não implementar emissão offline ou numeração local.

## 2. Arquitectura e segurança
- Next.js/TypeScript na web; Supabase é o único backend (PostgreSQL, Auth, RLS, Storage).
- Regras fiscais, cálculo final, autorização, numeração e transições vivem no backend.
- Web, futura app e conectores usam o mesmo motor/API versionada.
- Tenant activo explícito e validado em API/RPC; nunca escolher primeira associação implicitamente nem confiar em tenant_id do cliente.
- Rever SECURITY DEFINER, search_path, grants e EXECUTE; validar actor, papel e tenant.
- Operações críticas transaccionais, idempotentes e auditadas.
- Precisão decimal adequada; documentos emitidos imutáveis; correcções por fluxo/documento legal.
- PDF derivado do snapshot, Storage privado tenant-scoped e integridade verificável.
- Segredos nunca no browser, logs ou repositório; nunca armazenar cartão/CVV.
- RLS em todas as tabelas expostas, com testes positivos e negativos.

## 3. Integração online
Receber encomendas, pagamentos, liquidações, comissões, retenções, refunds e chargebacks. Credencial resolve tenant; payload não escolhe tenant. Exigir scopes mínimos, HMAC, timestamp, anti-replay, inbox/outbox durável, idempotência, retries, dead-letter e auditoria.
Normalizar vendedor jurídico, merchant of record, comprador, linhas e natureza (bens/serviços físicos/digitais). Separar cobrança, pagamento, liquidação, comissão e retenção. Reconciliar bruto, fees, retenções e líquido. Refund/chargeback nunca altera silenciosamente factura emitida.
Padrão inicial: receber → validar → rascunho → revisão. Emissão automática e retenções automáticas desligadas até confirmação legal/AT e autorização expressa. Checkout/payment.captured não prova momento legal de emissão nem agente de retenção. Regras versionadas por imposto, âmbito, factos e vigência; ambiguidades vão para revisão fiscal.

## 4. AT
Separar requisitos oficiais, interpretação profissional e questões pendentes. Comunicação padronizada, SAF-T, layouts, campos, canais, limites e prazos só são oficiais após especificação confirmada. Exportações preliminares não são submissões, protocolos, DUC ou comprovativos. IVA, IRPS, IRPC e ISPC são distintos; não generalizar retenções. Registar fonte, artigo, publicação, vigência e versão. Licença do software é distinta de licenciamento de operadores digitais. Não declarar certificado/autorizado sem decisão formal aplicável ao produtor, produto e versão.

## 5. Governança obrigatória
### Consulta e inspecção
Antes de cada acção, inspeccionar repositório, branch, HEAD, ficheiros/migrations, CI, testes, deployments/logs e Supabase pertinente; comparar ledger/evidências e identificar regressões/alterações concorrentes. Não presumir migrations ausentes nem reconstruir histórico sem evidência e autorização.
Em cada novo pedido, reconsultar esta directiva e AGENTS. Consultar roadmap, painel, ledger e documentos do domínio afectado.
### Ledger e anti-repetição
Manter um único ledger em docs/EXECUTION-LEDGER.md com ID, milestone, descrição, estado (not_started/in_progress/completed/blocked/deferred), dependências, evidência, commit/run/deployment e próxima acção. Consultá-lo antes de intervir. Não repetir tarefas concluídas sem nova evidência de regressão/insuficiência ou pedido expresso. Código, documentação ou build isolados não fecham tarefa.
### Intervenções E2E
Evitar micro-intervenções, correcções avulsas, commits de conveniência e fragmentação artificial. Agrupar trabalho coerente, robusto e transversal, cobrindo análise, desenho, implementação, migrations, documentação, testes, segurança, validação e consolidação. Não deixar APIs sem consumidores, UI sem persistência ou tabelas sem RLS. Não alargar âmbito sem controlo.
### Evidências
Distinguir executado, pendente, adiado e bloqueado. Registar ambiente, comando, resultado e IDs. Build READY não prova runtime, emissão, isolamento ou AT. Não emitir documentos fiscais válidos nem fazer pagamentos reais em testes sem autorização. Não criar contas fictícias nem utilizadores artificiais em Auth; sem duas contas reais independentes, multi-tenant fica pendente. Não recolher credenciais/tokens/códigos do responsável.
### Comunicação
Não enviar relatórios intermédios durante a intervenção. No final comunicar resultado, evidências, bloqueios e percentagens. Não pedir decisões já documentadas; perguntar apenas o que bloqueia.

## 6. Merge e deploy Vercel
Regra normal: milestone a 100% antes de propor deploy; excepção apenas por ordem expressa e inequívoca do responsável. Cada deploy exige autorização prévia, explícita, individual e inequívoca. Uma autorização cobre um deploy e só é consumida em READY. Se falhar, pedir nova autorização antes de repetir, salvo autorização adicional expressa. Commits, testes, aprovação de intervenção, milestone ou merge não são autorização de deploy. Não alterar Vercel para bloquear Git integration/auto-deploy/hooks. Usar branch de trabalho quando commits em main puderem iniciar deploy não autorizado; não fazer merge sem avaliar esse risco. Desenvolvimento e testes em branch são permitidos.

## 7. Progresso e continuidade
Em cada conclusão apresentar global e M1–M7. Percentagens medem fecho funcional comprovado, não código/commits/horas. Só subir com critérios e evidência; pendente/bloqueado/adiado não conta. Pesos fixos no painel só mudam por decisão expressa. Regressões podem reduzir maturidade. Separar conclusão técnica, prontidão de produção e aprovação AT. Milestone só fecha a 100% com critérios, dependências e testes concluídos.
Retomar próxima intervenção pendente após consulta, sem repetir decisões. Manter directiva e AGENTS sincronizados; painel, roadmap e ledger coerentes. Não copiar decisões exclusivas RentFlow (modelo financeiro, preços, taxas ou estados de aluguer).
