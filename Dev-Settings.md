Given below are various settings that can be changed on your Dev instance and on Liantichess

## Adding/Removing Titles
To add titles Liantichess uses a private fork of [Liatomictitles](https://github.com/easychessanimations/liatomictitles). Instructions on how to use it is pretty simple and is given in the [repository's README](https://github.com/easychessanimations/liatomictitles/README.md). The repository will support Liantichess without any edits, but the documents title is `Liatomic Titles Manager`. So if you would like to change that (optional, not required) you could just make the following few changes to that repository:
1. Edit [Line 119 of the `index.html` file](https://github.com/easychessanimations/liatomictitles/blob/main/index.html#L119) to:
```html
    document.title = `Liantichess Titles Manager`
```
2. Edit [Line 91 of the `server.js` file](https://github.com/easychessanimations/liatomictitles/blob/ea22c1c2a4a0ee984f1ceab5aed2178f129530a6/server.js#L91) to:
```js
    console.log(`Liantichess titles listening at http://localhost:${PORT}`);
```

If you don't want to use this method to change titles, you could simply make the title changes in your db. To do it using MongoDb UI, go to your MongoDb database page and click on `Browse Collections`.
![Browse Collections](https://user-images.githubusercontent.com/73843275/159110612-9d681512-bbc9-40ad-9cd7-dead63b069f1.png)
- Now click on `user`.
- Then click on the edit icon on the players name that you want to add title.
- Now add title: `"the title you want to give"` example, `title:"AGM"`
- Next click on `update document`.
- Now go to your heroku app dashboard (Heroku UI) and restart all dynos and the added titles will be updated.

## Running fairyfishnet
Running fairyfishnet includes games with AI (or game with Fairy-Stockfish) and Analysis of games on Liantichess

To run fairyfishnet, Liantichess uses a fork of [Pychess' fairyfishnet](https://github.com/gbtami/fairyfishnet) which you can find [here](https://github.com/TheYoBots/fairyfishnet). To set this up locally you need to locally set your `FERNET_KEY` and set `FISHNET_KEYS` to `"key": "username"` (example, `"mykeyname": "srimethan"` so when running fairyfishnet change fishnetkey to mykeyname). Then type the following commands to start fishnet locally:
```
git clone --recursive https://github.com/TheYoBots/fairyfishnet.git
cd fairyfishnet
pip install -r requirements.txt
python fairyfishnet.py -k fishentkey --endpoint http://localhost:8080/fishnet/ # Replace 'fishnetkey' with your Fairyfishnet key, and replace 'http://localhost:8080/fishnet/' with your heroku appname if you are using heroku.
```

For [General Analysis](https://liantichess.herokuapp.com/analysis/antichess) Liantichess uses a fork of [fairy-stockfish.wasm](https://github.com/ianfab/stockfish.wasm) which you can find [here](https://github.com/ianfab/stockfish.wasm). This is directly added to the Liantichess repository so you well not need to seperately set this up.

## Heroku config vars
- `URI` : Set it to your app URL. Example: `http://appname.herokuapp.com`.
- `MONGO_HOST` : Set it to your mongo database URL. You will get this once MongoDb is up and running or if you are using MongoDb UI you will get this by following the instructions [here](https://github.com/SriMethan/Liantichess/wiki/MongoDb-UI).
- `DEV` : Set it false to remove `DEV` when running a Liantichess dev instance (on Liantichess this is anyways not seen).
- `FERNET_KEY` : Setup this if you want fairyfishnet. See [How to setup fairyfishnet](https://github.com/SriMethan/Liantichess/wiki/Dev-Settings/_edit#running-fairyfishnet) (Set `FISHNET_KEY` too).
- `ADMINS` : Set it to names of the players (seperated by a space) that you want to allow to make tournaments and to allow to mute chat. Example: `cFlour SriMethan`.
- `TOURNAMENT_DIRECTORS` : Set it to the names of players (seperated by a space) that that can make special games like host a game for others.