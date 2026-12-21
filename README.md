# correleta

Roleta de paces para corrida. Defina um pace mínimo e um máximo, gire a roleta e descubra o pace do treino.

## Como usar

1. Abra o `index.html` no navegador (dois cliques no arquivo; não precisa de servidor).
2. Informe o **pace mínimo** e o **pace máximo** em `min/km`, no formato `mm:ss` (ex: `4:30`). Também aceita `430` ou `4.30`.
3. Escolha o **intervalo** entre as opções da roleta: 5 s, 10 s, 15 s, 30 s ou 1 min.
4. Clique em **GIRAR** e veja o pace sorteado.

Exemplo: de `4:30` a `6:00` com intervalo de 15 s, a roleta terá 4:30, 4:45, 5:00, 5:15, 5:30, 5:45 e 6:00.

## Detalhes

- A ordem dos campos não importa: o menor valor é sempre tratado como início da faixa.
- Se a faixa gerar mais de 40 opções, o intervalo é aumentado automaticamente e um aviso aparece na tela.
- Os últimos valores usados ficam salvos no navegador (`localStorage`).