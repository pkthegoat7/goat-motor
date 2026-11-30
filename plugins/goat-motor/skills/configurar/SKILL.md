---
name: configurar
description: Configura este PC para o goat-motor. Define o modelo principal como opusplan (Opus planeja, Sonnet executa) e os modelos reserva para erro técnico, e confere a instalação. Use quando o usuário pedir para configurar, ativar ou conferir o goat-motor.
---

1. Leia `~/.claude/settings.json` (crie `{}` se não existir).
2. Defina `"model": "opusplan"` e, se não existir, `"fallbackModel": ["sonnet", "haiku"]` (troca automática quando o modelo está sobrecarregado ou fora do ar). Mostre os valores antigos ao usuário antes de trocar. Não mexa em mais nada.
3. Rode `claude plugin list` e confirme que `goat-motor` aparece habilitado.
4. Diga ao usuário, em poucas linhas:
   - reiniciar o Claude Code para valer;
   - **Shift+Tab → plan mode** para o Opus planejar; fora dele quem executa é o Sonnet;
   - os ajudantes são `goat-motor:rapido` (Haiku), `goat-motor:executor` (Sonnet) e `goat-motor:especialista` (Opus);
   - para atualizar o motor: `claude plugin marketplace update goat-motor` e depois `claude plugin update goat-motor@goat-motor`.
