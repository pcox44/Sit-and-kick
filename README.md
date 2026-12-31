# Sit and Kick

Patrick vs Jay around the Central Park loop, 16-bit style. Pick a runner, pick a distance from the mile to the marathon, and save something for the last 400.

**Campaign:** play as Patrick or Jay. Beat 8 bosses for their badges (each one adds kick fuel), then the Elite 4, then the Champion. Something else is waiting after that. Progress saves in your browser, separately for each runner.

**Kit Shop:** win coins, buy shoes, hats, shades, tops, shorts and snacks. Each runner also picks one of four specials before a race.

Everything is in `index.html`. Open it in a browser to play.

**Controls:** Up/Down change lane, Left/Right pace, Space timed step, X special, hold Z to kick (after halfway), P pause, M sound. Touch buttons appear on phones.

**To change race speeds:** edit the `DIST` table near the top of the script. The times are made-up park standards, not anyone's real times. Names and lines are in `WHO` and `SAY`, just below.

**To change bosses:** edit the `ST` list. `f` is a boss's speed against Patrick and Jay (1 = same speed), `dk` is how much slower their kick is, and `mv` is their special moves.

**To change gear or specials:** edit `SHOP`, `SPEC` and `QUIZ`. `EDGE` sets who is faster at each distance.
