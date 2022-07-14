# Known Issues

## I accidently quit to title or closed game after collecting an item and now I don't have that item and can't get it from the location again.
This typically happens when the game is stopped, either from a quit to title or a closing of the game itself, after you collect an item but before you save again. This happens because saves to the mod save are instant but the game itself is built to wait until the next save before committing your item collection.

As of v0.4.0 a change was made to help combat this situation. If this ever occurs to you, just close the game and reopen it. During the reopening of the game a check is done between the mod save and regular save for irregularities. You should be able to collect the item again after that.