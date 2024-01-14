## Constrained guesses (again)

For this section, the pattern matrix was computed from scratch.

- `AWSCX`🏹🤺💀💰🧙‍♂️

```
!python simulations.py --game-name dungleon --hard-mode

Distribution: [1, 67, 233, 87, 6]
Total guesses: 1212
Average: 3.0761421319796955
```

```
!python simulations.py --game-name dungleon --hard-mode --max-info

Distribution: [1, 67, 233, 87, 6]
Total guesses: 1212
Average: 3.0761421319796955
```

- `AWGOC`🏹🤺👺👹💰

```
!python simulations.py --game-name dungleon --hard-mode --flat-dist

Distribution: [1, 75, 212, 99, 7]
Total guesses: 1218
Average: 3.0913705583756346
```

- `MACFO`🧙‍♀️🏹💰🐸👹

```
!python simulations.py --game-name dungleon --hard-mode --look-ahead

Distribution: [1, 66, 174, 101, 46, 6]
Total guesses: 1325
Average: 3.3629441624365484
```

- `MGFSC`🧙‍♀️👺🐸💀💰

```
!python simulations.py --game-name dungleon --hard-mode --first-guess MGFSC

Distribution: [1, 56, 256, 73, 8]
Total guesses: 1213
Average: 3.0786802030456855
```

### The top first guesses

In summary:
1. `MACFO`🧙‍♀️🏹💰🐸👹
1. `AWSCX`🏹🤺💀💰🧙‍♂️
1. `MGFSC`🧙‍♀️👺🐸💀💰 (average<3.08) ⬅️ no 🏹 🤯
1. `MACOF`🧙‍♀️🏹💰👹🐸 (average>3.08)
1. `AWGOC`🏹🤺👺👹💰
1. `AWGCO`🏹🤺👺💰👹 (average<3.09)
1. `AWOCG`🏹🤺👹💰👺 (average>3.09)
1. `AWOGC`🏹🤺👹👺💰
1. `MACFG`🧙‍♀️🏹💰🐸👺 (average<3.10)
1. `WSGCO`🤺💀👺💰👹 (average>3.10) ⬅️ no 🏹 🤯
1. `AWSGO`🏹🤺💀👺👹 ⬅️ no 💰 🤯
1. `AWSOG`🏹🤺💀👹👺 ⬅️ no 💰 🤯
1. `AMFSO`🏹🧙‍♀️🐸💀👹 ⬅️ no 💰 🤯

In details:
- `MACFO`🧙‍♀️🏹💰🐸👹
```
Distribution: [1, 66, 236, 86, 5]
Total guesses: 1210
```

- `AWSCX`🏹🤺💀💰🧙‍♂️
```
Distribution: [1, 67, 233, 87, 6]
Total guesses: 1212
```

- `MGFSC`🧙‍♀️👺🐸💀💰
```
Distribution: [1, 56, 256, 73, 8]
Total guesses: 1213
```

- `MACOF`🧙‍♀️🏹💰👹🐸
```
Distribution: [1, 63, 238, 87, 5]
Total guesses: 1214
```

- `AWGOC`🏹🤺👺👹💰
```
Distribution: [1, 75, 212, 101, 5]
Total guesses: 1216
```

- `AWGCO`🏹🤺👺💰👹
```
Distribution: [1, 71, 219, 99, 4]
Total guesses: 1216
```

- `AWOCG`🏹🤺👹💰👺
```
Distribution: [1, 71, 217, 101, 4]
Total guesses: 1218
```

- `AWOGC`🏹🤺👹👺💰
```
Distribution: [1, 73, 213, 102, 5]
Total guesses: 1219
```

- `MACFG`🧙‍♀️🏹💰🐸👺
```
Distribution: [1, 61, 236, 91, 5]
Total guesses: 1220
```

- `WSGCO`🤺💀👺💰👹
```
Distribution: [1, 70, 222, 90, 11]
Total guesses: 1222
```

- `AWSGO`🏹🤺💀👺👹
```
Distribution: [1, 65, 228, 93, 7]
Total guesses: 1222
```

- `AWSOG`🏹🤺💀👹👺
```
Distribution: [1, 65, 228, 93, 7]
Total guesses: 1222
```

- `AMFSO`🏹🧙‍♀️🐸💀👹
```
Distribution: [1, 58, 241, 88, 6]
Total guesses: 1222
```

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

