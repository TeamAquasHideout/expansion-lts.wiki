This page details different constants that have been renamed/redocumented as Expansion constinutes its development. This article's purpose is to act as a reference for future development of LTS.

### `include/constants/battle.h`
```
enum __attribute__((packed)) BattleTrainer
{
    B_TRAINER_0, //B_TRAINER_PLAYER as of 1.16
    B_TRAINER_1, //B_TRAINER_OPPONENT_A as of 1.16
    B_TRAINER_2, //B_TRAINER_PARTNER as of 1.16
    B_TRAINER_3, //B_TRAINER_OPPONENT_B as of 1.16
    MAX_BATTLE_TRAINERS,
};
```