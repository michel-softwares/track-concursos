# Track Concursos v1.0.3

Atualizacao pequena focada em ajustes de uso diario, metricas retroativas e acabamento visual.

## O que mudou

### Lancamentos retroativos

- Lancamentos manuais de horas e questoes agora permitem escolher a data do estudo.
- Se voce registrar hoje um estudo feito ontem, ele entra no dia correto nas metricas.
- O estudo semanal da Dashboard, o calendario/heatmap de metricas e o historico passam a respeitar a data informada.
- A contagem de semanas seguidas de estudo tambem passa a considerar atividades lancadas retroativamente.

### Flashcards

- Corrigido um bug visual em que a contagem superior de cards nao atualizava ao importar, criar ou excluir cards dentro de um baralho aberto.
- A aba lateral ja atualizava instantaneamente; agora a tela principal de Flashcards acompanha a mudanca sem precisar trocar de aba ou recarregar.

### Dashboard

- No estudo semanal, cada dia da semana agora mostra um resumo ao passar o mouse, com horas estudadas, questoes feitas, sessoes registradas e flashcards revisados naquele dia.
- Materias finalizadas manualmente no ciclo agora podem virar OK depois, quando novos lancamentos de estudo atingirem a carga horaria planejada.
- A frase motivacional da faixa agora e clicavel e pode ser personalizada por concurso, mantendo o texto de Josue como padrao.

### Popups e confirmacoes

- Confirmacoes nativas do navegador foram substituidas por modais modernos no estilo do Track Concursos.
- Acoes como excluir flashcards, simulados, revisoes, topicos, concursos, materiais, restaurar backup e descartar tempo de cronometro agora usam o novo visual padronizado.
- Os novos modais seguem o tema claro/escuro e usam botoes de acao mais claros para confirmar ou cancelar.

## Bugs e correcoes

- Corrigido o refresh parcial dos Flashcards apos importacao, criacao e exclusao.
- Corrigida a data fixa em lancamentos manuais de estudo e questoes.
- Adicionado resumo rapido por dia no estudo semanal da Dashboard, incluindo flashcards revisados.
- Corrigido o caso em que uma materia finalizada antes da meta nao recebia OK mesmo depois de atingir a carga horaria.
- Melhorada a consistencia visual de dialogos de confirmacao espalhados pelo app.
