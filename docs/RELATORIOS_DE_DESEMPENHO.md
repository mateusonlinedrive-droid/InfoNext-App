# Metas e relatórios de desempenho · E-Control

O serviço central mantém os lançamentos, relatórios e fechamentos semanais. O produto continua em beta.

## Criar e executar

Em **Demandas → Criar demanda**, informe título, marca principal, responsável e prazo. Em **Metas por loja**, adicione as lojas e a quantidade de convites enviados e/ou amostras aprovadas para cada uma. Zero significa que aquele indicador não tem meta. São permitidas até 30 lojas, sem repetições.

O Executor pode criar demandas para si mesmo. O Account continua criando para seus Executores vinculados; o Supervisor pode criar para Accounts e Executores do seu time. O Account acompanha as demandas criadas pelo Executor; a edição continua com o criador, o responsável e o Supervisor conforme as permissões de cada ação.

Nos detalhes, use **Registrar convites / amostras aprovadas**. Escolha loja, indicador, quantidade, data realizada e uma observação opcional. Os números são incrementais: para acrescentar 20 convites, informe 20, não o total acumulado. Amostras significam **aprovadas**; não são solicitações nem despachos. Não são aceitos números fracionados, negativos ou datas futuras.

O primeiro lançamento inicia uma demanda a fazer. Ela conclui quando **cada loja** atinge suas metas e o checklist está completo. O excedente de uma loja não substitui o de outra. Demandas sem metas continuam com conclusão manual.

O botão **Estornar lançamento** exige motivo, preserva autoria e histórico e retira o valor dos totais. Se uma meta deixar de ser cumprida, a demanda é reaberta. Use um novo lançamento para informar o número correto. As últimas 50 entradas aparecem nos detalhes, com indicação quando há mais; todos os registros válidos entram nos totais.

O criador ou Supervisor pode ajustar metas, com controle de versão. Uma loja com histórico não pode ser removida, inclusive após estorno. Ao adicionar metas a uma demanda antiga, lançamentos da mesma loja são associados à meta por nome normalizado; outras lojas não são misturadas. Tentativas repetidas de salvar o mesmo lançamento não duplicam a contagem.

## Exportar

- Nos detalhes: **Relatório desta demanda · HTML / texto**.
- Na lista: **Relatórios**, selecione pessoa, Semana ou Mês e uma data de referência.
- Na visão geral: **Relatório semanal** ou **Relatório mensal** gera o HTML da pessoa conectada.
- Na janela de relatórios: **Consultar fechamentos de sexta-feira** permite salvar um relatório semanal arquivado em HTML.
- Na central **Relatórios e histórico**, use **Novo semanal**, **Novo mensal** ou **Fechamentos de sexta**.
- Em **Pasta dos relatórios → Escolher pasta**, defina o destino padrão. A preferência é local por conta Google e também pode ser alterada no gerador.
- Escolha **Gerar e salvar HTML** ou **Gerar e salvar texto**. Com uma pasta definida, o arquivo vai diretamente para ela; nomes repetidos recebem um número para preservar os arquivos anteriores. Sem pasta padrão, uma janela permite escolher o destino a cada exportação.

Os arquivos salvos entram automaticamente em **Meus relatórios**, com busca, filtros e favoritos. **Adicionar arquivo** inclui relatórios antigos em HTML, texto ou PDF. **Localizar arquivo** corrige caminhos movidos e **Mostrar pasta** abre sua localização. A biblioteca e a preferência de pasta não são compartilhadas entre computadores. **Dados da planilha** preserva a consulta anterior das tabelas históricas.

A semana fecha às sextas-feiras, 18h em São Paulo; o mês segue o calendário. O fechamento automático arquiva um relatório por pessoa antes de reiniciar os indicadores semanais. Demandas abertas, lançamentos e totais mensais permanecem. Datas de conclusão usam America/Sao_Paulo. O Executor consulta apenas seu desempenho; o Account, o próprio e o de seus Executores; o Supervisor, o time. Ser Admin ou Master, isoladamente, não concede acesso operacional a todos os relatórios.

O HTML funciona sem internet, adapta-se ao celular, permite buscar lojas, expandir metas e imprimir ou salvar em PDF pelo navegador. Nomes, observações e demais textos são tratados como conteúdo, sem executar HTML inserido pelo usuário. Os relatórios usam o nome de exibição do perfil; não exportam o e-mail da pessoa.

**Produção semanal** soma lançamentos válidos pelo horário em que foram registrados, dentro do ciclo entre sextas-feiras às 18h. **Produção mensal** usa a data realizada informada. **Metas** consideram demandas com prazo naquele período e o progresso acumulado até o último dia. Esses dois recortes são separados: um lançamento da semana pode pertencer a uma demanda com prazo no mês seguinte. Os fechamentos automáticos preservam a fotografia gerada no momento; relatórios manuais exibem as metas e situações atuais. Conclusões usam a data real de conclusão da demanda atualmente concluída.

O relatório mostra até 200 lançamentos detalhados, avisando se houver mais; os totais incluem todos. Até 10.000 demandas visíveis são suportadas por relatório. Os arquivos ficam no local escolhido e devem ser compartilhados de acordo com as regras da empresa.

Estes registros não consultam a API do TikTok Shop e não gravam automaticamente na planilha Google. O serviço central mantém os lançamentos e a demanda; a equipe informa os números realizados.

Exemplo com dados fictícios: `materiais/demonstracoes/Relatorio-desempenho-exemplo.html`.

## Ativação técnica

O serviço Neon de produção possui as tabelas `quick_actions` e `weekly_reports`.
O gatilho `econtrol-weekly-close` usa `0 21 * * 5` em UTC e gera os fechamentos
sem depender do computador do usuário. A função verifica a entrega do Neon,
guarda cada relatório uma vez por pessoa e protege a leitura pelo time e cargo.
Os nomes técnicos `InfoNext` do manifesto e a chave de assinatura permanecem
para preservar a compatibilidade das instalações anteriores.

## Verificações

`node --test test/*.test.mjs` na pasta `collaboration_neon` cobre hierarquia, escopo, metas, repetição de requisições, estornos, checklist e relatórios. O script `verify-production-postgres.mjs` valida também PostgreSQL real em schema sintético na branch de testes, com verificação explícita do host; não usa a produção. A conexão temporária não acompanha o código.

`.venv/Scripts/python.exe -m pytest tests/test_performance_reports.py -q` verifica exportações, quantidades e proteção contra HTML injetado. `tests/test_production_ui_hidden.py` exercita criação, produção, conclusão, estorno, metas e exportação nas duas paletas com serviço HTTP local e todas as janelas ocultas. `node scripts/verify_performance_html.mjs` confere busca, impressão e ausência de transbordamento a 390 e 1440 px usando um navegador headless isolado.
