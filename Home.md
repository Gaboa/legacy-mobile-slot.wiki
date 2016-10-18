# Monster Sushi.

## Бэк.
* Основной экран (3 х 5)
* 10 линий (без изменений)
* FS bonus (5 вариантов для разного количества выпавших скаттеров):
1. 1 скаттер - 'fsBonus1', multiplier = 1, fsCount = 5.
2. 2 скаттер - 'fsBonus2', multiplier = 2, fsCount = 8.
1. 3 скаттер - 'fsBonus3', multiplier = 3, fsCount = 11.
1. 4 скаттер - 'fsBonus4', multiplier = 4, fsCount = 14.
1. 5 скаттер - 'fsBonus5', multiplier = 5, fsCount = 17.
Feature: **Фри спины выпадают часто**
Feature: **Фри спины не добавляются**
Feature: **Множитель не изменяется**
Feature: **При каждой крутке мы выигрываем одну последнюю ставку**
* Символы: 8 основных, 1 джокер, 1 скаттер.
Feature: **Джокер и Скаттер только на основном экране**
* Восстановление сессии на фри-спинах.
* Восстановление сессии на основном экране, если не пришел "Ready", присылать последнюю крутку.

# Запросы

1 Initialize
* SessionID (Number int)
* Lines (String)
* PlayerState (Balance data and Saved Results)
* Wheels (Array 6 elements)
2 Roll
3 Ready
4 Logout
**При восстановлении сессий не восстанавливаются сессии которые вышли через логаут**

**TODO**
* Документация ошибок (что какая значит и что с ней делать).
* 