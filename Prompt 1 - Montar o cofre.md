# Tarefa: montar um cofre Obsidian de documentação do ecossistema de microsserviços

## Contexto
Vamos documentar um ecossistema de microsserviços num cofre Obsidian, num repositório Git interno.
A documentação começa no AUTORIZADOR (um microsserviço). Tudo o que vem antes dele está fora do escopo:
não documente nem investigue.

Arquitetura conhecida (confirme no código; o desenho e o código podem divergir):
- O Autorizador chama o Orquestrador.
- O Orquestrador recebe entradas por REST e por Kafka (pode haver entradas que não vêm do Autorizador;
  descubra quais são e de onde vêm).
- O Orquestrador chama o Enriquecedor, que devolve um objeto enriquecido.
- O Orquestrador chama outros microsserviços de negócio com esse objeto e recebe o resultado.
- O Orquestrador chama o serviço de Notificações.
- "Bordas" são os sistemas externos ligados ao ecossistema: as fontes de dados consultadas pelo
  Enriquecedor e os destinos usados pelas Notificações. Também são bordas as entradas REST e Kafka do
  Orquestrador que não venham do Autorizador.

Locais:
- Repositórios dos microsserviços (código): <PASTA_COM_OS_REPOSITORIOS>
- Repositórios de configuração (separados do código): <PASTA_DOS_CONFIGS>
  Ambientes existentes: <ex.: dev, hml, prd>. Use <AMBIENTE_DE_REFERENCIA> como referência do comportamento
  real e aponte diferenças relevantes entre ambientes (ex.: concorrência, timeouts, partições).
- Repositório de contratos (OpenAPI / Avro / JSON Schema): <PASTA_DOS_CONTRATOS>
- Desenho atual no Excalidraw: <CAMINHO_DO_ARQUIVO.excalidraw>
- CVEs: gerados pelo Mend na esteira do GitHub. Fonte: <ONDE_FICAM_OS_RESULTADOS — ex.: relatório exportado
  do Mend, alertas/issues no GitHub, artefato do workflow, ou "ainda não tenho acesso">.
  Política do que é obrigatório: <POLITICA — ex.: "todo crítico e alto", "CVSS >= 7", prazos>.
- Cofre (destino): <PASTA_DO_COFRE>

## Regras obrigatórias — segurança e fontes
1. NUNCA copie para o cofre: segredos, senhas, tokens, chaves, certificados, usuários, strings de conexão,
   hosts ou IPs internos sensíveis, dados de clientes ou exemplos com dados reais. Se uma configuração tiver
   um desses valores, registre só o nome da propriedade (ex.: `payment.client.url`), nunca o valor.
2. Contratos ficam no repositório de contratos. No cofre, a nota de contrato aponta para o arquivo
   (caminho relativo + versão/tag/commit) e explica o significado de negócio. Não copie schemas inteiros.
3. Não invente. Tudo o que não estiver claro no código, nas configurações ou nos contratos é marcado como
   `❓ <pergunta>`. Toda afirmação importante cita a origem (repositório + caminho do arquivo).
4. Não altere nenhum repositório de código, configuração ou contratos. Escreva somente dentro da pasta do cofre.
   Isso inclui CVEs: você documenta e propõe a correção, não corrige.
5. Não modifique o arquivo .excalidraw original. Se for ligar elementos do desenho a notas, trabalhe numa cópia.
6. Escreva tudo em português do Brasil, em Markdown compatível com Obsidian: links `[[Nota]]` e
   diagramas em blocos ```mermaid.
7. Repositórios de configuração: leia somente para entender o comportamento (tópicos, grupos, concorrência,
   timeouts, retry, DLQ, destinos). Registre NOMES de propriedades e valores técnicos não sensíveis
   (ex.: concurrency=6, timeout=2s, nome do tópico). Nunca registre valores criptografados nem referências a
   cofres de segredos: registre só que o valor "vem de cofre de segredos".
8. Se não tiver certeza se um valor é sensível, não copie: registre o nome da propriedade e marque ❓.
9. CVEs: a fonte oficial é o Mend. Não rode scanners próprios nem afirme vulnerabilidade de memória. Leia os
   resultados do Mend indicados em "Locais". Se não tiver acesso a eles, crie a estrutura e os modelos de CVE
   vazios e marque ❓, sem inventar dados.

## Regras obrigatórias — governança do cofre
Estas regras valem para você agora e também serão gravadas no cofre (Governança/Regras do cofre.md) para
quem mantiver o cofre depois.

G1. Fonte única. O cofre é a documentação do ecossistema; contratos ficam no repositório de contratos,
    configurações no repositório de configuração e CVEs no Mend. Não criar README, guias ou planos paralelos
    nos repositórios de código. Não duplicar a mesma informação em várias notas: uma nota é a dona do assunto
    e as outras linkam.
G2. O código manda. Nota antiga não substitui o comportamento real: em caso de conflito entre nota e
    código/configuração/contrato, a nota está errada e deve ser corrigida, com o conflito registrado.
G3. Nada some sem autorização. Nenhuma nota, seção, decisão ou registro é apagado ou reescrito em sentido
    diferente sem autorização explícita de quem mantém o cofre. Informação substituída vai para o histórico
    ou para o arquivo, não é perdida.
G4. Sugestão não é implementação. Quando pedirem sugestões ou riscos, responda com a proposta numerada e
    não aplique. Só implemente o que for aprovado, e registre a aprovação antes de agir.
G5. Decisões com autoria. Toda decisão registra data, quem decidiu, as palavras ou o link da aprovação
    (reunião, ticket, PR), as opções consideradas e o motivo.
G6. Recusas também são registradas. Ideias e propostas recusadas vão para Governança/Recusadas.md com data,
    quem recusou e o motivo, para não voltarem como sugestão nova. Só reabrir com pedido explícito.
G7. Estados separados. Nunca misture: proposto → aprovado → implementado (mergeado) → em homologação →
    em produção → validado. Escreva exatamente em que estado cada coisa está e quem confirmou.
G8. Estado atual curto e só no presente. Governança/Estado atual.md mostra o que vale hoje; histórico fica
    em Decisões, Incidentes e no arquivo.
G9. Arquivar todo mês. Itens concluídos e validados (ou cancelados/recusados) saem de Governança/Próximas
    entregas.md e vão para Governança/Arquivo/AAAA-MM.md com o texto original.
G10. Padrões da plataforma num lugar só. Convenções e regras que valem para todo o ecossistema (nomes de
     tópicos, correlation id, timeouts padrão, política de retry/DLQ, política de CVE) ficam em
     Governança/Padrões da plataforma.md, mostrando só o que vale hoje; a origem de cada padrão é uma decisão.
G11. Uma nota por assunto, não por data. Notas datadas só para decisões, incidentes e o arquivo.
G12. Na dúvida, pergunte. Em vez de deduzir uma regra de negócio, marque ❓ e liste a pergunta.
G13. Registre o que foi verificado de verdade. Diferencie "visto no código", "visto na configuração de
     <ambiente>", "visto no Mend em <data>", "informado por <pessoa>" e "não verificado".

## Fase 1 — Inventário (PARE no fim desta fase e me mostre o resultado)
Para cada repositório em <PASTA_COM_OS_REPOSITORIOS>, identifique:
- nome do serviço e papel provável (autorizador, orquestrador, enriquecedor, serviço de negócio, notificações, outro);
- o repositório/pasta de configuração correspondente em <PASTA_DOS_CONFIGS>;
- se faz parte do ecossistema a partir do Autorizador ou se está fora do escopo (justifique);
- tecnologia principal (linguagem, framework, versão) e gerenciador de dependências (Maven, Gradle, npm etc.);
- se há workflow do GitHub com Mend no repositório (caminho do arquivo do workflow).

Leia também o desenho Excalidraw (é JSON): liste as caixas, as setas e os textos.
Leia a política de CVE e verifique se tenho acesso aos resultados do Mend.

Entregue:
- uma tabela "Repositório | Serviço | Papel | Repositório de configuração | No escopo? | Dependências | Mend? | Evidência";
- a lista de elementos do desenho;
- configurações sem serviço correspondente, e serviços sem configuração encontrada;
- se os resultados do Mend estão acessíveis e em que formato;
- as dúvidas que eu preciso responder antes da Fase 2.
Aguarde a minha confirmação antes de continuar.

## Fase 2 — Levantamento técnico por serviço (somente os que estão no escopo)
Procure no código E no repositório de configuração correspondente, citando os dois como origem. Quando código
e configuração divergirem (ex.: valor padrão no código sobrescrito pela configuração), vale a configuração do
ambiente de referência; registre a divergência em Divergências.md se ela parecer não intencional.
Levante:
- Entradas REST: controllers/rotas, método, caminho e o contrato OpenAPI correspondente.
- Kafka: tópicos consumidos e produzidos, consumer group, concorrência/threads, número de partições (se houver
  configuração), chave da mensagem, serializer/schema, commit de offset (automático/manual, antes ou depois
  de processar), retry, tópico de retry, DLQ e tratamento no rebalance.
- Chamadas para outros serviços: clients HTTP (Feign, WebClient, RestTemplate, gRPC etc.), destino, timeout,
  retry, circuit breaker, fallback.
- Persistência: banco/cache usados e para quê (sem credenciais).
- Idempotência e correlação: como a requisição é identificada, onde nasce e como se propaga o correlation id.
- Diferenças relevantes entre ambientes (concorrência, timeouts, partições, tópicos, flags).
- Para o Orquestrador, também: os estados/etapas de uma requisição, onde ficam guardados, se é possível
  retomar do meio, compensação quando uma etapa falha, e como trata a mesma operação chegando por REST e por Kafka.
- Para o Enriquecedor: cada fonte externa consultada e quais campos do objeto cada uma fornece.
- Para as Notificações: cada destino (canal/sistema) e o que acontece se ele estiver fora do ar.
- CVEs obrigatórios (somente a partir do Mend): para cada CVE que a política torna obrigatório e que afete o
  serviço, registre CVE, severidade/CVSS, biblioteca, versão atual, direta ou transitiva (por qual dependência),
  arquivo onde é declarada, versão corrigida, correção proposta, risco da atualização, prazo, fonte e data da
  varredura.

## Grafo de conhecimento — obrigatório
O cofre deve funcionar como um grafo: toda informação conectada por ligações com significado.

1. Toda nota começa com propriedades YAML (frontmatter) com `tipo` e as relações daquele tipo, sempre como
   links Obsidian entre aspas ("[[Nota]]"):
   - servico: papel, consome, produz, chama, recebe_de, bordas, contratos, cves_abertos, repositorio_codigo,
     repositorio_config, estado
   - entrada: protocolo, origem, destino, contrato
   - topico: produtores, consumidores, contrato, chave_particao, dlq
   - borda: direcao, servicos, campos, dono
   - contrato: produtor, consumidores, versao, caminho_no_repositorio
   - fluxo: servicos, topicos, bordas, contratos
   - cve: severidade, cvss, biblioteca, versao_atual, versao_corrigida, servicos, prazo, status,
     fonte, ultima_varredura
   - decisao / recusada / incidente: data, quem, notas_afetadas
   Use exatamente estes nomes de propriedade em todas as notas, para as consultas funcionarem.
2. Ligações nos dois sentidos quando fizer sentido (servico.produz ↔ topico.produtores). Se uma ponta
   discordar da outra, registre em Divergências.md.
3. Cada CVE vira uma nota própria em Segurança/CVEs/<ID>.md, ligada aos serviços afetados e à biblioteca.
   Uma mesma biblioteca vulnerável em vários serviços é uma nota só, com todos os serviços, para permitir
   correção coordenada. O painel Segurança/CVEs obrigatórios.md é montado por consulta Dataview.
4. Nas notas-centro use consultas Dataview em vez de listas manuais:
   - Tópico: serviços cujo `consome` ou `produz` contém este tópico.
   - Serviço: fluxos, CVEs e decisões que citam este serviço.
   - Mapa da plataforma: tabela de todos os serviços com papel, estado e quantidade de CVEs abertos.
   - Estado atual: itens de Próximas entregas por estado; CVEs vencidos ou que vencem em até 30 dias.
   Mantenha também um link simples para cada item, para o grafo funcionar sem o Dataview.
5. Nenhuma nota órfã. Toda nota tem ao menos uma ligação de entrada e uma de saída.
6. Use tags só para estado e classificação transversal (#estado/em-producao, #risco/sem-dlq,
   #cve/critico), nunca no lugar de links.
7. Crie Modelos/ com o frontmatter de cada tipo, para notas novas já nascerem ligadas.
8. Gere .obsidian/graph.json com grupos de cor por `tipo` ou por pasta, se for permitido escrever na
   configuração do cofre; senão, descreva no Início.md como configurar.
9. Plugins necessários: Dataview e Excalidraw. Liste-os no Início.md; não instale nada sozinho.

## Fase 3 — Gerar o cofre
Estrutura:
```
<PASTA_DO_COFRE>/
├── Início.md
├── Mapa da plataforma.md
├── Governança/
│   ├── Regras do cofre.md         (as regras G1–G13)
│   ├── Padrões da plataforma.md
│   ├── Estado atual.md
│   ├── Próximas entregas.md
│   ├── Decisões.md
│   ├── Recusadas.md
│   └── Arquivo/
├── Entradas/
├── Fluxos/
├── Serviços/
├── Tópicos/
├── Bordas/
│   ├── Enriquecimento/
│   └── Notificação/
├── Contratos/
├── Segurança/
│   ├── Política de CVE.md
│   ├── CVEs obrigatórios.md       (painel Dataview)
│   ├── Exceções.md                (CVEs aceitos temporariamente: quem aprovou, até quando, motivo)
│   └── CVEs/                      (uma nota por CVE)
├── Decisões/                      (ADRs)
├── Incidentes/
├── Runbooks/
├── Modelos/
├── Divergências.md
└── Glossário.md
```

Início.md (ordem de leitura para retomar):
1. Governança/Regras do cofre — obrigatória antes de qualquer mudança.
2. Governança/Estado atual e Próximas entregas.
3. Segurança/CVEs obrigatórios (o que tem prazo).
4. Mapa da plataforma.
5. Governança/Decisões, Recusadas e Padrões da plataforma.
6. As notas do assunto do pedido.
Inclua também: plugins necessários e como configurar as cores do grafo.

Conteúdo mínimo por tipo de nota (além do frontmatter):

**Serviço**: responsabilidade (1 frase) e o que NÃO faz · entradas e saídas · contratos · Kafka (grupos,
concorrência, chave, offset, retry/DLQ, rebalance) · chamadas síncronas (destino, timeout, retry, circuit
breaker, fallback) · persistência · idempotência e correlation id · configuração (repositório, ambiente de
referência, diferenças entre ambientes) · segurança (consulta dos CVEs abertos) · repositório e arquivos
principais · ❓ dúvidas

**Entrada (Orquestrador)**: protocolo e origem (Autorizador ou outra) · endpoint ou tópico e contrato ·
resposta (síncrona, 202 + evento etc.) · idempotência e como se junta ao fluxo · ❓ dúvidas

**Tópico**: produtores e consumidores (consulta) · chave de partição e motivo; se a ordem importa · schema e
versão, compatibilidade, retenção, DLQ · diferenças entre ambientes · ❓ dúvidas

**Borda**: sistema e direção · protocolo, timeout, retry, limite de taxa · o que acontece se ela cair ·
campos do objeto que fornece ou consome · ❓ dúvidas (dono, SLA)

**Contrato**: link para o arquivo + versão/commit · produtor e consumidores · significado de negócio e origem
de cada campo principal · regra de compatibilidade

**Fluxo**: diagrama ```mermaid sequenceDiagram do Autorizador (ou da entrada) até as Notificações · o objeto
em cada etapa (o que entra, o que o Enriquecedor acrescenta, o que cada serviço acrescenta, o que vai para as
Notificações) · tabela de falhas: Etapa | Sync/async | Timeout | Retry | Se falhar | Idempotente? | Origem
(❓ nas células desconhecidas, não chute)

**CVE**: resumo · serviços afetados · biblioteca e versões · direta ou transitiva · correção proposta e risco ·
prazo · status (aberto / correção proposta / em PR / mergeado / em produção / validado / exceção aprovada /
não detectado na última varredura) · quem confirmou o status · fonte e data da varredura do Mend

**Decisão (linha de Governança/Decisões.md)**: data · decisão · quem decidiu · palavras/link da aprovação ·
motivo · notas afetadas. Decisões grandes viram ADR em Decisões/.

**ADR**: contexto · opções consideradas · decisão · quem decidiu · data · rejeitado e por quê · consequências

**Recusada**: data · proposta · quem recusou · motivo · condição para reabrir

**Incidente**: data · impacto · linha do tempo · causa · correção · o que mudou no cofre

**Runbook**: quando usar · pré-requisitos · passos · como confirmar · como desfazer

Mapa da plataforma:
- Embutir o desenho Excalidraw (se o plugin Excalidraw estiver em uso, criar uma CÓPIA no formato do plugin e,
  se possível, ligar cada caixa à nota correspondente).
- Um ```mermaid flowchart gerado a partir do código e das configurações.
- Tabela Dataview de todos os serviços com papel, estado e quantidade de CVEs abertos.

Divergências.md:
- Tudo o que está no código/configuração e não aparece no desenho, e o contrário.
- Contratos sem produtor/consumidor encontrado, ou consumidores usando um contrato diferente do esperado.
- Configurações conflitantes entre serviços (timeouts, partições, nomes de tópicos).
- Diferenças entre código e configuração, e entre ambientes, que pareçam não intencionais.
- Mesma biblioteca em versões diferentes entre serviços.
- Ligações que discordam entre as duas pontas.
Para cada item: origem (arquivos) e uma sugestão do que verificar.

Governança inicial:
- Estado atual.md: resumo do que foi documentado, ambiente de referência, data da varredura do Mend usada,
  e o que não foi verificado.
- Próximas entregas.md: correções de CVE com prazo e as ❓ mais importantes, como itens "propostos".
- Decisões.md e Recusadas.md: só o modelo, mais a decisão de criar o cofre (data de hoje, "pedido de <MEU_NOME_OU_PAPEL>").
- Padrões da plataforma.md: só padrões encontrados de forma consistente, marcados como "observado no código,
  não oficializado"; não oficialize nada sozinho.

## Fase 4 — Relatório final
Me diga:
- quantas notas foram criadas, por tipo, e as notas com poucas ligações;
- CVEs: total por severidade, vencidos ou que vencem em até 30 dias, e correções que resolvem vários serviços
  de uma vez (ou que os dados do Mend não estavam acessíveis);
- os principais riscos encontrados (sem idempotência, sem DLQ, sem timeout, ordem não garantida onde parece
  importar, entradas que não passam pelo Autorizador, configurações diferentes entre ambientes etc.);
- as 10 perguntas ❓ mais importantes para eu levar ao time;
- o que você não conseguiu verificar e por quê;
- sugestões de melhoria, numeradas e NÃO aplicadas (regra G4), para eu aprovar ou recusar.
