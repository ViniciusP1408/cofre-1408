# Tarefa: propor a integração dos resultados do Mend com o cofre Obsidian

## Contexto
O cofre em <PASTA_DO_COFRE> já existe e segue Governança/Regras do cofre.md (leia antes de tudo, junto com
Início.md, Governança/Estado atual.md e Segurança/Política de CVE.md). Os CVEs dos microsserviços são gerados
pelo Mend na esteira do GitHub. Quero que as notas em Segurança/CVEs/ sejam atualizadas a partir do Mend sem
trabalho manual e sem perder o que o time escreveu.

Locais:
- Repositórios dos microsserviços: <PASTA_COM_OS_REPOSITORIOS>
- Repositório do cofre: <PASTA_DO_COFRE>
- Onde eu acho que ficam os resultados do Mend: <ex.: painel do Mend, alertas do GitHub, artefato do workflow, não sei>

## Regras
- Esta tarefa é de INVESTIGAÇÃO E PROPOSTA (regra G4). Não crie workflows, scripts, tokens, nem altere
  repositórios, a esteira ou o cofre até eu aprovar a proposta.
- Não leia nem copie segredos (tokens do Mend, chaves de API, secrets do GitHub). Registre só os NOMES dos
  secrets que um workflow usa, nunca os valores.
- Não acesse APIs externas nem envie dados para fora sem a minha autorização.
- Não afirme como o Mend funciona de memória: baseie-se nos workflows e arquivos de configuração do Mend que
  existem nos repositórios (ex.: .github/workflows/*.yml, whitesource.config, .whitesource, wss-unified-agent.config)
  e marque ❓ o que precisar confirmar com o time de segurança ou na documentação oficial do Mend.

## Fase 1 — Investigação (PARE no fim e me mostre)
Para cada repositório no escopo do cofre (lista em Serviços/):
- arquivos de workflow que rodam o Mend: em que evento (push, PR, agendado), qual ação/CLI usa;
- configuração do Mend no repositório;
- onde o resultado vai parar: comentário no PR, check, alertas/code scanning do GitHub, artefato do workflow,
  só no painel do Mend;
- se existe saída em formato legível por máquina (JSON, CSV, SARIF) e onde;
- como o resultado se associa ao serviço (nome do repositório, nome do projeto/produto no Mend);
- quais campos estão disponíveis: CVE, severidade/CVSS, biblioteca, versão atual, versão corrigida, direta ou
  transitiva, caminho da dependência.
Entregue uma tabela por repositório e as dúvidas para o time de segurança.

## Fase 2 — Proposta (não implementar)
Proponha de 2 a 3 opções numeradas, com prós, contras, permissões necessárias e esforço, por exemplo:
1. Manual: exportar do Mend e rodar um script local que atualiza as notas.
2. Automática no cofre: workflow agendado no repositório do cofre que busca os resultados e abre um PR com as
   notas atualizadas.
3. Automática na esteira de cada serviço: publicar a saída do Mend como artefato e um workflow do cofre que
   coleta os artefatos.

Qualquer opção tem que respeitar:
- Atualizar SOMENTE os campos que vêm do Mend: severidade, cvss, biblioteca, versao_atual, versao_corrigida,
  servicos, fonte, ultima_varredura.
- PRESERVAR o que o time escreveu: status, exceções aprovadas, correção proposta, quem confirmou, texto livre
  da nota.
- Nunca apagar nota de CVE (regra G3). Se o CVE sumir do Mend, mudar o status para "não detectado na última
  varredura" e deixar uma pessoa confirmar antes de dar como resolvido.
- CVE novo vira nota nova a partir de Modelos/, já ligada aos serviços afetados.
- Mesma biblioteca em vários serviços continua numa nota só.
- Mudanças entram por PR no repositório do cofre, para revisão, nunca direto na branch principal.
- Registrar no PR o resumo: novos, alterados, não detectados, vencidos.
- Nenhum segredo nos logs, nas notas ou no PR.

Termine com a sua recomendação e as permissões que eu preciso pedir (ex.: token de leitura do Mend, permissão
do workflow para abrir PR). Aguarde a minha aprovação; quando eu aprovar, registre a decisão em
Governança/Decisões.md (com data e minhas palavras) antes de implementar, e registre as opções recusadas em
Governança/Recusadas.md.
