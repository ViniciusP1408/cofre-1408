# Tarefa: ajustar o cofre já montado a um padrão mais leve de manter e de ler

## Contexto
O cofre do ecossistema de microsserviços já existe em <PASTA_DO_COFRE>. Ele foi gerado pelo "Prompt 1 - Montar o cofre".
Agora ele vai mudar em dois pontos:

1. **CVE sai do cofre.** O acompanhamento de CVE é feito manualmente, fora do cofre. Decisão de <MEU_NOME_OU_PAPEL> em <DATA AAAA-MM-DD>.
2. **Organização para leitura econômica.** Quem retoma o trabalho, pessoa ou agente de IA, deve ler primeiro notas pequenas: um estado curto, um mapa e um índice. Depois abre só a nota do assunto. As notas grandes nunca são lidas inteiras.

Locais (os mesmos do Prompt 1):
- Repositórios de código: <PASTA_COM_OS_REPOSITORIOS>
- Repositórios de configuração: <PASTA_DOS_CONFIGS>
- Repositório de contratos: <PASTA_DOS_CONTRATOS>
- Cofre: <PASTA_DO_COFRE>

## Regras que continuam valendo
Valem todas as regras de segurança e fontes do Prompt 1, exceto a regra 9, que era sobre CVE:
- nada sensível no cofre;
- contratos só por link;
- ❓ no lugar de suposição;
- nenhuma alteração fora do cofre;
- o .excalidraw original intocado;
- pt-BR;
- links `[[Nota]]`.

Também valem as regras de governança G1–G13, com os ajustes abaixo.

Não altere nenhum repositório de código, configuração ou contratos. Escreva somente dentro de <PASTA_DO_COFRE>.

## Ajustes nas regras de governança (gravar em Governança/Regras do cofre.md)

- **G1 (Fonte única):** retirar a menção a "CVEs no Mend". Acrescentar: "CVE é acompanhado manualmente, fora do cofre; o cofre não registra CVE, não tem painel de CVE e não sugere automatizar isso."
- **G3 (Nada some sem autorização):** acrescentar: "Antes de reorganizar notas, fazer uma cópia de segurança da pasta do cofre fora dele e conferir depois, linha por linha, que nenhum conteúdo foi perdido."
- **G7 (Estados separados):** os estados ficam como estão: proposto → aprovado → implementado (mergeado) → em homologação → em produção → validado. Todo item de entrega tem um estado só, guardado na propriedade `estado`.
- **G8 (Estado atual curto):** "Governança/Estado atual.md mostra só o que está em aberto, uma linha por assunto, com link para o detalhe. Não conta a história. Quando um assunto é validado, a linha sai de lá."
- **G9 (Arquivar todo mês):** acrescentar: "Ao arquivar, mudar a propriedade `estado` da nota da entrega e trocar a linha curta de Próximas entregas por uma linha em Governança/Arquivo/AAAA-MM.md com o link da nota."
- **G10 (Padrões da plataforma):** retirar "política de CVE" da lista.
- **Novas regras:**
  - **G14. Ordem de leitura.** Regras do cofre → Estado atual → Mapa da plataforma → Índice de Decisões → só a nota de decisões do assunto e só o item de Próximas entregas do pedido → código e configuração. Nunca ler Decisões nem Próximas entregas inteiras.
  - **G15. Registro só de acréscimo.** Toda ação no cofre ganha uma linha no fim de Registro.md, no formato `- AAAA-MM-DD · tipo · o que aconteceu → [[nota]]`. Os tipos são: pedido, decisão, entrega, homologação, produção, arquivo, cofre, divergência. Linhas antigas nunca são editadas.
  - **G16. Situação de cada decisão.** Toda decisão tem uma Situação:
    - Vigente;
    - Recusa vigente: recusada, não sugerir de novo;
    - Retirada;
    - Substituída por [[…]];
    - Alterada em parte por [[…]];
    - Histórica.

    Quando uma decisão nova muda uma antiga, a antiga muda de Situação e ganha o link da nova. Nada é apagado.
  - **G17. Conferência.** No fim de cada rodada de mudanças e no fim de cada mês, rodar o script de conferência (Fase 2, passo 9) e corrigir o que ele apontar.
  - **G18. Regras de escrita.**
    - Datas no formato AAAA-MM-DD nas propriedades e no Registro.
    - Título de decisão começa pelo assunto (ex.: "Orquestrador: retry da chamada ao Enriquecedor").
    - Uma decisão por linha de tabela.
    - Aprovações citadas entre aspas ou com o link (reunião, ticket, PR).

## Fase 1 — Diagnóstico (PARE no fim e me mostre)
Leia o cofre atual e entregue:

1. **Inventário de CVE para retirar:**
   - a pasta Segurança/ e seu conteúdo;
   - a propriedade `cves_abertos` nas notas de serviço;
   - as consultas Dataview de CVE (no Mapa, no Estado atual e nas notas de serviço);
   - as tags `#cve/...`;
   - o modelo de CVE em Modelos/;
   - os itens de CVE em Próximas entregas;
   - as menções a CVE/Mend em Início, Regras, Padrões e Estado atual.

   Para cada item, diga o caminho e o que você propõe:
   - mover para Governança/Arquivo/AAAA-MM-cve-retirado/ sem mudar o texto;
   - ou tirar a linha ou propriedade, registrando no Registro.
2. **Tamanho das notas:** liste as 15 maiores notas, com o tamanho em KB, e diga quais precisam ser divididas (ex.: Decisões.md, Próximas entregas.md, Divergências.md).
3. **Decisões:** quantas há em Governança/Decisões.md, quantos ADRs há em Decisões/ e quantas recusas há. Proponha os assuntos para dividir as decisões, por serviço ou por tema transversal (Kafka, Resiliência, Contratos, Governança do cofre…). Mostre quantas decisões cairiam em cada assunto.
4. **Próximas entregas:** liste os itens com o estado atual de cada um. Aponte os que misturam estados (G7), os que não dizem quem confirmou e os que já poderiam ser arquivados.
5. **Estado atual:** mostre o que nele é histórico e deveria sair, e o que é "em aberto" e fica.
6. **Mapa da plataforma:** diga o que falta para ele servir de mapa de "onde fica cada coisa". Para cada serviço, ele precisa ter: o repositório de código, o repositório de configuração, os contratos, a nota do serviço e os principais arquivos citados nas notas.
7. **Ligações:** liste as notas órfãs, os links quebrados e as relações que discordam entre as duas pontas (ex.: `servico.produz` ↔ `topico.produtores`).

Entregue o plano numerado da Fase 2, com o que muda em cada nota. **Aguarde a minha confirmação antes de alterar qualquer coisa** (G4).

## Fase 2 — Aplicar (somente o que eu aprovar na Fase 1)
Antes de tudo:
- registrar a aprovação em Governança/Decisões.md, com data, quem decidiu e as palavras da aprovação;
- registrar a decisão "CVE fica fora do cofre" e acrescentar em Governança/Recusadas.md: "Automatizar ou documentar CVE no cofre — recusado por <MEU_NOME_OU_PAPEL> em <DATA>; motivo: feito manualmente; reabrir só com pedido explícito";
- fazer a cópia de segurança da pasta do cofre, fora dele, e me dizer onde ficou.

1. **Retirar CVE.**
   - Mover a pasta Segurança/ e o modelo de CVE para Governança/Arquivo/AAAA-MM-cve-retirado/ sem mudar o texto. Não apagar.
   - Tirar a propriedade `cves_abertos` das notas de serviço e do modelo de serviço.
   - Tirar as consultas e as tags de CVE.
   - Tirar a coluna "CVEs abertos" do Mapa da plataforma.
   - Tirar o item "Segurança/CVEs obrigatórios" do Início.
   - Mover os itens de CVE de Próximas entregas para o arquivo do mês, com estado "cancelado — CVE fora do cofre".
   - Tirar o tipo `cve` da lista de tipos e o grupo de cor dele no graph.json.
2. **Índice de Decisões** (Governança/Índice de Decisões.md, nota nova):
   - no topo, "Recusado ou retirado (não sugerir de novo)", com uma linha por recusa e o link para Recusadas;
   - depois, um título por assunto, com o link para a nota do assunto e os títulos das decisões, sem o texto.
3. **Decisões por assunto.**
   - Mover o texto de Governança/Decisões.md, sem mudar nada, para notas `Governança/Decisões/Decisões — <assunto>.md`, uma por assunto aprovado.
   - Cada nota tem o frontmatter `tipo: decisoes`, `assunto`, `atualizado` e uma tabela `| Decisão | Situação | Data | Quem | Aprovação | Motivo | Notas afetadas |`.
   - Os ADRs de Decisões/ ganham a propriedade `situacao` e ficam linkados na nota do assunto.
   - Governança/Decisões.md vira porta de entrada: explica a divisão, lista as notas por assunto com a quantidade de decisões e diz onde registrar uma decisão nova.
   - **Conferir por script** que todas as linhas originais estão nas notas novas. Mostrar o resultado.
4. **Situação (G16):**
   - Recusas → Recusa vigente. Decisões substituídas ou alteradas → link para a nova. O resto → Vigente.
   - Onde não der para saber pelo texto, marcar Vigente com ❓ e listar no relatório. Não deduzir.
5. **Próximas entregas curtas.**
   - Cada item vira uma linha: `N. **Título (AAAA-MM-DD):** estado · quem confirmou · falta: … [[Entrega N — Título|Detalhe]]`.
   - O texto original inteiro vai para uma nota `Governança/Entregas/Entrega N — Título.md`.
   - A nota tem as propriedades `tipo: entrega`, `numero`, `estado` (um dos estados da G7, ou cancelado/arquivado), `data`, `assunto`, `servicos` (links), `quem_confirmou` e `falta`.
6. **Registro.md** (raiz do cofre, nota nova):
   - a explicação da G15;
   - linhas iniciais geradas das datas das decisões, dos incidentes e do arquivo, em ordem cronológica;
   - as linhas de hoje.
7. **Estado atual enxuto.**
   - O texto atual vai, sem mudança, para `Governança/Arquivo/Estado atual — histórico até AAAA-MM-DD.md`.
   - O novo Estado atual tem só três partes:
     - o ambiente de referência;
     - o que não foi verificado;
     - uma tabela "Assunto | O que falta | Detalhe", uma linha por assunto em aberto.
   - Ele inclui também a consulta Dataview das entregas abertas, por estado.
8. **Mapa da plataforma como mapa de navegação.** Manter o desenho e o flowchart. Acrescentar a tabela "Serviço | Repositório de código | Repositório de configuração | Contratos | Arquivos principais | Nota", com caminhos relativos e sem nada sensível.
9. **Script de conferência** (`Ferramentas/conferir-cofre.cjs` ou `.py`, dentro do cofre). Ele **só lê** e imprime um relatório com:
   1. links quebrados;
   2. notas órfãs (sem link de entrada) e notas sem link de saída;
   3. decisões cujo título não está no Índice;
   4. caminhos citados no Mapa que não existem nos repositórios locais (recebe as pastas por argumento);
   5. entregas em "em produção" há mais de 30 dias sem "validado", e entregas sem `estado`;
   6. relações que discordam entre as duas pontas (`produz`/`produtores`, `consome`/`consumidores`, `chama`/`recebe_de`);
   7. propriedades fora da lista de nomes permitidos para cada `tipo`;
   8. qualquer menção restante a CVE fora do Arquivo.

   Testar o script com um link falso numa nota temporária, para ver se ele aponta, e apagar a nota depois. Rodar no cofre e corrigir o que ele apontar. O que não puder ser corrigido sem decisão minha vira ❓.
10. **Início.md:**
    - nova ordem de leitura (G14), sem CVE;
    - links para o Índice de Decisões, o Registro e o script de conferência;
    - plugins necessários: Dataview e Excalidraw.
11. **Modelos/:**
    - tirar o modelo de CVE;
    - criar o modelo de entrega (propriedades do passo 5) e o de nota de decisões por assunto;
    - acrescentar `situacao` ao modelo de ADR.

## Fase 3 — Relatório
Me diga:
- o que foi movido para o arquivo e onde, e o que foi tirado (propriedades, consultas, tags);
- a quantidade de notas de decisões por assunto, o resultado da conferência linha por linha e as decisões que ficaram com ❓ na Situação;
- os itens de Próximas entregas que já podem ser arquivados, aguardando a minha confirmação;
- o resultado final do script de conferência;
- o tamanho das 5 maiores notas antes e depois;
- onde ficou a cópia de segurança;
- sugestões de melhoria numeradas e **não aplicadas** (G4), sem nada sobre CVE.
