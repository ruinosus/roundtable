# roundtable

Uma skill só, `roundtable-member`: o protocolo de quem responde numa mesa redonda entre IAs (Claude.ai, ChatGPT, Codex). Quem modera pergunta, o dono decide no fim, os membros propõem.

O que a skill ensina: responder em blocos fixos (proposta, discordo de, detalhe, voto, três primeiras ações), rotular tudo que gerar como `ANEXO-N`, usar só o pacote de contexto da pergunta (nunca memórias pessoais), nunca inventar fato.

## Instalar

Claude Code: `/plugin marketplace add ruinosus/roundtable` e `/plugin install roundtable --marketplace ruinosus/roundtable`.

Claude.ai: Customize, Plugins, Add marketplace, `ruinosus/roundtable`, com "Sync automatically".

Codex: `codex plugin marketplace add ruinosus/roundtable` e `codex plugin add roundtable@roundtable`.

Licença MIT.
