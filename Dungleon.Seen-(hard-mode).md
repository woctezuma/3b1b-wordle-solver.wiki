## Constrained guesses

- `AMTOF`🏹🧙‍♀️🤡👹🐸

```
!python simulations.py --game-name dungleon --hard-mode

Distribution: [1, 68, 209, 75, 33, 8]
Total guesses: 1277
Average: 3.2411167512690353
```

```
!python simulations.py --game-name dungleon --hard-mode --max-info

Distribution: [1, 68, 209, 75, 33, 8]
Total guesses: 1277
Average: 3.2411167512690353
```

```
!python simulations.py --game-name dungleon --hard-mode --flat-dist

Distribution: [1, 68, 209, 74, 34, 8]
Total guesses: 1278
Average: 3.2436548223350252
```

- `AVCSS`🏹👨‍🌾💰💀💀

```
!python simulations.py --game-name dungleon --hard-mode --look-ahead

Distribution: [1, 68, 186, 102, 29, 8]
Total guesses: 1296
Average: 3.2893401015228427
```

## Unconstrained guesses

- `AWOCS`🏹🤺👹💰💀

```
!python simulations.py --game-name dungleon --hard-mode

Distribution: [0, 78, 270, 44, 2]
Total guesses: 1152
Average: 2.9238578680203045
```

```
!python simulations.py --game-name dungleon --hard-mode --max-info

Distribution: [0, 27, 296, 67, 4]
Total guesses: 1230
Average: 3.1218274111675126
```

```
!python simulations.py --game-name dungleon --hard-mode --look-ahead

This results in the same first guess. However, this is too slow to benchmark.
```

- `CEBSF`💰🟡🦇💀🐸

```
!python simulations.py --game-name dungleon --hard-mode --flat-dist

Distribution: [0, 57, 277, 57, 3]
Total guesses: 1188
Average: 3.015228426395939
```

