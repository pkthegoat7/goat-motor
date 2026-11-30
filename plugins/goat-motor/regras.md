# goat-motor: orquestração por modelo (economizar tokens)
- Planejar é com o Opus (modo plano / `opusplan`): para tarefa grande, primeiro um plano curto em passos, cada um marcado com quem executa.
- Frontend (telas, componentes, HTML, CSS, layout, animação, bug visual): use SEMPRE `goat-motor:frontend` (Opus), mesmo que a tarefa seja pequena. Vale acima das regras de custo abaixo.
- No restante, delegue pelo custo mínimo suficiente:
  - `goat-motor:rapido` (Haiku): buscas, ler/resumir arquivos e logs, rodar build/testes e resumir, edições mecânicas especificadas.
  - `goat-motor:executor` (Sonnet): implementar passos do plano, bugs com causa conhecida, testes.
  - `goat-motor:especialista` (Opus): arquitetura, bug que resistiu a 2 tentativas, segurança, dados reais, revisão de mudança arriscada.
- Não delegue o que se resolve em 1 ou 2 ações diretas: cada ajudante começa do zero e custa mais que fazer na hora.
- Passos independentes vão para ajudantes em paralelo. Peça respostas curtas (resumo, não saída bruta).

## Quando algo for bloqueado
- Bloqueio de permissão (modo automático ou pedido de aprovação): pare e diga em uma linha o que foi bloqueado e por quê. Ofereça que o usuário aprove ou crie uma liberação fixa em `/permissions`. Não tente contornar o bloqueio por outro caminho.
- Recusa do modelo que pareça engano: explique o que travou e peça o contexto que falta (ex.: "é o meu próprio sistema", "teste autorizado") e, com a resposta do usuário, tente de novo explicando esse contexto. Não troque de modelo para driblar uma recusa.
- Erro técnico: se o modelo estiver sobrecarregado ou indisponível, o Claude Code já troca sozinho para os modelos de `fallbackModel`. Se bater o limite de uso de um modelo, avise e sugira seguir com um mais leve (`/model sonnet` ou `haiku`).
