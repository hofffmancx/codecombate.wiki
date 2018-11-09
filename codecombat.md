Welcome to the codecombate wiki!
codecombat: 
### part2- game develop 13/20
```
# 生成器会随时间生成敌人。
# 骷髅怪害怕发光石。

player = game.spawnPlayerXY("champion", 15, 35)
player.attackDamage = 60
player.maxSpeed = 8

game.addSurviveGoal()
game.addDefeatGoal()
game.spawnXY("x-mark-stone", 60, 35)
# 生成一个"生成器"
generator = game.spawnXY("generator", 20, 20)
# 生成一个"发光石"
generator.spawnType = "lightstone"
# 现在，通关你的游戏！
generator.spawnDelay = 3
````