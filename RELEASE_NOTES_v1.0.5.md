# Changelog

## [1.0.5] - 2026-05-27

### Added
- Página inteira de Editais Premium com instalação automática pelo catálogo online.
- Filtros por nível e banca na biblioteca de Editais Premium.
- Ordenação por salário na biblioteca premium, do maior para o menor.
- Importação manual de `.json` em caixa compacta no topo da biblioteca premium.
- Importação manual também aceita arrastar e soltar o arquivo `.json` na caixa do topo.
- Solicitação de concurso ausente por WhatsApp ou e-mail direto da biblioteca premium.
- Contatos de solicitação exibem número/e-mail e o e-mail é copiado com um clique.
- Cards premium com capa PNG em destaque e detalhes expansíveis no próprio card.
- Cards premium clicáveis para abrir/fechar detalhes e botão Instalar com etapas em tempo real.
- Botão premium fica verde ao concluir a instalação.
- Editais premium instalados ficam reconhecidos como `Instalado` ao reabrir a biblioteca.
- Clique em `Instalado` mostra aviso de edital já presente no perfil.
- Aviso de instalação premium concluída ganhou a mensagem `Bons estudos!`.
- Tags premium padronizadas, incluindo destaque dourado para `Materiais Linkados`.
- Tag de pós-edital mostra dias restantes e data da prova quando o `.txt` informa a data.
- Quando a data da prova já passou, a tag muda automaticamente para aviso de prova encerrada.
- Vitrine premium agora lê `Escolaridade` no `.txt` para corrigir tags como `Nível Superior`.
- Leitura dos detalhes premium por `.txt` na pasta do edital.
- Materiais de estudo com nome personalizado, adição em sequência e gerenciador próprio.
- Marcação de material estudado/assistido, edição de links e reordenação por arrastar.
- Métricas opcionais de páginas lidas e minutos de videoaulas nas sessões de estudo.
- Cronograma Inteligente com configuração guiada, calendário agendado e Estudos de Hoje na Dashboard.
- Botão discreto para iniciar cronômetro livre direto da aba da matéria e da aba Revisões.
- Atalho de cronômetro livre usa ícone de cronômetro para ficar mais claro.
- Cronômetro não pergunta mais se concluiu um tópico/subtópico que já está marcado como estudado.
- `Sim, concluir tópico` passa a vir pré-selecionado ao salvar uma sessão do cronômetro.
- Estatísticas de fim de Ciclo de Estudos e histórico preparado para comparações futuras.
- Estado `Estudando` para tópicos iniciados, mas ainda não concluídos.
- Nova evolução de faixa por conclusão de edital e jornada até a Faixa Preta.

### Changed
- `QUEST` virou `Caderno de Questões`; `VIDEO` virou `Videoaula`.
- Cadernos do Qconcursos e videoaulas passaram a usar logos próprios.
- Links do Estratégia Concursos agora exibem o logo da coruja nos materiais vinculados.
- Logos dos materiais vinculados ficaram 150% maiores.
- Corrigido destaque azul preso ao clicar no logo de materiais no popup.
- Reordenação por arrastar dos materiais restaurada, mantendo os logos sem seleção visual presa.
- Botão `Salvar` removido do gerenciador de materiais; o nome do material salva automaticamente ao editar.
- Painel da Prova na Dashboard passou a exibir questões por bloco junto do peso/pontuação.
- Blocos CESPE/CEBRASPE no painel da Dashboard ficaram mais limpos, sem exibir `+1/-1` no cabeçalho.
- Quantidade de vagas agora aceita texto livre e o link do edital abre com `Ctrl + clique`.
- Prioridades do Cronograma Inteligente passaram de números para rótulos claros.
- Textos iniciais do Cronograma Inteligente ficaram mais explicativos para diferenciar Cronograma Agendado e Ciclo de Estudos.
- Botão `Reiniciar ciclo` virou `Iniciar Próximo Ciclo`.
- Biblioteca de Editais Premium deixou de ser popup e virou página completa.
- Detalhes premium agora exibem o texto completo do `.txt`, sem painel lateral e sem contatos dentro do card.
- Cards premium usam fallback pelo nome da pasta quando o catálogo vier sem título/órgão.
- Ícone da Faixa Preta recebeu contorno para melhor contraste no modo escuro.

### Fixed
- Caracteres quebrados em cards e estatísticas do ciclo.
- Layout das estatísticas opcionais nas sessões de estudo.
- Atalhos de `Esc` e voltar do mouse no popup de Materiais de Estudo.
- Overflow de muitos materiais/videoaulas vinculados a um tópico.
- Persistência da configuração do Cronograma Inteligente ao reabrir o app.
- Card lateral do Cronograma Inteligente agora exibe corretamente concursos pré-edital com cobertura.
- Versão retornada para `1.0.5` após teste do aviso de atualização.
- Sidebar da Dashboard agora tem rolagem vertical em telas com pouca altura, mantendo menu, autoria e card do concurso acessiveis.
- Atualização da biblioteca premium agora força nova leitura dos detalhes `.txt`.
- Cards premium deixam de abrir pré-selecionados e passam a manter altura uniforme na grade.
- Detalhes expandidos do card premium não aumentam mais a altura dos cards vizinhos.
- Instalação premium não puxa mais a página automaticamente para o topo.
- Botão verde de edital instalado não fica mais mudo/bloqueado sem feedback.
- Cards premium não exibem mais tag de atualização.
- Indicadores do topo da biblioteca premium voltaram a ter proporção compacta.
- CTA de solicitação fica abaixo dos indicadores no topo da biblioteca premium.
- Tags de nível da vitrine premium agora aparecem sempre como `Nível Fundamental`, `Nível Médio` e `Nível Superior`, corrigindo também valores antigos/cacheados com caracteres quebrados.

### Planned
- Detalhes ricos dos novos Editais Premium via `detalhes.txt`.
- Mais filtros e metadados para a biblioteca premium.
- Reprogramação mais inteligente do cronograma com atrasos, adiantamentos, revisões e simulados.
