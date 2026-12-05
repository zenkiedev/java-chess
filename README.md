# XadrezJava

Jogo de xadrez em Java (console), com tabuleiro, peças e regras de movimento.

## Estrutura

- `src/application/` — ponto de entrada do jogo (`Program.java`) e interface com o usuário (`UI.java`).
- `src/boardgame/` — tabuleiro e peças genéricas.
- `src/chess/` — regras do xadrez.

## Como rodar

Compile os fontes e rode a classe principal:

```
javac -d bin src/application/*.java src/boardgame/*.java src/chess/*.java
java -cp bin application.Program
```

Ou abra o projeto no Eclipse e rode `application.Program`.
