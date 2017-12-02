# Текущая архитектура Битвы Роботов 
![](https://raw.githubusercontent.com/nkarulin/roboWars/master/images/roboUMLv1.png)

## Пример кода запуска
```java
public static void main(String[] args) throws InterruptedException {

        Robot robot1 = new MyRobot("Ivan", RobotColor.RED);
        Robot robot2 = new MyRobot("Dmitry", RobotColor.GREE);
        MyRobot robot3 = new MyRobot("Ignat", RobotColor.CYAN);

        Arena arena = new Arena(400, 400, 50);

        arena.addRobot(robot1, 1, 2);
        arena.addRobot(robot2, 100, 2);
        arena.addRobot(robot3, 200, 2);

        Java2DArenaDrawer arenaDrawer = new Java2DArenaDrawer(arena);

        while (!arena.isFinished()) {
            Thread.sleep(20);
            arena.tick();
        }

    }
```