Apart from the [main repository](https://github.com/SriMethan/Liantichess) Liantichess uses various other repositories too. The main repositories are given below:

1. [**gbtami/chessgroundx**](https://github.com/gbtami/chessgroundx) <br/> <br/>
A free/libre open source chess/chess variant UI developed for [pychess.org](https://pychess.org/). It targets modern browsers, as well as mobile development using Cordova. More info on features can be found [here](https://github.com/gbtami/chessgroundx#features). Chessgroundx is used for client side move generation and validation.

2. [**ianfab/Fairy-Stockfish**](https://github.com/ianfab/Fairy-Stockfish) <br/> <br/>
An engine that supports various Chess, Regional, Fairy, etc Variants. Used in move generation and validation (particularly [pyffish](https://pypi.org/project/pyffish/)).

3. [**ianfab/fairy-stockfish.wasm**](https://github.com/ianfab/fairy-stockfish.wasm) <br/> <br/>
To support [Analysis](https://liantichess.herokuapp.com/analysis/antichess) with [Fairy-Stockfish](https://github.com/ianfab/Fairy-Stockfish) for all [Liantichess Variants](https://liantichess.herokuapp.com/variants).

4. [**TheYoBots/fairyfishnet**](https://github.com/TheYoBots/fairyfishnet) <br/> <br/>
A fork of [fairyfishnet](https://github.com/gbtami/fairyfishnet) modified to support game analysis (`Request Computer Analysis`) for all Liantichess variants using [Fairy-Stockfish](https://github.com/ianfab/Fairy-Stockfish).

5. [**TheYoBots/liantichess-lobby-bot**](https://github.com/TheYoBots/liantichess-lobby-bot) <br/> <br/>
A fork of [pychess-lobby-bot](https://github.com/gbtami/pychess-lobby-bot) modified to support Liantichess. It is used to send messages between [Liantichess](https://liantichess.herokuapp.com/analysis) and [Discord](https://discord.gg/5qvjPQstKS) back and forth. It sends Tournament information, Liantichess lobby chat and Liantichess game seeks