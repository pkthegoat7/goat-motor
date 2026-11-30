# goat-motor

Motor de orquestração para o Claude Code: **Opus planeja, Haiku e Sonnet executam, e o Opus entra só no que for difícil**, para fazer projetos gastando menos tokens.

| Peça | Modelo | Para quê |
|---|---|---|
| Modo plano (`opusplan`) | Opus | Planejar e dividir em passos |
| Sessão normal | Sonnet | Executar e conversar |
| `goat-motor:rapido` | Haiku | Buscas, resumos, rodar build/testes, edições mecânicas |
| `goat-motor:executor` | Sonnet | Implementar passos do plano |
| `goat-motor:especialista` | Opus | Arquitetura, bugs difíceis, segurança, dados |

As regras de quando delegar entram sozinhas no começo de cada conversa (hook `SessionStart`).

## Instalar num PC novo

Peça ao Claude Code: **"instala o motor do github pkthegoat7/goat-motor"**. Ou rode:

```bash
claude plugin marketplace add pkthegoat7/goat-motor
claude plugin install goat-motor@goat-motor
```

Depois, dentro do Claude Code, rode `/goat-motor:configurar` (define `opusplan`) e reinicie.

> Repositório privado: o PC precisa estar logado no GitHub (`gh auth login` + `gh auth setup-git`).

## Instruções para o Claude (ao instalar)
1. Rode os dois comandos acima. Se falhar por autenticação, peça ao usuário para rodar `! gh auth login` e `! gh auth setup-git`.
2. Rode a skill `goat-motor:configurar` (ou faça os passos dela).
3. Se existirem `~/.claude/agents/rapido.md`, `executor.md` ou `especialista.md` soltos, avise que duplicam o motor e ofereça removê-los.

## Atualizar
```bash
claude plugin marketplace update goat-motor
claude plugin update goat-motor@goat-motor
```
