# FACTURAEXPRESS — DIRECTIVA MESTRA
**Versão:** 1.1 — 30/12/2026 | **Backend exclusivo:** Supabase.

## Prioridade
O foco activo é o ciclo completo de emissão de facturas em Moçambique e a integração de vendas/cobranças online. Receber, validar, emitir, reproduzir, arquivar e reconciliar documentos e pagamentos. Não desenvolver módulos autónomos sem dependência directa da facturação.

## Requisitos de pagamento
Em venda directa/pronto pagamento, o operador identifica obrigatoriamente o meio/canal efectivamente usado: carteira móvel, banco/transferência, numerário, cheque ou outro canal configurado.
- Carteira móvel: M-Pesa, e-Mola, mKesh ou provider configurado; guardar nome do provider e número de telefone ou código/número de agente/merchant, referência e ID transaccional quando disponíveis.
- Banco/transferência: banco, referência/ID, data, montante, conta de destino mascarada e comprovativo quando disponível.
- Numerário: montante, data/hora, caixa/operador recebedor.
- Cheque: banco, número, emitente/titular, data e estado de compensação. Cheque recebido não é automaticamente pagamento liquidado.
- Outros: lista configurável e campos mínimos definidos pelo tipo.

Guardar montante, moeda, data/hora, estado (pendente, confirmado, falhado, revertido, reembolsado, parcialmente reembolsado), referência, operador, origem (manual/API/importação) e ligação ao documento. Aceitar pagamentos parciais e vários canais numa factura. Factura e pagamento são entidades distintas; não confundir pagamento com recibo fiscal.

## Reconhecimento online
Para M-Pesa API e outras integrações móveis/bancárias, mapear automaticamente provider e método seleccionado para canal interno normalizado, preservando o valor original do provider. Capturar número/conta mascarada, titular/beneficiário se fornecido, código agente/merchant, referência, payment ID, estado, timestamp e montantes. Nunca inferir dados que o provider não enviou.
Para transferências iniciadas fora da API, aceitar canal declarado, referência e comprovativo anexado. O comprovativo é evidência, não confirmação de liquidação. Só marcar confirmado após confirmação fiável do provider ou validação/reconciliação autorizada.
Comprovativos no Supabase Storage privado, tenant-scoped, com MIME, tamanho, hash, autor e data; validar tipo/tamanho e impedir acesso cross-tenant. Não guardar PIN, OTP, CVV, tokens ou credenciais em payloads/logs. Evitar números completos de conta/cartão.

## Regras documentais e fiscais
Na factura de pronto pagamento, ligar pagamento e factura no fluxo transaccional quando legalmente adequado, preservando snapshot do canal e referências não secretas. Factura emitida é imutável. Refund, chargeback, reversão ou mudança de canal cria evento de reconciliação e documento legal aplicável, nunca reescreve a factura. Separar bruto, fees, retenções e líquido. O canal de pagamento não determina por si só IVA/IRPS/IRPC nem agente de retenção.

## Integrações e arquitectura
Credencial resolve tenant; payload não escolhe tenant. Scopes mínimos, HMAC, timestamp, anti-replay, idempotência, inbox/outbox, retries, dead-letter e auditoria. Web, conectores e futura app usam o mesmo motor central e APIs versionadas. Next.js/TypeScript web; Supabase único backend (PostgreSQL/Auth/RLS/Storage). Cálculo fiscal, autorização, numeração e transições no backend. Tenant explícito. Rever RLS, SECURITY DEFINER, search_path, grants e EXECUTE. Operações críticas transaccionais e idempotentes.

## AT e limites
Não declarar certificação/autorização sem decisão formal aplicável ao produtor, produto e versão. Comunicação/SAF-T, layouts, campos, canais e prazos só são oficiais após confirmação documental. Exportações preliminares não são submissões, protocolos, DUC ou comprovativos. Não inventar taxas/regras. Licença de software distinta do licenciamento de operadores digitais.

## Protocolo obrigatório
1. Ler integralmente esta directiva, AGENTS.md, roadmap, painel e ledger; reconsultar em cada novo pedido.
2. Antes de cada acção inspeccionar branch, HEAD, ficheiros, migrations, CI/testes, deployments/logs e Supabase relevante.
3. Consultar ledger antes de intervir; não repetir tarefa concluída sem regressão/insuficiência comprovada ou pedido expresso.
4. Agrupar trabalho coerente em bulk E2E; evitar micro-intervenções e fragmentação artificial.
5. Manter ledger único com ID, milestone, estado (not_started/in_progress/completed/blocked/deferred), dependências, evidência, commit/run/deployment e próxima acção.
6. Distinguir executado, pendente, bloqueado e adiado. Build READY não prova runtime, emissão, isolamento, pagamentos ou AT.
7. Não criar contas fictícias/utilizadores artificiais em Auth; não usar documentos fiscais/pagamentos reais em testes sem autorização. Não recolher credenciais, tokens, OTP ou PIN.
8. Não enviar relatórios intermédios; na conclusão informar resultado, evidências, bloqueios e percentagens.
9. Não pedir decisões já documentadas; perguntar apenas o que bloqueia.

## Deploy e progresso
Só propor deploy quando milestone aplicável estiver a 100%, salvo ordem expressa. Cada deploy exige autorização individual explícita. Uma autorização cobre um deploy e só é consumida quando READY; se falhar, pedir nova autorização antes de repetir, salvo autorização adicional. Commit, teste, aprovação de intervenção ou merge não autorizam deploy. Não alterar Vercel para bloquear auto-deploy; usar branch de trabalho quando main puder iniciar publicação não autorizada.
Apresentar global e cada milestone. Pesos do painel fixos, só mudam por decisão expressa. Percentagens medem funcionalidade validada, não volume de código. Regressões podem reduzir maturidade. Separar conclusão técnica, prontidão de produção e aprovação AT.

## Mobile
Não iniciar app mobile. Preparar contratos API versionados e domínio backend comum. App só começa após decisão expressa, produção validada e licença/autorização AT confirmada. Sem emissão offline/numeração local.

## Âmbito vinculativo do MVP — actualização de 02/01/2027

O MVP inclui obrigatoriamente integrações funcionais com websites/lojas online e WhatsApp Business. Estes canais não ficam adiados para a Fase 2.

### Website / loja online no MVP
- API versionada e credenciais por empresa para receber encomendas/vendas e pedidos de facturação.
- Validação do tenant pela credencial, validação de payload, assinatura quando aplicável, timestamp, anti-replay e idempotência.
- Mapeamento de cliente, artigos/serviços, linhas, quantidades, preços, descontos e dados fiscais.
- Criação de rascunho no motor central, consulta do estado e retorno seguro do resultado.
- Disponibilização de PDF/link seguro após emissão autorizada.

### WhatsApp Business no MVP
- Integração através da plataforma/API oficial WhatsApp Business; não usar automação não oficial baseada em WhatsApp Web.
- Recepção de pedidos de facturação e recolha guiada dos dados necessários.
- Identificação inequívoca da empresa/canal e encaminhamento para o respectivo tenant.
- Criação de rascunho no mesmo motor central, revisão/confirmacão humana antes da emissão e consulta do estado.
- Envio de PDF ou ligação segura após emissão autorizada, respeitando consentimento, templates e políticas do fornecedor.

### Limites do MVP nas integrações
- Website e WhatsApp alimentam o núcleo central; não implementam motores fiscais, séries ou numeração próprios.
- Emissão automática desencadeada por encomenda, mensagem ou evento de pagamento permanece desactivada até validação legal, autorização AT aplicável e aprovação expressa.
- Dados incompletos, identidade do vendedor ambígua ou classificação fiscal incerta ficam em revisão; não inventar dados.
- Marketplace multi-vendedor, conectores específicos de múltiplas plataformas, gateways/bancos com liquidação automática, reconciliação avançada, refunds/chargebacks automatizados e automação fiscal digital avançada ficam na Fase 2.

## Fase 2 — pós-fecho e aprovação AT
- Expansão de conectores de marketplaces e plataformas de e-commerce.
- Integrações avançadas com gateways, carteiras móveis e bancos; confirmação de liquidação e reconciliação automatizada.
- Automação avançada de reembolsos, chargebacks, retenções e operações digitais, segundo enquadramento confirmado.
- Comunicação AT/SAF-T adicional quando os esquemas e canais oficiais estiverem disponíveis.
- Aplicação mobile, apenas após produção validada, aprovação/autorização AT e decisão expressa.

Esta definição de MVP prevalece sobre descrições anteriores mais amplas que coloquem website ou WhatsApp exclusivamente na Fase 2.