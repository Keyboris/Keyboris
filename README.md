```console
$ whoami
ivan yaretskyi · cs @ brunel university london · london

$ cat ~/.interests
universal artificial intelligence   aixi, solomonoff induction, kolmogorov complexity
binary analysis                     pe internals, static malware features
game-tree search                    minimax, alpha-beta, quiescence

$ cat ~/.now
writing the expectimax planner that turns aixi's predictor into an agent
```

```console
$ ls ~/projects
```

**[aixi](https://github.com/Keyboris/aixi)** · `python` · no deps\
AIXI*tl* from scratch: turing machine → encoder → UTM → bounded Kolmogorov complexity → action-conditional Solomonoff predictor, tested on toy environments.

**[pe-parser](https://github.com/Keyboris/PE-parser)** · `python` · stdlib only\
Parses Windows PE files without `pefile` and extracts ML features for malware detection: headers, section entropy, suspicious imports in 10 categories, embedded strings.

**[chess](https://github.com/Keyboris/Chess)** · `c#` · gtk#\
A chess engine with a GUI. It implements the full rules and uses alpha-beta search, quiescence search, MVV-LVA move ordering and midgame/endgame piece-square tables.

```console
$ echo $STACK
python  c#  Java  TypeScript  Node
```
