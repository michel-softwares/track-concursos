# Changelog

## [1.0.5] - 2026-05-27

### Added
- Página inteira de Editais Premium em `www/editais_premium.html`.
- Catálogo premium consumindo `https://raw.githubusercontent.com/michel-softwares/Editais-Premium/main/catalog.json`.
- Instalação automática de edital premium com `CT.importarConcurso()`.
- Importação manual movida para `.manual-top` dentro do cabeçalho da vitrine.
- CTA `.request-top` abre `requestModal` para solicitar edital ausente via WhatsApp ou cópia de e-mail.
- `requestModal` exibe o telefone `(89) 98138-3459`, copia `michel.araujo.py@gmail.com` e usa mensagem automática com `Concurso/cargo`.
- Cache local do catálogo premium em `ct_premium_catalog_cache_v1`.
- `salarySelect`, `extractSalaryFromText()` e `salaryValue` permitem ordenar editais premium por remuneração do maior para o menor.
- `manualDropZone`, `readManualJsonFile()` e `setManualFileLoaded()` permitem carregar Edital Premium manual arrastando um `.json` para a vitrine.
- `buildPainelGroupScoreHtml()` exibe no Painel da Prova da Dashboard as questões do bloco, regra de peso/pontuação e nota mínima.
- Para CESPE/CEBRASPE, `buildPainelGroupScoreHtml()` omite `+1/-1` e mantém apenas questões, pontos e mínimo.
- `infoVagas`, `a_vagas` e `r_vagas` passam a salvar texto livre; `infoLinkEdital` abre o link com `Ctrl + clique`.
- Cards premium com imagem PNG sem corte, filtros por nível/banca e busca textual.
- Detalhes expansíveis dentro do card premium.
- Card premium inteiro dispara `toggleDetails()` e os botões usam `event.stopPropagation()` para evitar fechamento acidental.
- Botão `Instalar` usa `installStage` para exibir progresso visual da instalação em etapas.
- Classe `stage-installed` aplica gradiente verde no botão de instalação concluída.
- `markPremiumInstalled()` salva `premiumCatalogId`, `premiumFileUrl` e `premiumCatalog` no concurso importado.
- `isItemInstalled()` reconhece editais já instalados por metadados premium e por fallback de nome/banca/cargo.
- `openInstalledNotice()` exibe modal para editais já instalados, com fechamento por `Esc`, clique fora e histórico do navegador.
- `showSuccess()` acrescenta `Bons estudos!` ao aviso de instalação premium concluída.
- `buildPremiumTags()` centraliza a exibição das tags dos cards premium.
- `normalizePremiumTag()` remove `Atualizado`, troca `edital pronto` por `Edital Verticalizado Completo` e marca `Materiais Linkados` como dourada.
- `parseExamDate()`, `extractExamDateFromText()` e `hydrateExamDates()` geram tag de pós-edital com dias restantes e data da prova a partir do catálogo ou `.txt`.
- `buildExamDateTag()` passa a exibir aviso de prova já realizada quando a data fica negativa.
- `extractLevelFromText()` lê escolaridade/requisitos do `.txt` e atualiza `item.level` durante a hidratação dos detalhes premium.
- Preparação para carregar `detalhes.txt` na mesma pasta do JSON/imagem do edital.
- Fallback para carregar `.txt` na pasta do edital quando `detalhes.txt` não existir.
- Importação manual por JSON mantida como fallback na página de Editais Premium.
- Materiais de estudo com nomes personalizados, logos de Qconcursos/YouTube e adição em sequência.
- `isEstrategiaUrl()` detecta `estrategiaconcursos.com.br` e usa `assets/material-logos/estrategia.png` nos materiais.
- CSS dos chips e do modal de materiais aumenta os logos para 150% e ajusta os containers para evitar corte.
- Logos de materiais usam `draggable=false` e `clearMaterialDragVisualState()` limpa estados `dragging/drag-over` presos.
- `.material-logo-img` bloqueia o drag nativo apenas nos logos; `.materials-modal-item` continua arrastável para reordenar materiais.
- `autoSalvarNomeMaterialPopup()` salva alterações no nome do material com debounce e remove a necessidade do botão `Salvar` por linha.
- Gerenciador de materiais com abrir, editar, excluir, marcar estudado/assistido e arrastar para reordenar.
- Estatísticas opcionais de páginas lidas em PDF/livro e minutos assistidos de videoaulas.
- Integração dessas métricas em lançamentos manuais, cronômetro livre, regressivo e ciclo de estudos.
- `selectedStudyTargetIsDone()` evita exibir a pergunta de conclusão quando o tópico/subtópico já está marcado como estudado.
- `readStudyStatus()` ignora o status quando a caixa de conclusão está oculta, evitando registrar progresso duplicado.
- `updateStudyStatusBox()` passa a pré-selecionar `estudado` quando a pergunta de conclusão estiver visível.
- Cronograma Inteligente com onboarding progressivo, calendário agendado e popup detalhado por dia.
- Estudos de Hoje na Dashboard, com cronômetro livre iniciado a partir do tópico do cronograma.
- `botaoCronometroLivreHtml()` e `iniciarCronometroLivreItem()` adicionam atalho discreto para cronômetro livre na aba da matéria.
- `iniciarCronometroRevisao()` adiciona o mesmo atalho nos cards da aba Revisões, reaproveitando `openFreeTimerPreset()`.
- Atalhos usam `&#9201;&#65039;` para exibir o emoji de cronômetro sem depender da codificação do arquivo.
- Estado de progresso `Estudando` para tópicos iniciados e não finalizados.
- Estatísticas de fim de ciclo com meta, carga estudada, comparações e histórico salvo.
- Nova regra de evolução de faixa por conclusão de edital.
- Registro de jornada até a Faixa Preta para análises futuras.

### Changed
- Botão `Importar Edital Premium` virou `Editais Premium` e navega para página própria.
- Biblioteca premium deixou de usar painel lateral de detalhes; detalhes agora expandem no card.
- Cards premium usam largura fixa alinhada à capa PNG para favorecer grade de 3 ou 4 colunas.
- Detalhes premium agora mostram o conteúdo completo do `.txt`, sem repetir banca, nível, ano e atualizado.
- Removidos WhatsApp e e-mail da área expandida do card premium.
- Cards premium usam o nome da pasta como fallback quando `titulo` e `orgao` vierem vazios no catálogo.
- `QUEST` mudou para `Caderno de Questões`.
- `VIDEO` mudou para `Videoaula`.
- `Adicionar outro` mudou para `Adicionar em sequência`.
- `Reiniciar ciclo` mudou para `Iniciar Próximo Ciclo`.
- Mensagem de ciclo concluído passou a orientar o usuário a conferir estatísticas antes de iniciar novo ciclo.
- Sequência diária usa singular/plural mais natural: `1 dia de estudo` e `X dias de estudos seguidos`.
- Prioridade do Cronograma Inteligente usa rótulos textuais em vez de números crus.
- Onboarding do Cronograma Inteligente revisado com textos completos para `Cronograma Agendado` e `Ciclo de Estudos`.
- Estimativa do Cronograma Inteligente começou a migrar para lógica por tópicos/subtópicos, peso e rotina.
- Ícone da Faixa Preta recebeu contorno/brilho para contraste no modo escuro.
- Mensagem da Faixa Preta passou a destacar a graduação máxima.

### Fixed
- Caracteres quebrados nas estatísticas do ciclo.
- Layout das caixas de métricas opcionais nas sessões.
- Atalhos de `Esc` e voltar do mouse no popup de Materiais de Estudo.
- Alinhamento dos botões no popup de materiais.
- Overflow quando havia muitas videoaulas ou materiais vinculados.
- Botão de materiais sem item vinculado agora mostra apenas `+`.
- Persistência do Cronograma Inteligente após fechar e reabrir o app.
- `applySidebar()` do Cronograma Inteligente passou a renderizar o estado pré-edital/cobertura igual às demais abas.
- Teste de aviso de atualização concluído e versão restaurada para `1.0.5`.
- Botão `Atualizar` em `www/editais_premium.html` limpa `detailsCache`, estado de carregamento e cache local do catálogo antes de buscar novamente.
- `applyCatalog()` deixou de selecionar automaticamente o primeiro edital.
- Grade premium usa `align-items: start`; o card mantém slots internos padronizados e detalhes expandidos não esticam cards vizinhos.
- Removido `window.scrollTo()` do sucesso de instalação/importação premium para preservar a posição do usuário na vitrine.
- Botão `Instalado` permanece clicável e chama o aviso em vez de reinstalar ou ficar desabilitado.
- `.hero-side` usa `align-items:flex-start` e `.hero-summary` tem largura própria para evitar cards de métrica esticados.
- `.hero-right` agrupa indicadores e CTA de solicitação em duas linhas no topo da vitrine premium.
- `canonicalLevel()`/`canonicalNivelPremium()` mantêm níveis internos sem acento e exibem `Nível Médio/Superior/Fundamental`, inclusive para valores antigos como `MÃ©dio`.

### Planned
- Criar e preencher `detalhes.txt` nos novos Editais Premium com remuneração, banca, vagas, taxa, prova e critérios.
- Evoluir filtros da biblioteca premium com metadados mais detalhados.
- Refinar reprogramação do Cronograma Inteligente por atraso, adiantamento, revisões e simulados.
- Fortalecer análise de tópicos/subtópicos para indicar foco, lapidação e revisão corretiva.
- Criar estatísticas históricas de ciclo e jornada até a Faixa Preta.
