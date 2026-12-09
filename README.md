# 井字遊戲（TicTacToe）

3×3 井字遊戲棋盤。可以在格子放入 `X` 或 `O`、判斷勝負或平手，並列印目前棋盤。這個專案沒有 `main` 方法，玩法規則由 `TicTacToe` 提供，JUnit 5 測試負責檢查結果。

## 目錄

```
.
├── .github/workflows/java-ci.yml   # push / pull request 到 main 時執行 mvn package 與 mvn test
├── .gitignore
├── README.md
├── pom.xml                         # 已有的 Maven 設定（Java 17、JUnit Jupiter 5.10.0）
└── src/
    ├── main/java/com/example/tictactoe/TicTacToe.java
    └── test/java/com/example/tictactoe/TicTacToeTest.java
```

套件名稱是 `com.example.tictactoe`，目錄與套件宣告一致，也對應 `pom.xml` 的 `groupId`（`com.example`）。`target/`、`out/`、`*.class` 是編譯產物，不放進版控。

## 各程式在做什麼

### TicTacToe

- 建立全空白的 3×3 棋盤。
- `set(row, col, player)`：在指定列、行放入 `X` 或 `O`（列與行都是 0 到 2）。成功回傳 `true`。該格已經有棋子時回傳 `false`，不覆蓋。位置超出範圍，或棋子不是 `X` / `O`，會丟出 `IllegalArgumentException`。每成功落下一子就會呼叫 `evaluate()`。
- `evaluate()`：同一橫列、直行或兩條對角線有三個相同棋子時，回傳 `X_WINS` 或 `O_WINS`。下滿 9 步仍沒有勝負時回傳 `DRAW`。其餘情況回傳 `CONTINUE`。
- `getWinner()`：有勝者時回傳 `X` 或 `O`，否則回傳空白字元。
- `printBoard()`：把棋盤印到標準輸出。

### TicTacToeTest

JUnit 5 測試，檢查下列情況：

- O 在第一橫列連成三子（`testOWins`）
- X 在主對角線連成三子（`testXWinsDiagonal`）
- 一組被預期為平手的落子（`testDraw`）
- 同一格不能再下（`testInvalidMove`）

`testDraw` 目前會失敗：那九步下完後，中間直行是三個 O，`evaluate()` 回傳 `O_WINS`，測試卻預期 `DRAW`。這是原本的測試資料與程式結果不一致，這次整理沒有改遊戲規則，也沒有改測試內容。

## 編譯與執行

在專案根目錄執行。`pom.xml` 把原始碼與目標版本設成 17，JDK 17 或以上即可。

先看編譯器版本，再只編譯遊戲類別：

```bash
javac -version
mkdir -p out
javac -d out src/main/java/com/example/tictactoe/TicTacToe.java
```

`TicTacToe` 沒有 `main`。下面這行會結束並說明找不到 main method：

```bash
java -cp out com.example.tictactoe.TicTacToe
```

用專案既有的 Maven 跑測試（與 GitHub Actions 相同）：

```bash
mvn test
```

沒有安裝 Maven 時，可用 JUnit Platform Console Standalone 1.10.0（對應 `pom.xml` 的 JUnit Jupiter 5.10.0；這個 jar 不在儲存庫裡）編譯並執行測試：

```bash
mkdir -p out
javac -cp junit-platform-console-standalone-1.10.0.jar -d out \
  src/main/java/com/example/tictactoe/TicTacToe.java \
  src/test/java/com/example/tictactoe/TicTacToeTest.java
java -jar junit-platform-console-standalone-1.10.0.jar execute \
  -cp out --scan-class-path
```
