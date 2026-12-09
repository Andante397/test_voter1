# Voter model in a maze (Pogosim)

Two random-walk strategies copy each other with the voter rule in a 5x5 maze
(generated with mazelib). An exit light is placed in one dead end.

Based on `examples/voter_model/main.c` from Pogosim (https://github.com/Adacoma/pogosim).

I changed 5 places from voter_model/main.c

change 1 & 2:add light detect section

change 3: change from 4 colors to another opinion（long/short way）

change 4: defination of different strategy : short way: moving 0.5-1s then changing direction; long way: moving 3-6s then changing direction

change 5: change the initial setting from random to equal setting
