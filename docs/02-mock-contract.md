# Contrato de Mock — IEX (V0 -> V1)

A codebase atual foi gerada como um mock visual pela v0 e atua como **contrato de produto, design e navegação** absoluto.
A implementação funcional da V1 deve entrar como uma camada **por trás do mock**, não como substituição.

## O Que Deve Ser Preservado
* **Layout Geral**: sidebar, topbar, navegação principal.
* **Componentes Chave**: wizard de proposta (`wizard-stepper.tsx`), cards de dashboard (`stat-card.tsx`), tabelas, drawers/modais (`proposal-drawer.tsx`), badges de status (`status-badge.tsx`), preview visual (`document-preview.tsx`).
* **Design System**: Visual sóbrio e executivo, paleta de cores OKLCH definida em `globals.css`, espaçamentos, tipografia, componentes shadcn/ui já usados.
* **Mocks Essenciais**: Tom consultivo do copiloto de IA (`ai-copilot-panel.tsx`), assinatura discreta “Powered by YRM Strategy Lab” na sidebar.

## O Que NÃO Fazer
* **Não recrie** a aplicação do zero nem remova telas/componentes visuais existentes sem justificativa.
* **Não altere** drasticamente o design, nem o transforme em algo "high tech".
* **Não substitua** o wizard por um formulário simples ou o documento de proposta por um card resumido.
* **Não apague** dados mockados úteis de `lib/mock-data.ts`; adapte-os ou faça merge.
* **Não implemente** backend real, autenticação real ou IA real nesta fase (V1 funcional focada em frontend).
* **Não quebre** rotas existentes nem troque nomes públicos de componentes.

## Regra de Compatibilidade de Componentes
Sempre que precisar adicionar funcionalidade, siga a hierarquia:
1. Reaproveitar componente existente.
2. Estender componente existente com props ou estado.
3. Criar hook ou utilitário separado.
4. Criar novo componente apenas se não houver equivalente no mock.
5. Refatorar visual somente quando houver bug, duplicação grave ou necessidade clara.

## Contrato de Rotas (Mapeamento V0)
As rotas requeridas já existem na codebase em português. A V1 usará estritamente estas rotas existentes para evitar duplicidade:

| Rota Conceitual | Rota Existente na Codebase |
| :--- | :--- |
| `/dashboard` | `/` (`app/page.tsx`) |
| `/proposals` | `/propostas` |
| `/proposals/new` | `/propostas/nova` |
| `/proposals/[id]` | Mapeado via Drawer em `/propostas` (ou criar se necessário tela dedicada) |
| `/clients` | `/clientes` |
| `/registries` | `/cadastros` |
| `/history` | `/historico` |
| `/knowledge-base` | `/base-de-conhecimento` |
| `/settings` | `/configuracoes` |
| `/logs` | `/logs` |

## Contrato do Wizard de Propostas
O wizard visual do mock é a jornada principal. As etapas devem ser preservadas, mesmo se operando com estado local/mockado na V1:
1. Cliente
2. Empreendimento
3. Disciplinas
4. Complexidade
5. Sugestão da IA
6. Ajustes e negociação
7. Condições comerciais
8. Revisão final
9. Documento
10. Envio

## Contrato Visual da Proposta
O preview gerado (`document-preview.tsx`) deve continuar parecendo uma proposta comercial imprimível e completa, respeitando: cabeçalho institucional, cliente, obra, quadro de área, disciplinas numeradas, escopo, valores detalhados, investimento total, entregáveis, forma de pagamento, prazo, validade, encargos e assinatura.

## Contrato do Copiloto (IA Mockada)
O copiloto deve ser **visualmente discreto** e atuar como um motor local de recomendações. Ele deve explicar sugestões, sinalizar confiança e incentivar revisões humanas, mas **nunca** deve parecer um chatbot genérico, alterar valores sozinho sem ação do usuário, ou dominar a interface visual.

## Contrato de Dados
O `lib/mock-data.ts` contém clientes, propostas, disciplinas e métricas ricas. Na V1 funcional, esses dados atuarão como `seed data`. A aplicação sempre deve abrir populada e convincente.

## Comportamento Esperado & Aceite
A pergunta principal durante a implementação é: **“Como torno esta tela funcional sem destruir a experiência visual já aprovada?”**
A V1 deve ser uma evolução funcional do mock, passando pela verificação de que nenhuma tela foi removida, a interface continua consistente e madura, e o visual original está preservado.

---

## Adendo (Fase 2 — 19/06/2026): divergências autorizadas

A Fase 2 conectou o mock a um backend Supabase real. Divergências do contrato original, aprovadas pelo usuário:

- **Autenticação real (nova tela `/login`)**: o mock não previa login. Foi adicionada tela de login + `middleware.ts` de proteção de rotas, e o topbar passou a exibir o usuário autenticado real (tabela `usuarios`) com ação de Sair.
  - *Por quê*: beta multiusuário e atribuição correta dos logs de auditoria.
  - *Impacto visual*: nenhuma tela existente removida; apenas a tela de login foi adicionada (estilo sóbrio, alinhado ao design system).
- **Unificação de preços**: o cadastro de disciplinas (em `/cadastros`) passou a ser a fonte única, incluindo o **valor mínimo**. O "Rate-Card" de `/configuracoes` foi substituído pelo editor de **fatores de complexidade**.
- **Etapa de complexidade opcional** no wizard (toggle "pular complexidade").
- **Backend real nesta fase**: a regra original "não implementar backend real na V1" foi superada por decisão do usuário ("ir até o fim; só a IA fica para depois"). A IA permanece fora de escopo.

O restante do contrato (layout, wizard, preview do documento, copiloto discreto, assinatura YRM) permanece preservado.

---

## Adendo (Padronização de propostas — 27/07/2026)

Divergência adicional autorizada:

- **Paginação adaptativa no documento**: foi removida a quebra de página fixa antes dos encargos.
  - *Por quê*: a regra fixa criava páginas vazias, títulos isolados e espaços excessivos em propostas curtas ou extensas.
  - *Substituição*: preview usa continuidade apenas em blocos pequenos e títulos; Word usa controles de continuidade por item; PDF calcula espaço e pagina cada serviço/lista conforme a altura disponível.
  - *Preservado*: layout institucional, hierarquia, paleta, conteúdo completo, rodapé YRM e jornada do wizard.
- **Identidade da versão**: o cabeçalho exibe o código-base e `Vn`; arquivos e assuntos de e-mail seguem a mesma identificação.
- **Fases novas**: as seleções ficam centralizadas em `Executivo` e `As built`. Valores legados continuam visíveis, mas precisam ser substituídos quando o cadastro/proposta voltar a ser editado.
- **Conclusão do convite e da redefinição de senha**: foram adicionadas as rotas técnicas `/auth/callback` e `/definir-senha`, inexistentes no mock.
  - *Por quê*: o link entregue pelo Supabase precisa estabelecer a sessão e permitir que o usuário defina sua senha, em vez de terminar no login sem concluir o acesso.
  - *Substituição*: callback validado para PKCE/OTP e tela dedicada, ambos alinhados ao design system; nenhuma rota visual do mock foi removida ou renomeada.
  - *Documentação impactada*: arquitetura, PRD, roadmap, roteiro de QA e checklist operacional de e-mail/acesso.

---

## Adendo (Fase 3 — Copiloto de precificação, 03/08/2026)

Divergências adicionais do Contrato do Copiloto, autorizadas por decorrerem diretamente do PRD 006:

- **Painel do copiloto** ganhou lista de sugestões por disciplina e bloco de perguntas.
  - *Por quê*: PRD 006 exige sugestão de valor unitário por disciplina e perguntas complementares quando falta informação — o painel de mensagens original não comportava isso.
  - *Substituição*: o painel continua discreto, sem chat, dentro da etapa Precificação; nada é aplicado automaticamente nos preços.
  - *Preservado*: tom consultivo, ausência de chatbot genérico, revisão humana obrigatória.
  - *Documentação impactada*: `docs/12-execution-roadmap.md`, este contrato.
- **Dashboard** ganhou o card "Aderência ao copiloto".
  - *Por quê*: PRD 16.4 define métricas da IA e a hipótese 3.4 condiciona automação futura à aderência medida.
  - *Substituição*: adição ao final da grade existente; nenhum card foi removido ou reposicionado.
  - *Documentação impactada*: `docs/12-execution-roadmap.md`.

## Divergência declarada — e-mail da proposta personalizável (23/09/2026)

- **Diverge:** o compositor de e-mail deixa de ter assunto/corpo fixos; Configurações ganha a aba "E-mail"; Meu perfil ganha a seção "Assinatura de e-mail".
- **Por quê:** o texto precisa ser da empresa, não do código, e o cliente precisa saber quem enviou e como responder.
- **Substitui por:** modelo padrão com variáveis `{{...}}` (`lib/email/modelo.ts`), assinatura por usuário em HTML montado ou imagem (`lib/email/assinatura.ts`), `Reply-To` com o e-mail de contato de quem envia.
- **Spec:** `docs/superpowers/specs/2026-09-23-email-proposta-personalizavel-design.md`.

---

## Adendo (Documento Modelo A v2 — 01/10/2026)

Divergência autorizada pelo Arthur, a pedido da IEX:

- **Layout do documento (PDF, prévia e Word)**: o documento sóbrio de cabeçalho
  institucional deu lugar ao "Modelo A v2", escolhido pela IEX entre três modelos
  apresentados.
  - *Por quê*: a proposta do produto previa um documento "dentro da identidade
    visual da IEX, com imagens de engenharia e elementos gráficos modernos".
  - *Substituição*: capa diagonal navy com faixa dourada; "Quem somos" com
    foto dos sócios, mapa, números de impacto e o texto institucional da IEX;
    metodologia (BIM, diferenciais, especialidades); apresentação, dados do
    empreendimento e escopo por disciplina com ícones; condições em cartões.
    Ordem e textos conforme a revisão da IEX de 01/10/2026.
    Paleta fixa da marca; conteúdo institucional fixo em
    `lib/document/layout-a.ts`.
  - *Preservado*: conteúdo completo do PRD 008 (cliente, obra, área,
    disciplinas, escopo, valores, total, premissas, exclusões, pagamento, prazo,
    validade, observações, assinatura), hierarquia, rodapé
    "Powered by YRM Strategy Lab", jornada do wizard e paginação adaptativa.
  - *Fora da prévia*: imagem da assinatura e dados bancários (a prévia não
    recebe os dados da empresa).
  - *Ajustes de implementação*: na capa do PDF, as colunas Cliente / Proposta /
    Emitida em têm 60 / 42 / 58,4 mm (no modelo, 63,2 / 48,6 / 48,6) para a
    data mais longa caber inteira; nomes longos quebram em até 3 linhas na capa
    e 2 na ficha, com "…" só no limite. Fotos em JPEG para o anexo do e-mail
    ficar abaixo de 1 MB.
  - *Documentação impactada*: este adendo, `docs/01-prd.md` (estrutura do
    documento), `docs/12-execution-roadmap.md`, spec e plano em
    `docs/superpowers/`.

## Adendo (Paginação das exportações — 26/11/2026)

- **Condições comerciais em PDF e Word** passam a continuar após o investimento
  total quando houver espaço, sem uma quebra de página obrigatória.
- **Escopo no PDF** usa o espaço restante da página para cada fatia, em vez de
  calcular sempre uma fatia para uma página vazia. O título acompanha o começo
  do escopo e as continuações identificam a disciplina sem repetir seu valor.
- **Condições no PDF** têm menos espaço entre cartões, listas e observações.
  O aceite fica na mesma página quando couber inteiro, com a tipografia e a
  área para assinatura preservadas.
- **Escopo e listas no Word** podem continuar entre páginas, mantendo o título
  junto ao primeiro item. Cartões pequenos, total e assinaturas continuam
  protegidos contra divisão.
- *Por quê:* a IEX relatou páginas quase inteiras em branco nas propostas
  exportadas.
- *Preservado:* Modelo A v2, capa, páginas institucionais, ordem, conteúdo,
  valores, versões e rodapés. A prévia React mantém a estrutura visual aprovada;
  sua paginação própria não foi alterada neste ciclo.
- *Documentação impactada:* este contrato e `docs/12-execution-roadmap.md`.

## Adendo (Disciplinas por tipo e modelos de proposta — 26/11/2026)

- **Cadastro de tipos de empreendimento** ganha uma ação para configurar as disciplinas padrão. A escolha do tipo ou de uma obra existente em uma proposta nova pré-seleciona as disciplinas ativas associadas. O usuário pode adicionar ou remover qualquer item. Trocar de tipo substitui as seleções automáticas anteriores e mantém as escolhas manuais. Rascunhos preservam sua seleção e propostas em edição partem dos itens já gravados.
- **Condições comerciais** aplica o modelo ao escolhê-lo. Os campos preenchidos, inclusive observações, ficam editáveis. A revisão final mostra as observações antes da geração. Selecionar “Sem modelo” mantém os valores já preenchidos.
- *Por quê:* a IEX precisava reduzir a seleção repetitiva de disciplinas e o seletor anterior mostrava o texto do modelo em uma prévia que exigia um segundo clique para aplicá-lo.
- *Documentação impactada:* este contrato, `docs/01-prd.md` e `docs/12-execution-roadmap.md`.

## Adendo (Painel Quem somos — 03/12/2026)

- A pedido da IEX, a prévia, o PDF e o Word exibem o mapa e os indicadores em
  duas colunas no painel institucional. A foto dos sócios e sua legenda saem
  do layout. Os parágrafos institucionais continuam abaixo do painel.
- Documentação atualizada em `docs/01-prd.md` e `docs/12-execution-roadmap.md`.
