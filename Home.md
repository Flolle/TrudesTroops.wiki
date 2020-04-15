If you want to read up on the gameplay/rules of Trude's Troops, [check this wiki page](https://github.com/Flolle/TrudesTroops/wiki/Game-rules). It also contains a list of all cards and their abilities.


# Roadmap

A word of warning: Development of this game is purely a personal side-project, as such don't expect big goals or consistent updates. I work on it when have the time and feel like doing it.

Some goals right now:

- some clear "easy", "medium" and "hard" difficulty settings for the AI player; right now both the genetic and MCTS algorithms seem pretty hard to beat even with just half a second of calculation time
- making sure card balance is OK, maybe add more cards if I come up with good ideas
- a cleaner CLI
- a GUI; nothing fancy like the original Alice's Army UI, just something functional that's easier to use than the CLI by making card stats and abilities viewable at all times; probably Swing based, maybe JavaFX
- *not* planned: multiplayer, at least anything that runs over a network; I might add some sort of local hotseat multiplayer at some distant point, but that's only *possibly* on the table once I've run out of other things to do


# Trude's Troops' gameplay roots

If you've ever played [Kingdom of Loathing](https://www.kingdomofloathing.com/) in the last 10 years, you might be aware of a cool mini-game contained within it called [Alice's Army](https://kol.coldfront.net/thekolwiki/index.php/Alice%27s_Army) which sadly never saw any kind of updates or additions after its initial introduction. It can in some ways be considered ahead of its time, as it contains gameplay elements prominent in games of the [auto battler genre](https://en.wikipedia.org/wiki/Auto_battler).

Trude's Troops is very much based on the base mechanics of Alice's Army, however it does make quite a few changes of its own, the complete removal of all randomness being an obvious one.