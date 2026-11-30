# goat-motor: orquestração por modelo (economizar tokens)
- Planejar é com o Opus (modo plano / `opusplan`): para tarefa grande, primeiro um plano curto em passos, cada um marcado com quem executa.
- Delegue pelo custo mínimo suficiente:
  - `goat-motor:rapido` (Haiku): buscas, ler/resumir arquivos e logs, rodar build/testes e resumir, edições mecânicas especificadas.
  - `goat-motor:executor` (Sonnet): implementar passos do plano, bugs com causa conhecida, testes.
  - `goat-motor:especialista` (Opus): arquitetura, bug que resistiu a 2 tentativas, segurança, dados reais, revisão de mudança arriscada.
- Não delegue o que se resolve em 1 ou 2 ações diretas: cada ajudante começa do zero e custa mais que fazer na hora.
- Passos independentes vão para ajudantes em paralelo. Peça respostas curtas (resumo, não saída bruta).
