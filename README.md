# homespire

AI models that play *Slay the Spire 2*, trained at home on one graphics card.

## Models

| Model | Plays | Win rate | Before (SpireNet v2.2) | Download |
|---|---|---|---|---|
| Silent Dread v1 | Silent, Dread mode | **45.7%** | 37.7% | [Release](https://github.com/autumnfallenwang/homespire/releases/tag/silent-dread-v1) |

Win rates are from 1,000 new Dread games per model, on the same seeds. The model plays without search and without save and reload, and it sees only what a player can see.

## How to use

1. Install [SpireAdvisor](https://github.com/YuuLuo/spire-advisor).
2. Download the `.pt` file and put it in SpireAdvisor's models folder. In the game, the "Open Models Folder" button opens it.
3. Start a Dread run with the Silent. With the model setting on "auto", SpireAdvisor picks this model by itself.

## Thanks

This builds on [SpireNet](https://github.com/YuuLuo/spirenet) and [SpireAdvisor](https://github.com/YuuLuo/spire-advisor) by YuuLuo.

## License

[MIT](LICENSE), the same as SpireNet.

This is a fan project. *Slay the Spire 2* belongs to Mega Crit, and no game files are included here.
