# What is Java Chess?
Java Chess is a Chess game, implemented in the programming language Java. 
There shall be three game modes:
1. Local - Directly in the executed jar
2. LAN - In the local area Network
3. AI - Against an Artificial Intelligence

# Further technical intro:

We are not using pre defined Java-Chess movement packages. We calculate the possible moves based on the "Backgroundgrid". There has every meeple a pre defined value. E.g. The white pawn on a2 - 100.
The AI works with simple brood force - it calculates the best moves, a few steps ahead.
The algorithm is a better min max, which is called AlphaBeta.

Additional information will be added soon :)