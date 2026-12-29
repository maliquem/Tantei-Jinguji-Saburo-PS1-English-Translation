# Revisão de vozes do jogo inteiro (yume, tomoshibi)

Serve: achar o que só aparece lendo um personagem do começo ao fim. Cada cena já foi comparada com o japonês por outro agente; não refazer isso.
Pasta de trabalho: `C:\src\GameTranslation\projects\tantei-jinguuji`. Não alterar nenhum arquivo além do seu `achados_*.json`.

## Ler antes
1. `<jogo>/docs/traducao/biblia.md` (guia de prosa, vozes) e `<jogo>/docs/traducao/glossario.md`.
2. `<jogo>/docs/leitura/resumo.md` (trama).
3. Os arquivos da sua parte, em `<jogo>/traducao/vozes/`, do primeiro ao último, INTEIROS. Linha = `cena/caixa texto`; ` / ` = quebra de linha. `#J`, `#Y`, `#K`, `#M` = narração de Jinguji, Youko, Kumano, Miki. Cada arquivo cabe em uma leitura; se vier cortado, ler o resto com offset.

## Procurar
- Voz: fala que não parece da pessoa (formal demais, gíria que ela não usa, vocabulário de outro).
- Tratamento: a mesma pessoa chamada de formas diferentes pelo mesmo falante, sem motivo na trama.
- Termo: a mesma coisa (lugar, caso, objeto, cargo, droga, golpe) com nomes ingleses diferentes.
- Tempo verbal ou pessoa errados na narração; gênero ou sujeito trocado.
- Motivo recorrente que deveria ecoar e mudou de palavras.
- Fato que contradiz outra cena (idade, número, dia, quem fez).
- Inglês quebrado, traduzido ao pé da letra, aspas erradas, palavra repetida ou faltando, erro de digitação.

## Conferir cada achado no japonês antes de propor
- `python tools/passada_<jogo>.py le <cena> <de> <até>` mostra japonês e inglês (com `PYTHONIOENCODING=utf-8` e `PYTHONPATH=tools`). `grep` nas folhas mostra quantas vezes cada forma aparece.
- Se o japonês justifica a diferença, não é achado. Contradição que já está no original fica como está.
- Só propor quando o ganho for real. Gosto pessoal não conta. Frases de escolha entre duas formas boas: manter.

## Limites do texto novo
- Só letras ASCII e … ‘ ’ “ ” — é ¥. Manter marcas `{v}`, `{c1}`, `{c0}`, `{m}`, `{/m}`, `{d0}`, `{d2}`.
- Tamanho: igual ou menor que o atual, ou até 150 letras em `yume` e 110 em `tomoshibi`.
- Fala em várias caixas: abre “ em cada caixa, fecha ” só na última.

## Entregar
- `<jogo>/traducao/vozes/achados_<PARTE>.json` = `{"<cena>/<caixa>": {"antes": "texto atual", "fix": "texto novo inteiro", "motivo": "curto, com a evidência", "certeza": "alta|media"}}`.
- Mesmo problema em várias cenas: uma entrada por caixa.
- Dúvida que depende de outra parte do jogo ou de escolha da usuária: lista em `"_duvidas": ["..."]`, sem fix.
- Resposta final, até 12 linhas: quantas linhas leu, quantos achados, os 3 mais importantes, e o que NÃO conseguiu ler.
