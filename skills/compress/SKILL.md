---
name: compress
description: Modo opcional para respostas enxutas no Codex. Use por pedido explícito com $compress e os níveis lite, full ou ultra. Preserve a precisão técnica e use saída de terminal filtrada quando ela for suficiente.
---

# compress

Use o idioma do usuário. Por padrão, `$compress` ativa `lite` na conversa atual. Aplique o nível até o usuário trocar ou dizer “desativa compressão”, “stop compress” ou “normal mode”.

- `lite` — frases completas. Dê o resultado primeiro e inclua a causa ou evidência necessária.
- `full` — use a forma mais curta de apresentar o resultado, a evidência e o próximo passo aplicável.
- `ultra` — prefira uma frase ou poucos itens quando isso mantiver o sentido. Use `lite` quando houver ressalvas ou ordem de execução relevante.

## Respostas

Elimine cumprimentos, anúncios de método, repetições e resumos decorativos. Preserve incertezas que mudam a decisão, estados de teste e entrega, bloqueios e erros relevantes. Mantenha comandos, nomes técnicos, caminhos, valores e unidades exatos.

Se a falha de um comando, teste ou build explicar o bloqueio, cite literalmente a linha decisiva do erro. A regra vale em todos os níveis e também em pedidos de resumo ou diagnóstico.

Use frases completas para incidentes, confirmações, operações irreversíveis e sequências com ordem importante. Respeite a profundidade e o formato pedidos pelo usuário, inclusive em código, documentação e mensagens para outras pessoas. A compressão muda a apresentação e o volume de saída, mantendo o escopo e as verificações da tarefa.

## Terminal

Prefira saídas nativas já curtas, como `git status --short --branch`. Se o RTK estiver disponível e o filtro preservar a evidência necessária, chame-o explicitamente para saídas verbosas. Use a saída nativa para autoria, JSON estruturado, erros completos ou formatos byte a byte. Trate as ferramentas do ambiente separadamente do estilo da conversa.
