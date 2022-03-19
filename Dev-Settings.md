Given below are various settings that can be changed on your Dev instance and on Liantichess

## Adding/Removing Titles
To add titles Liantichess uses a private fork of [Liatomictitles](https://github.com/easychessanimations/liatomictitles). Instructions on how to use it is pretty simple and is given in the [repository's README](https://github.com/easychessanimations/liatomictitles/README.md). The repository will support Liantichess without any edits, but the documents title is `Liantichess Titles Manager`. So if you would like to change that (optional, not required) you could just make the following few changes to that repository:
1. Edit [Line 119 of the `index.html` file](https://github.com/easychessanimations/liatomictitles/blob/main/index.html#L119) to:
```html
    document.title = `Liantichess Titles Manager`
```
2. Edit [Line 91 of the `server.js` file](https://github.com/easychessanimations/liatomictitles/blob/ea22c1c2a4a0ee984f1ceab5aed2178f129530a6/server.js#L91) to:
```js
    console.log(`Liantichess titles listening at http://localhost:${PORT}`);
```

If you don't want to use this method to change titles, you could simply make the title changes in your db. To do it using Mongodb UI, go to your mongodb database page and click on `Browse Collections`.
![Browse Collections](https://user-images.githubusercontent.com/73843275/159110612-9d681512-bbc9-40ad-9cd7-dead63b069f1.png)
- now click on user
- now click edit icon on the players name that you want to add title 
- now add title: `"the title you want to give"` example, `title:"AGM"`
- now click on update document
- now go to your heroku page and restart all dynos 
 **done!**

## Running fairyfishnet
Running fairyfishnet includes games with AI (or game with Fairy-Stockfish) and Analysis of games on Liantichess

To run fairyfishnet, Liantichess uses a fork of [Pychess' fairyfishnet](https://github.com/gbtami/fairyfishnet) which you can find [here](https://github.com/TheYoBots/fairyfishnet). To set this up locally you need to locally set your `FERNET_KEY` and set `FISHNET_KEYS` to `"key": "username"` (example, `"mykeyname": "srimethan"`). Then type the following commands to start fishnet locally:
```
git clone --recursive https://github.com/TheYoBots/fairyfishnet.git
cd fairyfishnet
pip install -r requirements.txt
python fairyfishnet.py -k fishentkey --endpoint http://localhost:8080/fishnet/ # Replace 'fishnetkey' with your Fairyfishnet key, and replace 'http://localhost:8080/fishnet/' with your heroku appname if you are using heroku.
```

For [General Analysis](https://liantichess.herokuapp.com/analysis/antichess) Liantichess uses a fork of [fairy-stockfish.wasm](https://github.com/ianfab/stockfish.wasm) which you can find [here](https://github.com/ianfab/stockfish.wasm). This is directly added to the Liantichess repository so you well not need to seperately set this up.