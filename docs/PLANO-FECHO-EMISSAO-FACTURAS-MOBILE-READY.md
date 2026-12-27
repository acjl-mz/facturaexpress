# Plano de fecho do FacturaExpress — emissão de facturas

**Data de definição:** 27 de Dezembro de 2026  
**Branch:** `main`  
**Prioridade exclusiva da fase actual:** processo de emissão de facturas  
**Backend:** Supabase  
**Interface actual:** Web  
**Interface futura:** Mobile, apenas depois de produção e licença/autorização AT validadas.

## 1. Decisão de âmbito

Até ao fecho e validação da produção e da licença/autorização aplicável da AT, o desenvolvimento activo fica limitado ao processo de facturação. Não iniciar módulos autónomos de gestão, análise, CRM, contabilidade geral, inventário, tesouraria ou administração que não sejam indispensáveis para preparar, validar, emitir, reproduzir ou controlar uma factura.

As capacidades já existentes de clientes, artigos, empresa, utilizadores, séries, perfil fiscal, pagamentos e templates só serão mantidas/evoluídas na medida em que sejam dependências directas da emissão e do ciclo de vida documental.

Não remover funcionalidades existentes sem avaliar dados, dependências, migrações e regressões. A redução de âmbito é uma regra de prioridade de desenvolvimento, não uma autorização para apagar dados ou código indiscriminadamente.

## 2. Fluxo de negócio que define o produto

1. Preparar factura: seleccionar cliente, artigos/serviços, quantidades, preços, descontos e condições.
2. Validar: emitente, adquirente, regime fiscal, classificação de cada linha, regras e vigência tributária, aritmética, totais, campos obrigatórios e série.
3. Guardar rascunho: edição, reabertura, recuperação e idempotência.
4. Autorizar emissão: validar autorização AT aplicável à empresa/produtor/produto/versão, série, exercício, permissões e estado.
5. Emitir: operação transaccional única que valida novamente, reserva numeração, fixa snapshot, muda estado e regista evento/auditoria.
6. Reproduzir: gerar PDF/impressão com base no snapshot imutável, guardar artefacto e permitir reimpressão fiel.
7. Acompanhar: consultar estado, pagamentos associados, saldo e histórico; rectificar/anular apenas através dos procedimentos legais aplicáveis.

## 3. Milestones de desenvolvimento

### E1 — Núcleo de preparação e rascunhos
- Criar, editar, reabrir e recuperar rascunhos.
- Persistir emitente, adquirente, linhas, unidades, quantidades, preços, descontos, datas, observações e template.
- Fazer todos os cálculos definitivos no servidor/Supabase; o browser mostra apenas prévia.
- Validar limites, arredondamentos, valores negativos, precisão decimal, linhas vazias e datas.
- Garantir idempotência da criação e evitar duplicados por repetição/rede instável.
- Garantir que o rascunho só pode ser alterado enquanto estiver em estado permitido.
- Testes: criação, edição, reabertura, perda de rede, duplo clique, payload malformado e cliente/artigo de outro tenant.

### E2 — Motor de emissão e numeração
- Corrigir a selecção de tenant na sessão e nas funções transaccionais. A sessão actual em `lib/auth.ts` escolhe a primeira associação activa; a emissão não pode depender dessa escolha implícita.
- Definir uma fonte única e explícita de tenant activo, validada contra a associação do utilizador. A API e a RPC devem verificar o mesmo tenant.
- Rever todas as funções `SECURITY DEFINER` envolvidas, privilégios EXECUTE, validação de actor, role e tenant.
- Validar autorização AT, referência, âmbito e versão exacta; ausência, suspensão, expiração ou divergência devem bloquear emissão.
- Validar série activa, exercício, tipo documental, sequência, concorrência e regras de contingência.
- Executar emissão atómica: número, snapshot, estado e evento na mesma transacção.
- Repetição da mesma operação não pode gerar segunda factura nem consumir novo número.
- Não emitir documentos fiscais reais de teste sem autorização aplicável. Usar fixtures/testes isolados que não produzam documentos válidos.

### E3 — Documento emitido, integridade e reprodução
- Snapshot completo e imutável do emitente, adquirente, linhas, impostos, retenções, totais, série, número, versão e metadados obrigatórios.
- Impedir edição/eliminação de documentos emitidos; alterações posteriores apenas por documento/fluxo legal próprio.
- Gerar PDF a partir do snapshot, não dos cadastros actuais.
- Arquivar PDF no Supabase Storage privado, com tenant/documento, metadados, hash SHA-256, versão do renderer e data de geração.
- Reimpressão reproduz o documento original; qualquer cópia/segunda via deve ser identificada conforme regra oficial confirmada.
- Templates por organização não podem ocultar ou alterar campos/menções legalmente obrigatórios.
- Testes A4, impressão térmica se legalmente aceite, páginas longas, caracteres, totais, hash e reprodução.

### E4 — Tipos documentais e ciclo de vida
- FT e FR: validar modelos, campos, emissão e estados.
- NC/ND: só habilitar emissão após confirmar regras, vínculo ao original, limites, valores e modelos legais.
- PF/proforma: manter claramente não fiscal e não confundir com factura.
- Anulação: motivo, papel autorizado, restrições por pagamentos/rectificações, preservação do original e auditoria.
- Pagamentos: distinguir comprovativo interno de recibo fiscal; permitir apenas operações que não alterem retroactivamente a factura emitida.
- Testes de transições válidas/ inválidas, concorrência e tentativas directas à API/RPC.

### E5 — Conformidade fiscal e AT aplicada à emissão
- Matriz de regras por regime, natureza da operação, código fiscal, taxa, base, arredondamento e vigência legal.
- Separação IVA/ISPC e bloqueio de combinações incompatíveis.
- Regras de retenção apenas quando o enquadramento e a operação as exigirem.
- Layouts, menções, modelos, comunicação mensal e SAF-T (Moz) só podem ser implementados como oficiais após obtenção e registo das especificações emitidas/confirmadas pela AT.
- Criar conjunto de casos de teste fiscais com fontes legais e resultados esperados.
- Preparar dossier do produtor, produto, versão/build/hash, arquitectura, manual, modelos, segurança e evidências.
- A aprovação formal da AT é uma dependência externa: não simular autorização, protocolo, assinatura ou certificação.

### E6 — Testes integrados e fecho da produção
- Testes E2E autenticados: preparar → validar → guardar → reabrir → autorizar → emitir → PDF → arquivo → reimprimir.
- Testes de dois utilizadores/duas empresas, papéis, tenant errado, IDs forjados, RPC directa e RLS.
- Testes de numeração concorrente, idempotência, timeout, retry e falha parcial.
- Testes de integridade do snapshot, PDF e hash.
- Build, lint, typecheck, testes automatizados e observação runtime.
- Publicar apenas quando o gate de release estiver a 100%, sem falhas críticas abertas.
- Fecho técnico e autorização AT são gates distintos; a produção fiscal só é considerada pronta após ambos.

## 4. Arquitectura preparada para a futura aplicação mobile

A aplicação mobile não será iniciada nesta fase. A arquitectura deve, contudo, evitar dependência da interface web.

### Regras arquitecturais desde já
- O núcleo de negócio vive no backend/Supabase e em funções de domínio independentes de React/Next.js.
- A interface web e a futura app mobile consomem os mesmos endpoints versionados: `/api/v1/...` (ou uma camada de API equivalente com versão explícita).
- Nenhuma regra fiscal, cálculo final, autorização, sequência ou transição de estado pode existir apenas no browser.
- Contratos de request/response validados e documentados; erros estáveis com códigos, não dependentes de texto de UI.
- Identidade autenticada e tenant activo são explícitos, verificados no servidor e nunca confiados a um tenant enviado pelo cliente sem validação de membership.
- Idempotency-Key para operações de criação/emissão/pagamento; a mesma chave e payload não podem duplicar efeitos.
- Upload/download de documentos usa URLs assinadas de curta duração e políticas de tenant; não expor buckets privados.
- A API deve suportar clientes móveis com rede intermitente: retries idempotentes, estado recuperável e consultas de operação. Não permitir emissão offline nem numeração local antes de haver desenho e aprovação específicos.
- Não criar uma segunda implementação fiscal no mobile; a app será apenas cliente do mesmo motor.
- Documentar OpenAPI/contratos e manter testes de contrato que possam ser usados pela web e mobile.

### Não iniciar agora
- Aplicação nativa, React Native/Expo ou Flutter.
- Sincronização offline de facturas emitidas.
- Armazenamento local de credenciais/documentos fiscais.
- Notificações push ou publicação em lojas.

A decisão de iniciar mobile será tomada pelo responsável do produto depois de produção validada e licença/autorização AT confirmada.

## 5. Critérios de aceitação para cada emissão

Uma factura só pode ser considerada emitida quando:
- utilizador autenticado e autorizado;
- empresa/tenant activo confirmado no servidor e na RPC;
- perfil fiscal confirmado e compatível;
- autorização AT aplicável à versão e âmbito confirmada;
- cliente/adquirente e emitente com campos obrigatórios;
- cada linha e classificação fiscal válidas;
- totais recalculados no servidor;
- série activa e sequência reservada atomicamente;
- snapshot imutável gravado;
- evento de auditoria registado;
- PDF final gerado e arquivado com hash, segundo as regras oficiais aplicáveis.

Se qualquer condição crítica falhar, a operação deve falhar integralmente, sem número consumido nem documento parcialmente emitido.

## 6. Situação inicial observada nesta definição

- Versão do pacote: `0.1.0`.
- Produção Vercel: o deployment `dpl_DvAHg4LjvKiQVDtooTHWCNVw3Sdh` associado ao commit `a1cd6bb4adde6fa469213a3bb1556202a62da90e` foi observado em estado `READY`.
- A rota de rascunhos tem POST e PATCH; a edição chama a API e a RPC `update_fiscal_document_draft`.
- A rota de emissão chama `issue_fiscal_document` e envia a versão de `package.json`.
- A sessão em `lib/auth.ts` selecciona a primeira associação activa do utilizador; não existe nesta implementação evidência de selecção explícita de tenant. É bloqueador prioritário antes de validar emissão multiempresa.
- A função de emissão previamente inspeccionada seleccionava a primeira associação do utilizador e tem `SECURITY DEFINER`; é necessário reauditar a definição actual e corrigir o contexto transaccional.
- A tabela `tenant_fiscal_authorizations` tinha 0 registos na última consulta disponível. Emissão fiscal permanece bloqueada sem autorização válida.
- Não foi demonstrado E2E autenticado de emissão, PDF e arquivo.
- A API de rascunhos e a UI exibem pré-cálculos no browser, mas o servidor/Supabase deve permanecer fonte única dos valores finais.
- A ligação do template ao rascunho é feita numa operação posterior à criação; deve ser tornada atómica ou recuperável sem estado parcial.
- A geração de PDF observada é via impressão do browser; não foi demonstrado arquivo de PDF final imutável no Storage.

## 7. Ordem de execução imediata

1. Reauditar e corrigir tenant activo em sessão, APIs e RPC de emissão.
2. Rever e testar função transaccional de emissão, autorização, numeração e idempotência.
3. Completar a preparação/edição de rascunhos e eliminar operações parcialmente gravadas.
4. Fechar snapshot imutável, PDF e arquivo privado.
5. Validar FT/FR e depois NC/ND, sem habilitar tipos sem confirmação legal.
6. Executar testes E2E e de isolamento multiempresa.
7. Consolidar documentação técnica e evidências para AT.

## 8. Definição de concluído

Não considerar um milestone concluído apenas por build READY. Cada fluxo exige código na `main`, migrações aplicadas, testes executados, evidência observável, logs limpos de falhas críticas e confirmação de comportamento em produção/teste isolado.

**Estado nesta data:** foco de produto definido; execução técnica em curso. Autorização AT não comprovada. Mobile adiado até ao gate indicado pelo responsável do produto.
