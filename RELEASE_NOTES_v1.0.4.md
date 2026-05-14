# Track Concursos v1.0.4

Atualizacao focada em organizacao dos concursos, Flashcards, painel da prova, conforto de navegacao e polimento visual dos cards.

## O que mudou

### Meus Concursos

- A aba `Meus Concursos` agora separa concursos ativos em `FOCO TOTAL` e `NA MIRA`.
- Os cards ativos podem ser reorganizados arrastando pelo topo do card.
- A ordem e o grupo escolhido ficam salvos por concurso.
- Os logos dos cards foram alinhados pelo topo para evitar desalinhamento entre concursos com textos de tamanhos diferentes.
- O texto da faixa, como `Faixa Branca`, agora permanece em uma unica linha.
- O progresso dos cards agora mostra a amostragem de topicos e subtopicos, com porcentagem combinada do edital.
- Os cards agora exibem o salario abaixo do cargo, em fonte menor e com formato compacto para valores com adicionais.

### Sidebar do concurso

- O card lateral do concurso agora usa logo maior e consistente entre Dashboard, Metricas, Flashcards, Simulados, Revisoes e Materias.
- Abaixo da banca, o app passa a mostrar cargo e salario quando essas informacoes estiverem cadastradas.
- Salarios com adicionais mostram apenas o primeiro valor, seguido de `+...`.
- Removido o hifen antes do salario para melhorar a leitura em cards estreitos.
- O tooltip do card lateral foi atualizado para `Clique para ver ou editar informacoes sobre o concurso`.

### Flashcards

- A area de Flashcards foi integrada ao menu lateral e pode ser acessada a partir das demais abas.
- Flashcards agora abre direto dentro da Dashboard quando acessado pelo menu.
- Importacao aceita CSV e JSON no mesmo fluxo.
- Importador reconhece questoes comentadas vindas de formatos como NotebookLM, incluindo enunciado, dica, alternativas, gabarito e comentarios.
- O editor de questoes comentadas passou a separar alternativa e justificativa de cada alternativa.
- Adicionado banco de caracteres matematicos nos editores.
- A tela de estudo ficou mais confortavel para textos longos, sem cortar enunciados, alternativas ou comentarios.
- Questoes comentadas agora exigem escolha da alternativa antes do feedback e destacam gabarito correto e alternativa marcada.
- Baralhos podem ser sincronizados com topicos ou subtopicos do edital, criando acesso rapido pela aba da materia.

### Painel da prova

- O painel de prova passou a aceitar materias dentro de um bloco sem distribuicao fixa.
- Campos de questoes e peso aceitam marcadores `X` e `Y` quando o edital informa apenas o total do bloco.
- O simulado automatico calcula blocos agrupados pelo total de questoes e peso do bloco, preservando as materias vinculadas.
- Ajuste aplicado aos modos tradicional por peso, CESPE/CEBRASPE e media por areas.
- O fluxo `Dados do bloco` foi refinado para deixar campos desativados mais claros e evitar textos sensiveis quebrados.

### Dashboard e ciclo

- O bloco semanal da Dashboard ganhou graficos em formato doughnut para horas por materia e questoes certas/erradas.
- A tabela de materias do Dashboard agora mostra topicos e subtopicos separados no progresso de cada materia.
- O recorte semanal passou a usar semana fixa de domingo a sabado.
- O painel de Metricas ganhou o bloco `Estudos do dia`, com horas, questoes, sessoes e opcao de print.
- O card `Carga estudada / Meta do ciclo` agora abre um comparativo por materia do ciclo.
- O ciclo concluido deixou de reiniciar automaticamente e ganhou botao manual para reiniciar quando o usuario quiser.
- Materias ainda pendentes no ciclo ficam neutras; vermelho fica reservado para materias finalizadas abaixo da meta.

### Conforto e manutencao

- O app ganhou `DEV Tools: ON/OFF` na tela `Meus Concursos` para facilitar testes e manutencao.
- Adicionada checagem diaria de nova versao no GitHub, com cache para evitar consultas repetidas.
- Aviso de nova versao fica discreto abaixo do logo e pode ser dispensado por tag.
- Na aba `Revisoes`, clicar no nome do topico ou subtopico agora abre diretamente o item correspondente na aba da materia, ja expandido, centralizado e destacado.
- O botao lateral/atalho de voltar agora tenta fechar popups, modais, Flashcards, topicos abertos e outros estados internos antes de navegar para outra pagina.
- Snapshots de perfis ganharam politica de retencao automatica, preservando os mais recentes e amostras diarias.

## Bugs e correcoes

- Corrigido desalinhamento dos logos nos cards de concursos.
- Corrigida quebra indevida do texto `Faixa Branca`.
- Corrigido tamanho inconsistente do logo do concurso ao navegar para outras abas.
- Corrigida exibicao de salario composto no card lateral.
- Corrigido hifen indesejado antes do salario quando a linha quebra.
- Melhorada a consistencia visual entre cards da Dashboard e cards laterais das outras telas.
- Ajustadas validacoes e textos do painel da prova para blocos com materias sem distribuicao fixa.
- Corrigido o popup de revisao para exibir corretamente o nome de subtopicos ao revisar ou adiar.
- Melhorado o comportamento de voltar dentro de modais, Flashcards e estados internos do app.

## Validacoes

- Validacoes com Playwright para cards de concursos, logo lateral, tooltip e formatacao de salario.
- Validacoes com `node --check` nos arquivos JavaScript alterados.
- Deploy local executado com `deploy_installed.ps1`, publicando no app instalado e preservando os dados do usuario.
