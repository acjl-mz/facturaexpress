# FacturaExpress — instruções de execução para agentes

Antes de qualquer alteração, ler integralmente:
1. `docs/FACTURAEXPRESS_MASTER_DIRECTIVE.md` (directiva vinculativa);
2. `docs/ROADMAP-E2E-MILESTONES.md` (estrutura e critérios E2E);
3. `docs/EXECUTION-LEDGER.md` (estado, dependências e evidências);
4. `docs/PAINEL-PROGRESSO-100.md` (pesos e progresso oficial);
5. documentação funcional, arquitectural e legal relevante ao trabalho.

## Regras obrigatórias
- Inspeccionar branch/HEAD, árvore, código, migrations, CI, testes, deployments e estado Supabase antes de intervir.
- Consultar o ledger e não repetir tarefas concluídas sem regressão demonstrada ou pedido expresso.
- Trabalhar em blocos funcionais E2E. Evitar alterações fragmentadas.
- Supabase é o único backend. Não introduzir base de dados, autenticação ou backend paralelo.
- Não duplicar regras fiscais ou de domínio no browser. O servidor/Supabase é a fonte de verdade.
- Tenant e papel são validados no servidor e por RLS; nunca confiar em tenant indicado apenas no payload.
- Não alterar documentos emitidos; rectificações/reversões seguem fluxo documental próprio e legalmente validado.
- Não assumir taxas, retenções, layouts, SAF-T ou regras da AT sem fonte e vigência confirmadas.
- Não guardar segredos, PIN, OTP, CVV ou tokens em logs/payloads. Não criar utilizadores Auth artificiais nem usar documentos/pagamentos reais em testes sem autorização.
- Separar implementado, testado, pendente, bloqueado e adiado. Build/deployment READY não prova E2E, isolamento ou autorização AT.
- Não aumentar percentagens sem evidência reproduzível.
- Não fazer deploy sem autorização explícita individual. Não fazer merge para main se puder disparar deploy não autorizado.
- Não iniciar app mobile antes dos gates definidos na directiva mestra.
- Não remover código/dados sem análise de impacto e migração.
- No fim de cada bulk, actualizar o ledger e, apenas se houver evidência, o painel. Apresentar progresso global e por milestone.

Em caso de conflito, prevalece a directiva mestra; depois o painel para ponderação e o roadmap para critérios funcionais.
