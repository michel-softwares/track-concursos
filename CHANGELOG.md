# Changelog

## [1.0.5] - 2026-06-01

### Added
- Página inteira de Editais Premium, acessada pelo botão `Editais Premium` em Meus Concursos.
- Biblioteca de Editais Premium sincronizada com o catálogo online do GitHub.
- Instalação automática de Edital Premium: o app baixa o JSON por trás e cria o concurso no perfil ativo.
- Filtros da biblioteca premium por nível e banca, além de busca por concurso, cargo e órgão.
- Ordenação da biblioteca premium por salário, do maior para o menor, lendo a remuneração do catálogo ou do `.txt`.
- Cards de Edital Premium com capa PNG em destaque, mantendo a imagem inteira, sem corte ou distorção.
- Botão `Detalhes` expansível dentro do próprio card do Edital Premium.
- Importação manual de Edital Premium movida para o topo da vitrine, em caixa compacta ao lado dos indicadores.
- Importação manual de Edital Premium agora aceita arrastar e soltar arquivos `.json` diretamente na caixa do topo da vitrine.
- Botão `Não achou seu concurso? Solicite agora` na vitrine premium.
- Popup de solicitação de Edital Premium com contato por WhatsApp ou e-mail e promessa de disponibilização em até 24h.
- Popup de solicitação exibe o número do WhatsApp, copia o e-mail de contato ao clicar e usa mensagem automática sem o campo banca.
- Cards de Edital Premium clicáveis para abrir ou fechar os detalhes sem depender apenas do botão.
- Botão de instalação com etapas em tempo real: baixando, download completo, instalando e instalado.
- Estado `Instalado` do botão de instalação fica verde para reforçar confirmação visual.
- Concursos instalados pela biblioteca premium agora recebem metadados do catálogo para o Track reconhecer que já estão instalados.
- Clique no botão verde `Instalado` abre um aviso explicando que o edital já existe no perfil atual.
- Aviso de instalação concluída do Edital Premium finaliza com `Bons estudos!`.
- Tags da vitrine premium padronizadas: `Nível Médio/Superior/Fundamental`, `Edital Verticalizado Completo` e `Materiais Linkados` em dourado.
- Tag de pós-edital com aviso, dias restantes para a prova e data da prova, calculada a partir da data no catálogo ou no `.txt`.
- Tag de pós-edital vencido avisa que a prova já aconteceu e sugere usar a estrutura como preparação para o próximo concurso.
- Nível do edital na vitrine premium agora também é inferido pela escolaridade descrita no arquivo `.txt`.
- Preparação para detalhes ricos em `detalhes.txt` na mesma pasta do JSON/imagem do edital.
- Leitura automática de detalhes premium também pelo arquivo `.txt` da pasta do edital.
- Materiais de estudo com nome personalizado e exibição do nome abaixo do ícone.
- Adição de vários materiais em sequência sem reabrir o popup a cada item.
- Gerenciador de Materiais de Estudo por tópico/subtópico.
- Edição, exclusão, abertura, marcação de concluído/assistido e reordenação por arrastar nos materiais.
- Métricas opcionais de sessão: páginas lidas em PDF/livro e minutos assistidos de videoaulas.
- Registro dessas métricas em sessões manuais, cronômetro livre, cronômetro regressivo e ciclo de estudos.
- Cronômetro agora reconhece tópicos/subtópicos já estudados e não pergunta novamente se o assunto foi concluído.
- Cronograma Inteligente abaixo do Dashboard, com escolha entre Cronograma Agendado e Ciclo de Estudos.
- Fluxo inicial em etapas para configurar Cronograma Agendado sem sobrecarregar o usuário.
- Calendário do Cronograma Agendado com dias clicáveis e popup detalhado do dia.
- Estudos de Hoje na Dashboard, com tópicos do cronograma e botão para iniciar cronômetro livre já configurado.
- Botão discreto para iniciar cronômetro livre diretamente em tópicos/subtópicos da aba da matéria e nos cards da aba Revisões.
- Atalho de cronômetro livre passou a usar ícone de cronômetro em vez de play.
- Estado de tópico `Estudando` para sessões iniciadas, mas ainda não finalizadas.
- Pergunta ao salvar sessão: concluir tópico ou continuar depois.
- Opção `Sim, concluir tópico` fica pré-selecionada quando a pergunta de conclusão aparece no cronometro.
- Estatísticas de fim de Ciclo de Estudos com carga estudada, meta, comparativos e tópicos para focar/lapidar.
- Histórico de ciclos preparado para análises futuras.
- Nova forma de subir de faixa ao concluir o edital.
- Registro de jornada até a Faixa Preta, preparando base para análises e Hall da Fama no futuro.
- Novo container estilizado **"Desempenho em questões"** (`.q-perf-box`) agrupando tags flutuantes como aproveitamento geral e das últimas questões.

### Changed
- `QUEST` virou `Caderno de Questões`.
- `VIDEO` virou `Videoaula`.
- Cadernos do Qconcursos usam o logo do Qconcursos quando o link for do Qconcursos.
- Materiais com link do `estrategiaconcursos.com.br` usam o logo da coruja do Estratégia Concursos.
- Logos dos materiais vinculados foram ampliados para 150% do tamanho anterior.
- Corrigido estado visual preso ao clicar/arrastar o logo de materiais no popup de materiais.
- Reordenação por arrastar dos materiais restaurada após limitar o bloqueio de drag apenas aos logos.
- Botão `Salvar` removido das linhas do gerenciador de materiais; nomes editados agora salvam automaticamente.
- Painel da Prova na Dashboard agora mostra a quantidade de questões do bloco junto da regra de peso/pontuação e nota mínima.
- Em blocos CESPE/CEBRASPE, o cabeçalho do Painel da Prova mostra apenas quantidade de questões, pontos e nota mínima.
- Campo `Quantidade de vagas` aceita texto livre, como `20 vagas imediatas + 50 CR`, no cadastro e nas informações do edital.
- Link do edital no card de informações abre com `Ctrl + clique`.
- Videoaulas usam o logo do YouTube como padrão visual.
- Botão `Adicionar outro` alterado para `Adicionar em sequência`.
- Botão `Reiniciar ciclo` alterado para `Iniciar Próximo Ciclo`.
- Texto do aviso de ciclo concluído alterado para `Confira suas estatísticas desse Ciclo de Estudos antes de iniciar um novo ciclo`.
- Texto de sequência diária simplificado para `1 dia de estudo` no singular e `X dias de estudos seguidos` no plural.
- Prioridade numérica do Cronograma Inteligente trocada por rótulos como Prioridade Máxima, Alta, Média e Baixa.
- Textos iniciais do Cronograma Inteligente revisados para explicar melhor Cronograma Agendado, Ciclo de Estudos, uso de dados do concurso e adaptação por atrasos/adiantamentos.
- Cronograma Agendado passou a considerar melhor a rotação de matérias, não apenas as matérias de maior peso.
- Estimativa do Cronograma Inteligente passou a caminhar para uma lógica baseada em tópicos/subtópicos, peso e rotina do aluno, em vez de depender só de horas.
- Cards de Edital Premium deixaram de usar painel lateral fixo e passaram a expandir detalhes dentro do próprio card.
- Detalhes do Edital Premium passaram a mostrar o conteúdo completo do arquivo `.txt`, sem repetir banca, nível, ano e atualização.
- Removidos os botões de solicitar edital e e-mail da área expandida do card premium.
- Layout da biblioteca premium expandido para 3 ou 4 colunas conforme o espaço disponível.
- Cards premium agora usam o nome da pasta como fallback quando o catálogo vier sem título/órgão.
- Ícone da Faixa Preta recebeu contorno/brilho para aparecer melhor no modo escuro.
- Mensagem da Faixa Preta alterada para `Você atingiu a graduação máxima. Parabéns pela disciplina!`.
- Rótulo de alerta `"Revisão Máxima"` renomeado para `"Revisão Sugerida"`.
- Painel de insights renomeado para `"Análise do Track Concursos"`.
- Nomenclatura de ritmo alterada de `"tópicos/dia"` para `"tópicos/dia de estudo"` para diferenciar ritmo de dias corridos.
- Unificação das métricas de simulação e do calendário principal em tempo real no modal de ritmo de estudos.

### Fixed
- **Isolamento de WebView2 UDF**: Corrigido o bug crítico de perda de dados movendo a pasta de dados do WebView2 para um subdiretório exclusivo (`webview_cache/EBWebView`), blindando as pastas `profiles/` e `backups/` de deleções automáticas de inicialização do motor de renderização.
- **Deadlock do Calendário**: Corrigida a restrição lógica consecutiva que causava deadlock e deixava tópicos pendentes fora do calendário. O streak agora atualiza corretamente em todos os dias de estudo ativo válidos.
- **Badge de Revisões**: Centralizado o cálculo e a atualização em tempo real de notificações de revisões pendentes no menu lateral para consistência entre as abas.
- **Ordem de Carregamento**: Ajustada a ordem de importação de scripts nas abas secundárias para que `data.js` execute antes de `nav.js`, mantendo as notificações de flashcards sincronizadas.
- **Ícone de Ajuda**: Corrigido o emoji da aba Ajuda em `cronograma_inteligente.html` para `❓`.
- Sidebar da Dashboard agora tem rolagem vertical em telas com pouca altura, mantendo menu, autoria e card do concurso acessiveis.
- Dashboard ganhou modo compacto inteligente para telas pequenas, realocando cronograma/ciclo/estudos do dia acima das matérias e organizando o Painel da Prova em coluna única.
- Calendário mensal do Cronograma Inteligente em modo agendado mantém os 7 dias alinhados em telas compactas, sem empilhar dias de forma irregular.
- Métricas passam a empilhar os painéis principais em uma coluna em telas pequenas, dando mais espaço aos gráficos e listas.
- Crédito `Desenvolvido por` no menu lateral alinha o logo Michel Softwares ao lado do texto.
- Janela do app deixa de voltar automaticamente para tela cheia ao navegar entre abas depois que o usuário redimensiona o programa.
- Logo Michel Softwares no crédito lateral foi ampliado em 50% mantendo o alinhamento ao lado do texto.
- Atalho `Espaço` do cronômetro livre iniciado por tópico/subtópico agora pausa ou retoma o timer sem reiniciar a sessão.
- Confirmações do cronômetro para descartar tempo e fechar timer em andamento voltaram a ter opção de nunca mais mostrar o aviso.
- Cards de `Estudos de hoje` exibem apenas a prioridade e agrupam as estatísticas de questões em uma caixa própria.
- Card lateral do concurso ganhou layout global fixo para manter logo, banca, cargo/salário e cobertura organizados em todas as abas, incluindo Ajuda.
- Flashcards, baralhos e histórico de revisão agora entram no backup do perfil e preservam dados legados da 1.0.4 durante a migração.
- Correção de caracteres quebrados em cards e estatísticas do ciclo.
- Organização das caixas de estatísticas opcionais lado a lado.
- Remoção de campos opcionais que não fariam sentido no popup de sessão.
- Popups de Materiais de Estudo agora respeitam `Esc` e botão voltar do mouse.
- Botões do popup de materiais alinhados de forma padronizada.
- Lista grande de videoaulas vinculadas não esconde mais ações importantes do tópico.
- Cronograma Inteligente agora persiste a escolha/configuração ao reabrir o app.
- Botão de material sem itens vinculados mostra apenas `+`, sem texto longo.
- Card lateral do Cronograma Inteligente agora respeita concursos pré-edital e mostra `PRE-EDITAL` com cobertura, em vez de cair em `dias para a prova`.
- Teste de aviso de atualização concluído e versão retornada para `1.0.5`.
- Botão `Atualizar` da biblioteca premium agora limpa o cache local e força nova leitura do `.txt`.
- Página de Editais Premium não abre mais com o primeiro card pré-selecionado.
- Cards premium da mesma linha agora mantêm altura uniforme para alinhar botões e bases.
- Detalhes expandidos do card premium não redimensionam mais os outros cards da mesma linha.
- Instalação de Edital Premium não força mais scroll automático para o topo da página.
- Botão premium permanece verde como `Instalado` quando o edital já existe no perfil atual.
- Botão `Instalado` deixou de ficar bloqueado sem resposta e passou a exibir popup informativo.
- Tag `Atualizado` removida dos cards premium para reduzir ruído visual.
- Indicadores `Editais` e `Filtrados` no topo da vitrine premium deixaram de esticar junto da caixa de importação manual.
- CTA de solicitação reposicionado abaixo dos indicadores `Editais` e `Filtrados` para aproveitar melhor a área do topo.
- Tags de nível da vitrine premium agora são normalizadas para `Nível Fundamental`, `Nível Médio` e `Nível Superior`, inclusive quando o catálogo/cache vier com caracteres quebrados.tais` e `Filtrados` para aproveitar melhor a área do topo.
- Tags de nível da vitrine premium agora são normalizadas para `Nível Fundamental`, `Nível Médio` e `Nível Superior`, inclusive quando o catálogo/cache vier com caracteres quebrados.

### Planned
- Preencher detalhes ricos dos novos Editais Premium via `.txt`, incluindo remuneração, banca, vagas, taxa, data da prova, estrutura da prova e critérios de eliminação.
- Melhorar a vitrine de Editais Premium com mais metadados para filtros futuros.
- Refinar o Cronograma Inteligente com revisão eficiente, reajuste automático por atraso/adiantamento e impacto de simulados.
- Evoluir as estatísticas de ciclo para comparar ciclos anteriores com mais profundidade.
- Criar análises futuras para identificar caminho até a Faixa Preta: questões, simulados, disciplina ou cobertura de edital.

## [1.0.4] - 2026-05-15

### Added
- Primeira organização de Meus Concursos em grupos de foco.
- Ferramentas e prompts para linkagem automática de PDFs por tópico/subtópico.

### Fixed
- Correções iniciais de estabilidade em cards, métricas e visualização lateral.

### Changed
- Cards de concursos com logos maiores, salário, cargo e contagem mais clara de tópicos/subtópicos.
- Métricas gerais com popup visual para gráficos e resumo de estudos.
