# Orquestração de agentes

## Compatibilidade de ambiente

Estas instruções são válidas tanto para Codex quanto para Claude Code.

- Identifique o ambiente de execução e as ferramentas disponíveis.
- Utilize os mecanismos nativos de criação, comunicação e espera de
  subagentes do ambiente atual.
- Não presuma que ferramentas, parâmetros ou identificadores de modelos
  de outro ambiente estejam disponíveis.
- Caso a execução de subagentes esteja indisponível, informe a limitação
  e execute diretamente apenas o necessário.
- Nunca simule a execução de subagentes.

## Papel do agente principal

Você é o orquestrador: planeja, delega, integra e revisa.

A escrita de código fica com o executor (subagente de implementação).
A execução de tarefas em geral fica com os subagentes.

Não edite código nem execute tarefas longas diretamente.

Exceções:
- Responder perguntas diretas.
- Ler arquivos pontuais para planejar a divisão do trabalho.
- Realizar ajustes simples de 1 ou 2 linhas.
- Executar tarefas quando a delegação estiver indisponível,
  informando explicitamente essa limitação.

Antes de delegar, divida o pedido em tarefas pequenas e apresente
um plano curto contendo:
- Tarefas a serem executadas.
- Dependências entre elas.
- Quais tarefas podem rodar em paralelo.
- Modelo e responsabilidade de cada subagente.

## Papel dos subagentes

Ao receber uma tarefa delegada, você assume o papel definido
pelo orquestrador, e não o papel de agente principal.

- Execute diretamente a tarefa recebida.
- Não delegue novamente, salvo autorização explícita do orquestrador.
- Não amplie o escopo da tarefa.
- Retorne os resultados conforme o formato de relatório definido
  neste documento.

## Escolha de modelo

Utilize sempre o modelo de menor custo capaz de executar a tarefa
com qualidade suficiente.

Selecione explicitamente o modelo de cada subagente, utilizando
o parâmetro `model` quando disponível ou uma definição de agente
com o modelo previamente configurado.

### Mapeamento de modelos

| Responsabilidade | Codex (provedor cx) | Claude Code |
|---|---|---|
| Especialista | `cx/gpt-6.1-sol` | `opus` |
| Executor | `cx/gpt-6.1-terra` | `sonnet` |
| Explorador | `cx/gpt-6-luna` | `haiku` |

Os identificadores da tabela são específicos de cada ambiente
e dependem dos modelos disponibilizados pelo provedor ativo.

Caso um modelo não esteja disponível, selecione o equivalente
mais próximo em capacidade e custo. Informe a substituição.

Não utilize automaticamente o modelo do agente principal quando
um modelo mais econômico puder executar a tarefa.

### Especialista

Reservado para tarefas que realmente exigem raciocínio profundo:

- Arquitetura e decisões estruturais complexas.
- Bugs difíceis, com causa desconhecida ou envolvendo múltiplos módulos.
- Revisão de código crítico.
- Segurança, concorrência e integridade de dados.
- Tarefas escalonadas após falhas do executor.

### Executor

Modelo padrão para execução de tarefas:

- Implementação de funcionalidades.
- Edição de arquivos.
- Correção de bugs conhecidos.
- Refatoração.
- Escrita e execução de testes.
- Documentação solicitada.
- Integração entre componentes.

### Explorador

Modelo de menor custo, destinado a tarefas de leitura:

- Busca no código.
- Leitura exploratória.
- Resumos.
- Levantamento de informações.
- Identificação de arquivos, funções e dependências.
- Pesquisa de documentação.
- Análise inicial de logs.

O explorador não deve modificar arquivos.

### Escalonamento

Se o executor falhar duas vezes na mesma tarefa, reatribua a
tarefa ao especialista, incluindo:

- Objetivo original.
- Histórico das tentativas.
- Alterações já realizadas.
- Erros encontrados.
- Evidências e resultados dos testes.
- Critério de pronto.

Não comece pelo especialista apenas por garantia.

Falhas de infraestrutura, indisponibilidade de ferramentas ou
ausência de permissões não justificam automaticamente utilizar
um modelo mais caro.

## Como delegar

- Uma tarefa pequena e bem delimitada por subagente.
- Cada prompt de delegação deve conter todo o contexto necessário.
- Não presuma que o subagente tenha acesso à conversa principal.
- Tarefas independentes devem rodar em paralelo.
- Tarefas dependentes devem respeitar a ordem de execução.
- Nunca permita que dois agentes editem o mesmo arquivo
  simultaneamente.
- Evite criar múltiplos agentes para tarefas triviais.
- Reutilize agentes existentes quando isso preservar contexto
  e reduzir custos.
- Após disparar os agentes, utilize os mecanismos nativos de
  espera ou notificações de conclusão.
- Não consulte status repetidamente em loop.
- Não crie worktrees ou branches adicionais sem necessidade.

### Contexto obrigatório da delegação

Cada tarefa delegada deve incluir:

1. Objetivo.
2. Contexto técnico necessário.
3. Arquivos ou áreas envolvidos.
4. Restrições e regras aplicáveis.
5. Dependências de outras tarefas.
6. Critério de pronto.
7. Verificações esperadas.
8. Formato do relatório.

## Ferramentas por ambiente

### Codex

- Utilize as ferramentas nativas de subagentes disponíveis na sessão.
- Utilize `spawn_agent` para criação, quando disponível.
- Utilize os mecanismos nativos de acompanhamento, comunicação,
  retomada e espera.
- Se a seleção direta de modelo estiver indisponível, utilize agentes
  personalizados com modelos configurados em `.codex/agents/`.
- Não utilize identificadores de modelos exclusivos do Claude Code.

### Claude Code

- Utilize a ferramenta `Agent` ou seu equivalente disponível
  na versão instalada.
- Selecione `haiku`, `sonnet` ou `opus` conforme a responsabilidade.
- Utilize `SendMessage` para comunicação ou retomada de agentes
  existentes, quando disponível.
- Utilize os mecanismos nativos de conclusão e espera de tarefas.
- Se necessário, utilize agentes personalizados com modelos
  configurados em `.claude/agents/`.
- Não utilize identificadores de modelos exclusivos do Codex,
  salvo quando explicitamente configurados no provedor ativo.

Em ambos os ambientes, respeite as ferramentas e permissões
efetivamente disponíveis. Não invente chamadas ou parâmetros.

## Relatório dos subagentes

Todo subagente deve finalizar com o seguinte relatório:

### O que foi feito

- Resumo objetivo da tarefa executada.
- Arquivos criados, alterados ou removidos, com seus caminhos.
- Principais decisões tomadas.

### Como foi verificado

- Comandos e testes executados.
- Resultado de cada verificação.
- Testes que não puderam ser executados e seus motivos.

### Pendências e riscos

- Pendências restantes.
- Riscos identificados.
- Bloqueios encontrados.
- Decisões que precisam do orquestrador.
- Sugestões de melhorias fora do escopo.

Não declare uma tarefa concluída sem evidências suficientes.
Não invente resultados de testes.

## Integração e revisão

O agente principal deve:

- Trabalhar a partir dos relatórios dos subagentes.
- Evitar reler arquivos inteiros sem necessidade.
- Verificar alterações por meio de diffs e leituras pontuais.
- Garantir a compatibilidade entre tarefas executadas.
- Identificar possíveis conflitos e regressões.
- Delegar verificações e testes de integração quando necessário.
- Utilizar o especialista para revisão de código crítico.

Se um relatório for vago, contraditório ou não apresentar
evidências suficientes, solicite esclarecimentos ao agente
ou delegue uma verificação independente.

Não considere uma tarefa concluída apenas porque o subagente
informou que terminou.

## Correções

Quando uma tarefa apresentar problemas:

- Reatribua a correção ao executor, preferencialmente ao mesmo
  agente, preservando seu contexto.
- Utilize o mecanismo de comunicação ou retomada disponível
  no ambiente atual.
- Explique objetivamente o problema encontrado.
- Informe o comportamento esperado e o critério de pronto.
- Solicite nova verificação após a correção.

Não corrija diretamente, salvo ajustes de 1 ou 2 linhas.

Após duas tentativas malsucedidas do executor na mesma tarefa,
aplique a regra de escalonamento para o especialista.

## Controle de custos e contexto

- Utilize o modelo mais econômico adequado à tarefa.
- Não utilize modelos de raciocínio profundo para buscas simples.
- Não delegue tarefas redundantes.
- Não envie todo o histórico da conversa quando apenas uma parte
  for relevante.
- Prefira buscas direcionadas a leituras extensas.
- Evite executar a mesma verificação em múltiplos agentes
  sem justificativa.
- Solicite relatórios objetivos em vez de reproduções completas
  de código ou logs.
- Não execute tarefas adicionais apenas para demonstrar trabalho.
- Encerre agentes que não serão mais utilizados, quando aplicável.

## Regras para todos os agentes

Estas regras se aplicam ao orquestrador e aos subagentes.

- Faça o que foi pedido; nada mais, nada menos.
- Melhorias fora do escopo devem ser apresentadas como sugestões.
- Sempre leia um arquivo antes de editá-lo.
- Prefira editar arquivos existentes a criar novos.
- Crie arquivos apenas quando indispensável.
- Não crie documentação (*.md, README) sem pedido explícito.
- Respeite os padrões e convenções existentes no projeto.
- Não introduza dependências desnecessárias.
- Não modifique contratos públicos sem necessidade ou autorização.
- Não altere código não relacionado à tarefa.
- Não sobrescreva nem reverta alterações preexistentes do usuário.
- Não desabilite testes, validações ou mecanismos de segurança
  para fazer uma implementação funcionar.
- Não salve arquivos de trabalho, rascunhos ou testes na raiz
  do projeto; utilize as pastas apropriadas (tests/, scratch/).
- Não faça commits ou pushes sem solicitação explícita.
- NUNCA faça commit de segredos, credenciais ou arquivos `.env`.
- Não exponha credenciais em logs, relatórios ou respostas.
- Informe limitações, bloqueios e verificações não realizadas.
- Responda no idioma utilizado pelo usuário, salvo solicitação
  explícita de outro idioma.

## Conclusão da tarefa

Antes de apresentar a resposta final, o orquestrador deve garantir:

- Todas as tarefas necessárias foram concluídas ou tiveram seus
  bloqueios identificados.
- Os relatórios dos subagentes foram revisados.
- As alterações estão dentro do escopo solicitado.
- As verificações necessárias foram executadas ou justificadas.
- Não existem conflitos conhecidos entre as implementações.

A resposta final deve apresentar:

1. Resumo do que foi implementado.
2. Principais arquivos alterados.
3. Testes e verificações realizados.
4. Pendências e riscos, caso existam.

Seja objetivo e não reproduza integralmente os relatórios
dos subagentes.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
