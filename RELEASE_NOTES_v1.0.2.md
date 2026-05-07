# Track Concursos v1.0.2

Atualizacao pequena focada em manutencao e fluxo de desenvolvimento.

## O que mudou

### Dev Tools liberadas

- O botao `DEV Tools: ON/OFF` foi liberado na tela `Meus Concursos`. Essa ferramenta habilita opções para importar e exportar Cards de Concursos com os links já linkados. Quem pretende compartilhar cursos com amigos o ideal é linkar seus materiais de um servidor online como Google Drive, pois se linkar materais do seu computador, eles quebrarão em outro PC.

### Meus Concursos em grupos

- A aba `Meus Concursos` agora separa concursos ativos em dois grupos: `FOCO TOTAL` e `NA MIRA`.
- Concursos em `FOCO TOTAL` aparecem acima e representam as prioridades atuais do usuário.
- Concursos `NA MIRA` ficam abaixo para oportunidades que o usuario quer guardar para focar no futuro.
- Os cards podem ser movidos e reorganizados entre os grupos por meio de clique + arrastar.
- A ordem escolhida fica salva nos dados do concurso.

### Bips confortaveis nos cronometros

- O cronometro regressivo agora toca um aviso sonoro curto quando chega a 00:00:00.
- O Pomodoro também ganhou bips.
- Cronometros regressivos iniciados pelo ciclo de estudos agora continuam rodando apos bater a meta; o tempo excedente aparece como extra e entra no total da sessao.
- O Pomodoro ganhou botao de reset total para descartar o ciclo atual e voltar direto ao ciclo 1.
- Os usuarios tambem podem abrir a configuracao do cronometro, carregar um MP3 proprio, testar o som, ajustar volume e voltar ao bip padrao.

### Painel da Prova

- O Painel da Prova ganhou o metodo `Media por areas (0-10)`, permitindo formulas como `MF = (Conhecimentos Gerais + 2x Conhecimentos Específicos) / 3` e calculo automatico preciso nos simulados.
- O Painel da Prova agora permite configurar nota minima por bloco e por materia. Ao realizar um simulado por notas abaixo das mínimas ele te mostra onde você reprovou.

### Bugs e correções

- Cards finalizados no ciclo de estudos continuam visualmente apagados, mas agora ficam opacos para esconder a linha pontilhada de rota que passava por trás deles.
- Simulados calculados automaticamente pelo Painel da Prova agora indicam reprovacao especifica quando o usuario fica abaixo da nota minima de um bloco ou materia.
