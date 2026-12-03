# Roadmap de Execução — IEX

Fonte de verdade sobre o progresso de desenvolvimento do IEX.

---

## Estado Atual

- **Fase Atual**: Fase 3 — Inteligência Artificial (copiloto de precificação entregue no código; a tabela `sugestoes` já existia no banco e o código foi realinhado ao schema real; migration `0116` **aplicada e validada** (30/30) em 03/08/2026; verificação em navegador pendente)
- **Status**: Frontend conectado a um backend Supabase real. App protegido por login. Copiloto de precificação com sugestão por disciplina, perguntas, aprendizado com justificativas e métricas de aderência implementados, cobertos por testes unitários/lint/tsc/build, e com a migration `0116` aplicada e validada contra o schema real do banco — validação em navegador ainda não realizada neste ambiente.

---

## Descoberta importante (19/06/2026)

O projeto Supabase dedicado (`qkobmpdawjcbgumxzpzh`) **já continha um backend IEX completo**, construído em 15/06 (15 migrations versionadas em `_iex_migrations`): schema normalizado, seed (7 clientes, 8 propostas, 15 disciplinas, lookups, 5 usuários, 15 logs), views (`v_propostas`, `clientes_metricas`, `v_logs_uso`), RPCs (`fn_log_uso`, `fn_transicionar_status`) e RLS (`authenticated` full).

**Decisão**: adotar esse backend (não recriar). O trabalho desta fase foi **conectar o frontend mock a ele** + autenticação.

---

## Descoberta importante (03/08/2026) — `sugestoes` já existia

O plano do copiloto assumiu que `public.sugestoes` (PRD 14.2) **não existia** e a
migration `0116` a criava. Ela **já existia**, vinda daquele backend original de
15/06 — as migrations versionadas neste repo começam em `0105`; de `0001` a
`0104` foram aplicadas fora do repo e só constam em `_iex_migrations`.

**A armadilha**: `0116` usava `create table if not exists`. Aplicá-la seria um
**no-op silencioso** — a tabela ficaria com o schema original, a migração se
registraria como aplicada em `_iex_migrations` (dando a impressão de sucesso) e
todo INSERT de `registrarSugestoes` falharia por coluna inexistente. Como a
chamada é `.catch`-guardada na finalização (de propósito: auditoria não pode
derrubar a proposta), o erro não apareceria em lugar nenhum: zero linhas para
sempre e o card "Aderência ao copiloto" preso no estado vazio.

**Lição**: `create table if not exists` num banco que precede o versionamento não
é idempotência, é cegueira. Antes de escrever DDL aqui, conferir o schema real.

O código foi realinhado ao schema real (tabela com 0 linhas, nenhuma migração de
dados necessária). Nomes que mudaram: `fatores_considerados`→`fatores`,
`justificativa`→`explicacao`, `base_recente_qtd`→`base_recente`,
`base_antiga_qtd`→`base_antiga` (**contagem inteira**, não booleano — o booleano
"base antiga" agora é derivado: `base_recente === 0 && base_antiga > 0`);
`usuario_id` **não existe**; `disciplina_id` é **text** (ids como
`climatizacao-splits-vrf`), não uuid. Colunas do schema real que o plano ignorava
e que agora são preenchidas: `multiplicador`, `entrada` (snapshot do
`CopilotoInput`) e `modelo` (nome do modelo OpenAI, `null` na heurística).
A `0116` foi reescrita para apenas acrescentar o índice
`(proposta_id, disciplina_id)` e o guard de RLS.

---

## Roadmap

### Fase 1: Configuração & Alinhamento — ✅
- [x] Mock extraído, docs base, regras de agente, build validado.

### Fase 2: Integração e Persistência — ✅ (exceto IA)
- [x] Clientes Supabase (`@supabase/ssr`): browser, server, middleware.
- [x] **Autenticação real** (Supabase Auth) + tela `/login` + `middleware.ts` protegendo rotas. Logout no topbar com usuário real (`usuarios`).
- [x] Camada de dados `lib/db/*` (client-side, RLS + RPCs): `propostas`, `clientes`, `disciplinas`, `lookups`, `complexidade`, `config`, `logs`, `documentos`, `dashboard`, `usuarios`.
- [x] **Páginas conectadas ao banco**: dashboard (métricas/gráficos reais), propostas (lista + drawer com troca de status via `fn_transicionar_status`), nova proposta (wizard grava no banco; **etapa de complexidade opcional**; fatores vindos de `variaveis_complexidade`), clientes (CRUD + métricas via view), cadastros (disciplinas unificadas com **valor mínimo** + listas editáveis), configurações (empresa + precificação + **editor de fatores de complexidade**), logs (auditoria real), base de conhecimento (registro de documentos).
- [x] `lib/storage.ts` reduzido apenas ao rascunho do wizard (localStorage). Propostas persistem no Supabase.
- [ ] **Logins da equipe** (Ricardo, Patrícia, Eduardo, Camila): adiado — beta usa a conta do Arthur (já existe). Script `scripts/create-test-user.mjs` pronto para criar usuários via service role.
- [ ] Import de propostas antigas (tabela `historico_importado` existe): adiado.
- [ ] Envio de e-mail real / upload de arquivos (Storage): adiado (mantido print-to-PDF; registro de documentos persistido).

### Fase 3: Inteligência Artificial — (em andamento)
- [x] **Copiloto de precificação** (PRD 006): server action `lib/actions/copiloto.ts` (OpenAI; modelo via `OPENAI_MODEL`, default `gpt-4o-mini`) que busca propostas comparáveis (mesmo tipo, últimos 12 meses, status Aprovada/Enviada), monta o resumo de R$/m² e devolve mensagens + confiança + faixa sugerida. **Fallback heurístico determinístico** quando não há `OPENAI_API_KEY` ou em erro/parsing — espelha o `simulado` do e-mail. Lógica pura testável em `lib/copiloto/analise.ts` (vitest). UI: painel `ai-copilot-panel.tsx` na etapa **Precificação** do wizard (`app/propostas/nova/page.tsx`), com botão "Analisar com o copiloto". **Consultivo: não aplica valores** (rastreabilidade > automação). Auditoria via `fn_log_uso` ("Análise de precificação (IA)").
- [x] **Comparáveis em duas janelas**: a busca de propostas comparáveis passou a considerar 0–12 meses como prioridade e 12–36 meses como referência secundária, por proposta e por disciplina — quando a janela recente é insuficiente, a análise declara que está usando dados mais antigos.
- [x] **Sugestão por disciplina** (`sugerirPorDisciplina`): valor unitário por m² por disciplina, derivado da mediana histórica daquela disciplina. Sem histórico, não há sugestão — nunca um valor inventado.
- [x] **Perguntas complementares** (`montarPerguntas`): até 3 perguntas objetivas quando informação crítica está faltando (padrão, fase, complexidade pulada).
- [x] **Aprendizado com justificativas**: justificativas de ajustes anteriores para o mesmo tipo de empreendimento alimentam o prompt do modelo — apenas `disciplina_nome`, `variacao_pct` e `justificativa` (sem PII de cliente).
- [x] **Painel do copiloto** (`ai-copilot-panel.tsx`): agora renderiza a lista de sugestões por disciplina, o bloco de perguntas e o badge "Base com mais de 12 meses".
- [x] **Persistência de sugestões**: `lib/db/sugestoes.ts::registrarSugestoes` grava as sugestões na finalização da proposta (delete-then-insert escopado à proposta, chaveado por `disciplina_id`); uma falha na gravação da auditoria nunca quebra a finalização. Mapeamento para o schema real: `fatores` (jsonb), `entrada` (snapshot do `CopilotoInput`), `explicacao`, `multiplicador`, `base_recente`/`base_antiga` (contagens), `modelo`. Sem `usuario_id` — a coluna não existe na tabela.
- [x] **Métricas do copiloto**: `lib/copiloto/metricas.ts::computeMetricasIA` + `getMetricasIA` + `components/metricas-ia-card.tsx`, card "Aderência ao copiloto" adicionado ao final da grade do dashboard (`app/page.tsx`). Tolerância de aderência: uma alteração de valor dentro de 2% conta como "manteve a sugestão".
- [x] Migration `supabase/migrations/0116_sugestoes_ia.sql` — **não cria tabela nenhuma**: só acrescenta o índice `idx_sugestoes_proposta_disciplina` e o guard de RLS sobre a `public.sugestoes` já existente. **Aplicada e validada em 03/08/2026** — `node scripts/validate-migration-0116.mjs` retornou 30/30 checagens ok (colunas do schema real presentes, colunas antigas do plano ausentes como esperado, tipos, índice, RLS, policy, registro em `_iex_migrations`).
- [ ] Ingestão da base de conhecimento / RAG: **futuro**.

#### Divergências declaradas do mock contract (Fase 3)

- **Painel do copiloto** ganhou lista de sugestões por disciplina e bloco de perguntas.
  *Por quê:* PRD 006 exige sugestão de valor unitário por disciplina e perguntas complementares — o painel de mensagens não comporta isso.
  *O que substitui:* o painel continua discreto, sem chat, dentro da etapa Precificação; nada é aplicado automaticamente.
  *Docs atualizados:* `docs/02-mock-contract.md` (Contrato do Copiloto), este roadmap.
- **Dashboard** ganhou o card "Aderência ao copiloto".
  *Por quê:* PRD 16.4 define métricas da IA e a hipótese 3.4 condiciona automação futura à aderência medida.
  *O que substitui:* adição ao final da grade; nenhum card existente foi removido ou reposicionado.
  *Docs atualizados:* este roadmap.

#### Próxima ação (Fase 3 — copiloto avançado, entregue nesta rodada)

1. **Verificação em navegador pendente**: sugestão por disciplina, perguntas complementares, badge "Base com mais de 12 meses" (Task 6), persistência de sugestões na finalização (Task 7) e o card "Aderência ao copiloto" (Task 8) foram implementados e passam em lint/tsc/test/build, e a migration `0116` (índice) já está aplicada e validada no banco — mas o fluxo **não foi verificado visualmente nem ponta-a-ponta** neste ambiente (faltam credenciais de login no Supabase). Fazer login real, rodar o fluxo completo do wizard e conferir o dashboard antes de considerar a entrega fechada.
2. **Débito técnico conhecido**: `getMetricasIA` (`lib/db/sugestoes.ts`) lê as tabelas `sugestoes` e `proposta_itens` inteiras no cliente a cada carregamento do dashboard, sem `limit` nem janela de data. Um `.limit()` ingênuo enviesaria a métrica silenciosamente; o correto é agregação no servidor (view ou RPC). Registrado como pendência, não como feito.

---

## Validação (19/06/2026)
- `pnpm lint` ✅ (0 erros) · `pnpm build` ✅ (12 rotas) · `tsc --noEmit` ✅.
- Middleware: `/` e `/propostas` sem sessão → 307 `/login`; `/login` → 200.
- RLS: cliente anônimo lê 0 propostas.
- Camada de dados: 16/16 checagens OK (embeds de itens/eventos, `clientes_metricas`, `v_logs_uso`, lookups, disciplinas, variáveis, configs) — `node scripts/validate-db.mjs`.

## Próxima ação
1. Verificar o login pela UI: rodar `node scripts/create-test-user.mjs` (cria usuário de teste) e fazer login em `/login`.
2. Criar logins reais da equipe quando os e-mails forem definidos.
3. **Copiloto de precificação entregue** (validação estática: lint/tsc/build ✅). Falta a validação fim-a-fim na UI: definir `OPENAI_API_KEY` em `.env.local`, abrir `/propostas/nova` → etapa Precificação → "Analisar com o copiloto" (com e sem chave) e conferir o log "Análise de precificação (IA)" em `/logs`. **Rotacionar** a chave colada no chat após o beta.
4. Próximos passos de IA: ingestão da base de conhecimento / RAG e persistência em `sugestoes`.

## Decisões / notas
- Conexão direta ao banco para migrations/admin via session pooler (host `db.*` é IPv6-only). Ver `scripts/lib-db.mjs`.
- Segredos só em `.env.local` (gitignored). **Rotacionar** chaves coladas no chat após o beta.
- Aviso do Next 16: `middleware` deprecado em favor de `proxy` — funcional hoje; migrar `middleware.ts` → `proxy.ts` em follow-up.

---

## Ciclo 27/07/2026 — Padronização e versionamento de propostas

### Progresso

- [x] Migration `0115_padronizacao_propostas.sql` criada de forma idempotente.
- [x] Numeração futura `AAAAMMDD-NN` por RPC e contador diário transacional em `America/Fortaleza`.
- [x] Finalização transacional por RPC: proposta, itens e snapshot são atômicos; `V1` nasce na primeira finalização e cada edição cria a próxima `Vn`.
- [x] Snapshots novos incluem documento + identidade visual; snapshots legados têm fallback compatível.
- [x] Arquivos, cabeçalhos, histórico e e-mail identificam a versão sem alterar o código-base.
- [x] Conteúdo padrão, títulos e escopos das disciplinas atualizados somente para propostas futuras.
- [x] “Modelo padrão IEX” neutro e “Modelo Condomínio” opcional materializados na migration.
- [x] Fases novas limitadas a `Executivo` e `As built`, com tratamento explícito de valor legado.
- [x] Preview, PDF e Word migrados para paginação adaptativa; assinatura alterada para `Diretor Comercial`.
- [x] Cadastros expõem título comercial, escopo, apresentação e observações padrão.
- [x] Callback e definição de senha implementados; reenvio de convite agora entrega o link via Resend.
- [x] Correção “Aledri” → “Alderi” incluída sem reenviar convite.
- [x] Fallback de escopo legado materializado antes da revisão do catálogo, sem alterar snapshots/códigos emitidos.
- [x] Testes automatizados de identificação, snapshot e precificação: 49 testes verdes.
- [x] QA visual: curto, longo e 18 disciplinas em PDF/Word; preview validado em desktop e 390 px.

### Validação local

- `pnpm test` ✅ — 6 arquivos / 49 testes.
- Migration PostgreSQL ✅ — sintaxe, idempotência, escopo legado e finalização V1/V2 atômica.
- Concorrência PostgreSQL ✅ — 80 códigos únicos e 80 snapshots concorrentes, sem colisões.
- `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, `node scripts/validate-db.mjs` e `.agent/scripts/checklist.py` ✅.
- `pnpm exec tsc --noEmit` ✅.
- PDF: 1 / 3 / 3 páginas nos casos curto / longo / 18 disciplinas, inspecionadas em PNG.
- Word: 1 / 3 / 3 páginas nos mesmos casos, inspecionadas em PNG.
- Preview: sem overflow horizontal; 18 itens em ordem e assinatura integrada ao fluxo.

### Implantação remota (28/07/2026)

- [x] Supabase CLI autenticado e repositório vinculado ao projeto `qkobmpdawjcbgumxzpzh`.
- [x] Histórico padrão do CLI reconciliado com as migrations legadas `0105` e `0106`.
- [x] Migrations `0110`, `0112`, `0113`, `0114` e `0115` aplicadas no banco remoto e conferidas em `public._iex_migrations`.
- [x] `0112` corrigida para usar uma representação imutável de `data_criacao` na coluna gerada `import_key`.
- [x] `0115` compatibilizada com o schema legado, no qual `modelos_proposta.nome` não possui restrição única.
- [x] Schema cache validado pela chamada direta de `fn_finalizar_proposta_versionada`: a RPC foi encontrada e rejeitou corretamente a chamada sem sessão com `P0001`.
- [x] Colunas de versão/conteúdo e os modelos “Modelo padrão IEX” e “Modelo Condomínio” confirmados pela API remota.
- [ ] Configurar as credenciais SMTP do Titan conforme `docs/14-checklist-operacional-propostas.md`.

### Próxima ação

1. Fazer um smoke test autenticado de criação/edição de proposta na aplicação.
2. Executar os testes remotos de concorrência e os fluxos reais de e-mail/convite do roteiro de QA.
3. Obter o aceite manual da rodada de precificação.

### Envio de e-mail pelo SMTP Titan (22/09/2026)

- [x] Resend substituído por SMTP (nodemailer) em `lib/email/smtp.ts`, usado pelo envio de propostas (`lib/actions/email.ts`) e pelos links de acesso (`lib/auth/link-acesso.ts`).
- [x] Variáveis novas: `SMTP_HOST` (padrão `smtp.titan.email`), `SMTP_PORT` (padrão `465`), `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM`. `RESEND_API_KEY` deixou de existir.
- [x] Sem `SMTP_USER`/`SMTP_PASS`, propostas seguem como envio "simulado" e links de acesso retornam erro explícito — mesmo contrato de antes.
- [x] Textos de configuração em `components/email-composer.tsx` e `app/configuracoes/page.tsx` atualizados.
- Decisão: o Titan só aceita remetente igual à caixa autenticada; `EMAIL_FROM` deve usar o endereço de `SMTP_USER`.
- Docs impactados: `docs/14-checklist-operacional-propostas.md`, `.agent/ARCHITECTURE.md`, `.env.example`, `.env.local.example`.

**Próxima ação:** SMTP configurado no Easypanel (23/09/2026); falta um envio real de proposta, convite e redefinição de senha.

### E-mail da proposta personalizável (23/09/2026)

- [x] Modelo padrão (assunto + corpo) com variáveis em Configurações › E-mail (`components/config-email-modelo.tsx`, `lib/actions/email-modelo.ts`). Vazio = texto padrão anterior.
- [x] Assinatura por usuário em Meu perfil: personalizada (foto, nome, cargo, telefone, e-mail, logo/cor da empresa) ou em imagem PNG (aceita também JPG) ≤ 500 KB (`components/assinatura-email-form.tsx`, `lib/actions/assinatura.ts`).
- [x] Envio multipart texto + HTML, imagens inline (CID), `Reply-To` de quem envia (`lib/email/assinatura.ts`, `lib/email/contexto.ts`, `lib/email/smtp.ts`, `lib/actions/email.ts`).
- [x] Migração `0119_email_modelo_assinatura.sql` + `scripts/validate-migration-0119.mjs` — **aplicada e validada** (9/9) no banco remoto em 23/09/2026.
- Validação (23/09/2026): `pnpm test` 128/128 ✓, `pnpm exec tsc --noEmit` ✓, `pnpm build` ✓, `.agent/scripts/checklist.py` (Lint, Build/Type check) ✓. Sem verificação visual no navegador: as telas exigem login.
- Decisões: corpo sempre texto puro; cores oklch caem no navy padrão na assinatura (sem canvas no servidor); falha de imagem não bloqueia envio; `prepararEmailProposta(doc)` recebe o documento já carregado no cliente.
- Docs impactados: `docs/02-mock-contract.md`, `docs/14-checklist-operacional-propostas.md`.

**Próxima ação:** configurar o modelo e as assinaturas e fazer um envio real conferindo HTML no Gmail e no Outlook.

### Valores com centavos no documento (28/09/2026)

- [x] `brl()` (`lib/document/tipos.ts`) passa a formatar sempre com duas casas: "R$ 1.600,00", não "R$ 1.600". Pedido da IEX após uso em produção.
- [x] Prévia do documento (`components/document-preview.tsx`) usa o mesmo `brl()` do PDF/Word, no lugar de `formatBRL` — preview, PDF, Word e `valor_total` do e-mail não divergem mais.
- Painéis, listas e dashboard seguem sem centavos (`formatBRL`), por serem números de resumo.
- Validação: testes de `lib/document` e `lib/email` ✓, `tsc --noEmit` ✓. Sem verificação no navegador: as telas exigem login.

**Próxima ação:** IEX escolher entre os 3 modelos visuais de proposta em PDF para substituir o layout atual de `lib/document/pdf.ts`.

### Marca IEX Projetos no app (30/09/2026)

- [x] Barra lateral usa o logo completo "IEX PROJETOS" (`public/images/iex-projetos-logo-branco.svg`, vetor extraído do folder oficial da IEX) no lugar de `iex-logo-branco.png`, que foi removido. Pedido do Alderi: "PROJETOS" faz parte da marca.
- [x] Tela de login mostra o logo em azul da marca (`public/images/iex-projetos-logo-azul.svg`, #2D559B) no lugar do texto "IEX".
- Validação: `tsc --noEmit` ✓; login conferido no navegador (dev server); barra lateral conferida em mock com a cor real, pois exige login.

### Documento da proposta no layout Modelo A v2 (01/10/2026)

- [x] Módulo `lib/document/layout-a.ts`: paleta, conteúdo institucional fixo, regras de formatação e `paginar`.
- [x] Recursos estáticos em `public/documento` e `public/fonts` (Manrope, OFL), gerados por `scripts/documento/rasterizar.mjs`; middleware deixa de interceptar fontes.
- [x] PDF reescrito (`montarPdf`/`gerarPdf`, agora assíncrono), prévia em folhas A4 e Word em tabelas sombreadas, os três no mesmo layout.
- [x] Ordem das seções conforme a revisão da IEX de 01/10/2026: Capa → Quem somos (painel com foto, mapa e números + texto institucional da IEX) → Metodologia (Como trabalhamos, Nossas especialidades; "Etapas deste projeto" removido) → Apresentação + Dados do empreendimento + Escopo (o escopo continua na mesma página) + Investimento total → Condições.
- [x] PDF: o escopo é fatiado por orçamento de linhas de cada fatia, de modo que o título da seção nunca fique órfão; fatias de continuação mostram "<disciplina> (continuação)".
- [x] Prévia: CSS de impressão adaptado em `app/globals.css` (cada folha é uma página A4; `@page` A4 com margem 0).
- [x] Word: quebras de linha preservadas (dados bancários, apresentação, observações), ids de imagem únicos e capa legível mesmo sem a imagem de fundo.
- [x] Migração `supabase/migrations/0120_listas_incluso_iex.sql` + `scripts/validate-migration-0120.mjs` **aplicadas e validadas (2/2) no banco remoto em 02/10/2026** — o "Modelo padrão IEX" já está com as listas da IEX: troca o Incluso / Não incluso do "Modelo padrão IEX" pelas listas da IEX, somente se ainda forem iguais aos padrões da 0115.
- [x] **Status: Em elaboração → Aprovada liberado (04/11/2026).** Cliente MACSUELD MONTEIRO MATIAS não conseguia aprovar 2 propostas em "Em elaboração": `fn_transicionar_status` só aceitava Em elaboração → Enviada/Perdida e o drawer mostrava o erro genérico. Migration `supabase/migrations/0121_status_elaboracao_aprovada.sql` **aplicada e validada no banco remoto** (função com a nova regra + registro em `_iex_migrations`). No código: `lib/db/propostas.ts` repassa a mensagem real do banco no toast; `components/proposal-drawer.tsx` só oferece as transições válidas (`transicoesPermitidas`, espelho da função). Pendente: commit + Implantar no Easypanel para o drawer; a liberação no banco já vale. Próxima ação: pedir à IEX que aprove as 2 propostas pelo drawer.
- Validação (02/10/2026): `npx vitest run` 190/190 (16 arquivos) ✓, `tsc --noEmit` ✓, `pnpm build` ✓, `.agent/scripts/checklist.py` (Lint, Build / Type check) ✓ — o lint tem 1 aviso antigo em `scripts/validate-db.mjs`, fora desta mudança. PDF conferido no Chrome/poppler e no PDFKit (motor do iPhone); prévia conferida renderizada fora do app e na impressão em PDF; Word conferido só na estrutura (OOXML) e no Quick Look — **a renderização no Word de verdade ainda depende do Arthur**.
- Decisões: jsPDF no navegador (sem Chromium no Easypanel); conteúdo institucional fixo no código; paleta fixa (a cor primária de Configurações não afeta o documento); Quem somos do Word como tabela nativa.
- Docs impactados: `docs/02-mock-contract.md` (adendo), `docs/01-prd.md`, spec e plano em `docs/superpowers/`.

**Próxima ação:** deploy feito em 02/10/2026 (`a173c45`); a IEX validar um PDF e um Word reais gerados em produção; o Arthur conferir o Word no Word de verdade. Trocar os números institucionais exige editar `INSTITUCIONAL` em `layout-a.ts`.

### Pedidos recentes da IEX (26/11/2026)

- A IEX pediu correções para espaços em branco nas exportações, a pré-seleção
  de disciplinas por tipo de empreendimento e a inclusão das observações do
  modelo na proposta final.
- [x] PDF: condições comerciais deixam de abrir obrigatoriamente outra página.
- [x] PDF: fatias do escopo calculadas pelo espaço disponível após apresentação,
  ficha e disciplinas anteriores; continuações e valores preservados.
- [x] Word: mesma remoção da quebra antes das condições; escopos e listas
  podem continuar entre páginas, com o título acompanhado do primeiro item.
  Incluso/Não incluso usam uma linha de tabela por par de itens, evitando
  que a lista inteira seja carregada junto com o aceite para a próxima página.
- [x] Testes de regressão reproduziram os vazios antes da correção e passaram
  depois: começo das condições junto ao total, escopo longo junto à apresentação,
  itens sem perda/duplicação e continuidade de escopo/listas no Word.
- Decisões de paginação: preservar as páginas institucionais, a identidade do
  Modelo A v2, as versões gravadas e o paginador da prévia React.
- Arquivos impactados: `lib/document/pdf.ts`, `lib/document/word.ts`, seus testes,
  `docs/02-mock-contract.md` e este roadmap.
- [x] Em Cadastros › Tipos de empreendimento, configurar disciplinas padrão por
  tipo. Propostas novas pré-selecionam as disciplinas ativas, inclusive ao abrir
  a partir de uma obra cadastrada. Trocar de tipo mantém as escolhas manuais.
- [x] Escolher o modelo em Condições comerciais aplica seus campos ao formulário.
  A revisão mostra as observações e a finalização preserva o texto no snapshot.
- Arquivos dos dois pedidos dos vídeos: `app/cadastros/page.tsx`,
  `app/propostas/nova/page.tsx`, `lib/db/lookups.ts`, `lib/db/types.ts`,
  `lib/propostas/disciplinas-padrao.ts` e seu teste, migration `0122`, PRD e contrato.
- Validação: `pnpm test` ✅ (18 arquivos / 218 testes), `pnpm exec tsc --noEmit`
  ✅, `.agent/scripts/checklist.py` ✅ (lint e build). Lint mantém apenas o aviso
  anterior em `scripts/validate-db.mjs:42`; build mantém o aviso anterior de
  depreciação do middleware.
- QA visual: PDF via Poppler e Word via `render_docx.py`/LibreOffice, com amostras
  curtas, longas e de 18 disciplinas. Na amostra longa, PDF reduzido de 7 para
  6 páginas; conteúdo e continuidade conferidos. LibreOffice substitui Manrope
  quando ela não está instalada; conferência no Microsoft Word ainda depende
  do ambiente do cliente.
- QA em navegador com API de teste: salvou os padrões de Loteamento, abriu uma
  obra existente, removeu e acrescentou disciplinas, aplicou o modelo e conferiu
  as observações na revisão, na prévia finalizada e na chamada da RPC.
- PostgreSQL local: `0122` aplicada duas vezes com sucesso, preservou associações
  gravadas e a política RLS do cenário de teste.
- Supabase de produção: `0122` aplicada e registrada em `public._iex_migrations`
  em 26/11/2026. A coluna `text[]` tem padrão vazio e a tabela mantém RLS. Os 14
  tipos foram preservados e a gravação com o papel `authenticated` foi validada
  em uma transação revertida ao final.
- [x] Primeira implantação pelo Easypanel em 26/11/2026 (`5312107`). Em
  produção, cadastro temporário confirmou a gravação e a pré-seleção de duas
  disciplinas, a edição manual da seleção e a aplicação imediata do modelo
  com observações na revisão. Cadastro e rascunho de teste foram removidos.
- [x] PDF e Word exportados em produção a partir da mesma revisão gravada
  antes e depois da primeira implantação. O Word renderizou em cinco páginas
  no LibreOffice. No PDF, as condições passaram a ocupar a página do total,
  mas o aceite ainda ocupava sozinho a última página nesse caso.
- [x] Ajuste complementar no PDF reduz o espaço entre blocos comerciais e
  permite encaixar o aceite junto às observações. Com o mesmo snapshot, a
  exportação local caiu de seis para cinco páginas. O caso tem regressão em
  `lib/document/pdf.test.ts` e regra registrada em `docs/02-mock-contract.md`.
  Após esse ajuste, 219 testes, TypeScript, lint e build passaram.
- [x] Implantação final concluída no Easypanel em 26/11/2026 (`feb6a7d`). A
  mesma revisão, reexportada em produção, gerou PDF de cinco páginas, com
  condições comerciais, observações e aceite na página final. O Word foi
  reexportado e manteve o conteúdo validado na renderização anterior.

**Disciplinas padrão:** a equipe da IEX pode configurar o próprio catálogo em
Cadastros › Tipos de empreendimento.

### Painel Quem somos sem foto dos sócios (03/12/2026)

- [x] Prévia, PDF e Word mostram o mapa e os indicadores em duas colunas, com
  os parágrafos institucionais abaixo. A foto dos sócios e sua legenda foram
  retiradas do painel e a imagem saiu dos recursos usados nas exportações.
- Arquivos impactados: `components/document-preview.tsx`, `lib/document/`
  (PDF, Word, recursos e conteúdo institucional), testes dos três formatos,
  `scripts/documento/rasterizar.mjs`, contrato do mock e PRD.
- O ajuste vale para toda geração de documento, inclusive reexportações de
  versões existentes. O conteúdo gravado e a numeração da proposta são
  preservados.
- Validação local: 220 testes, TypeScript, lint e build passaram. Prévia
  conferida no navegador com uma proposta de teste. PDF e Word renderizados e
  conferidos visualmente na página “Quem somos”.
- [x] Easypanel publicou `9f98afa` em 03/12/2026. A reexportação de uma proposta
  existente em produção confirmou a remoção da foto e a presença do mapa, dos
  indicadores e do texto institucional no PDF e no Word. Ambos abriram com
  cinco páginas na renderização usada para conferência.
