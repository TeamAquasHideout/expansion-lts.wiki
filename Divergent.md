This article is meant to keep track of divergent [noun]s whose uses have drifted across Expansion versions.

# Multi Battle Party Indices
## 1.15
In a battle with two trainers on one side, player partner or opponentB occupy party indices 3-5 of gPlayerParty or gEnemyParty, respectively.

|Left Side| Right Side|
|:----:|:----:|
| opponentLeft(opponentA)<br>0-2| opponentRight(opponentB)<br>3-5 |
| playerLeft(player)<br>0-2| playerRight(player partner)<br>3-5 |

## 1.16
Starting in 1.16, with 12v12 support, each battler's party index is `0-5`.