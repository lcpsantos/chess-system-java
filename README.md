# ♟️ Chess System Java

Jogo de xadrez completo desenvolvido em **Java (JDK 17)** para execução em terminal, estruturado com foco em **Programação Orientada a Objetos (POO)**, arquitetura em camadas e programação defensiva.

---

## 📋 Sobre o Projeto

O **Chess System Java** é uma aplicação de linha de comando que permite disputar partidas completas de xadrez para dois jogadores localmente. A interface utiliza códigos de cores ANSI para diferenciar peças brancas e pretas, destacar movimentos possíveis no tabuleiro e exibir o histórico de peças capturadas, turnos, xeque e xeque-mate.

---

## ✨ Funcionalidades

- **Tabuleiro 8×8 interativo no console** com coordenadas algébricas (`a1` a `h8`) e destaque visual dos movimentos válidos da peça selecionada.
- **Todas as peças e regras de movimentação**:
  - `K` — Rei (*King*)
  - `Q` — Rainha (*Queen*)
  - `R` — Torre (*Rook*)
  - `B` — Bispo (*Bishop*)
  - `N` — Cavalo (*Knight*)
  - `P` — Peão (*Pawn*)
- **Controle de turnos e capturas**: alternância automática entre `WHITE` e `BLACK`, contagem de turnos e listagem das peças capturadas por cor.
- **Xeque e Xeque-Mate**:
  - Impede que o jogador faça um movimento que coloque o próprio rei em xeque.
  - Detecta automaticamente situações de `CHECK!` e `CHECKMATE!`, declarando o vencedor ao final da partida.
- **Jogadas Especiais**:
  - **Roque (*Castling*)**: suporte ao roque pequeno (lado do rei) e roque grande (lado da rainha).
  - **En Passant**: captura especial de peão após avanço duplo do adversário.
  - **Promoção (*Promotion*)**: ao alcançar a última fileira, o peão pode ser promovido para Bispo (`B`), Cavalo (`N`), Torre (`R`) ou Rainha (`Q`).
- **Tratamento de exceções**: validações de posição, turno e jogadas inválidas por meio de exceções customizadas (`BoardException`, `ChessException`).

---

## 🏗️ Arquitetura e Estrutura do Projeto

O sistema é dividido em três camadas principais dentro de `src/`:

```text
src/
├── application/              # Interface de console e ponto de entrada
│   ├── Program.java          # Loop principal da partida e leitura de jogadas
│   └── UI.java               # Renderização do tabuleiro, cores ANSI e status da partida
├── boardgame/                # Camada genérica de tabuleiro (reutilizável)
│   ├── Board.java            # Matriz do tabuleiro e operações de posicionamento/remoção
│   ├── BoardException.java   # Exceções da camada de tabuleiro
│   ├── Piece.java            # Classe abstrata base para peças
│   └── Position.java         # Coordenadas de matriz (linha e coluna)
└── chess/                    # Camada de domínio e regras do xadrez
    ├── ChessException.java   # Exceções específicas das regras de xadrez
    ├── ChessMatch.java       # Motor da partida (turnos, xeque, xeque-mate, jogadas especiais)
    ├── ChessPiece.java       # Classe abstrata para peças de xadrez (cor e contador de movimentos)
    ├── ChessPosition.java    # Conversão entre notação de xadrez (a1–h8) e matriz
    ├── Color.java            # Enum das cores (WHITE, BLACK)
    └── pieces/               # Implementação dos movimentos de cada peça
        ├── Bishop.java
        ├── King.java
        ├── Knight.java
        ├── Pawn.java
        ├── Queen.java
        └── Rook.java
```

### Conceitos de POO Aplicados
- **Encapsulamento e Programação Defensiva**: validação de coordenadas e estados antes de alterar o tabuleiro.
- **Herança e Polimorfismo**: hierarquia `Piece` → `ChessPiece` → peças concretas, com sobrescrita do método abstrato `possibleMoves()`.
- **Separação de Responsabilidades**: a camada `boardgame` não conhece regras de xadrez, e a camada `chess` é independente da interface de terminal (`application`).
- **Tratamento de Exceções Personalizadas**: `ChessException` estende `BoardException`, propagando erros claros para a interface.

---

## 🚀 Pré-requisitos

- **Java JDK 17** ou superior instalado.
- Um terminal com suporte a **cores ANSI** (recomendado: **Git Bash**, **Windows Terminal**, terminal nativo do **Linux/macOS** ou console do **IntelliJ IDEA**).

> **Dica:** No Windows, evite o Prompt de Comando clássico (`cmd.exe`), pois os códigos de cores ANSI e de limpeza de tela podem não ser renderizados corretamente.

---

## ▶️ Como Executar

### 1. Clonar o repositório
```bash
git clone https://github.com/lcpsantos/chess-system-java.git
cd chess-system-java
```

### 2. Compilar o projeto
**Linux / macOS / Git Bash:**
```bash
javac -d bin src/boardgame/*.java src/chess/*.java src/chess/pieces/*.java src/application/*.java
```

**Windows (PowerShell):**
```powershell
javac -d bin src\boardgame\*.java src\chess\*.java src\chess\pieces\*.java src\application\*.java
```

### 3. Executar a aplicação
```bash
java -cp bin application.Program
```

### Executando pela IDE (IntelliJ IDEA)
1. Abra a pasta do projeto no **IntelliJ IDEA**.
2. Certifique-se de que o SDK do projeto está configurado para **JDK 17+**.
3. Execute a classe `application.Program`.

---

## 🎮 Como Jogar

1. Ao iniciar, o tabuleiro é exibido com as peças **brancas** em branco e as **pretas** em amarelo:
   ```text
   8 R N B Q K B N R
   7 P P P P P P P P
   6 - - - - - - - -
   5 - - - - - - - -
   4 - - - - - - - -
   3 - - - - - - - -
   2 P P P P P P P P
   1 R N B Q K B N R
     a b c d e f g h

   Captured pieces:
   White: []
   Black: []

   Turn: 1
   Waiting player: WHITE

   Source:
   ```
2. Em **`Source:`**, digite a posição da peça que deseja mover (ex.: `e2`) e pressione **Enter**.
3. O tabuleiro será redesenhado destacando em **azul** todas as casas válidas para aquela peça.
4. Em **`Target:`**, digite a posição de destino (ex.: `e4`) e pressione **Enter**.
5. Caso um peão chegue à última fileira, escolha a peça de promoção digitando `B`, `N`, `R` ou `Q`.
6. A partida continua até que um dos jogadores aplique **Xeque-Mate**.

---

## 🛠️ Tecnologias Utilizadas

- **Java 17** (Java SE — sem dependências externas)
- **ANSI Escape Codes** para estilização e limpeza de tela no terminal
