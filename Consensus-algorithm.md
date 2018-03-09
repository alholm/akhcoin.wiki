**Draft**

Why DPoS? - not interesting, plain PoS - too simple, XRP?
Round-based voting or permanent? How to determine timeslot?

Verification: performance/invalid blocks. What if Block is Late? Preprocess before broadcasting? - takes time
Producer fraud: lets imagine producer created fork. He could change only his blocks, but hashes of next blocks will changes and their signatures will not be valid

Minor forks/longest chain - does it mean just ignore previous blocks?
Switching to the longest chain - how to recalculate accounts balances and poll state? What to do with pools?
Attacks: more frequent blocks than period blocks in fork - [solution] check distance between blocks produced by same guy - must equal round time. 