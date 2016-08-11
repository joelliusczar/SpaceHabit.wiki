### Monsters:
_Monster database table_
Monsters should not have their own database table -> Stop trying to introduce logic that involves theme getting saved
Consider removing existing unused logic designed for such purposes. A lot of it may be in super classes and impractical to remove.

_Attack and defense_
For now, I'm just going to have the monster's lvl used in the calculations for how much damage the monster can do and recieve.

_dropped gold_
This is just going to stay as a constant 1 rather than scale with the monster's lvl; because otherwise, some of the psychological rewards will become trivial to buy since their costs are manually entered by the user.