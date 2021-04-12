res.py:
```
dino = '''
0000000000111111100
0000000001101111111
0000000001111111111
0000000001111111111
0000000001111000000
1000000001111111100
1000000011110000000
1100001111110000000
1110011111111100000
0011111111110100000
0000111111110000000
0000011101100000000
0000011000100000000
0000010000100000000
0000011000110000000
'''
dino_a = '''
0000000000111111100
0000000001101111111
0000000001111111111
0000000001111111111
0000000001111000000
1000000001111111100
1000000011110000000
1100001111110000000
1110011111111100000
0011111111110100000
0000111111110000000
0000011101100000000
0000011000100000000
0000010000110000000
0000011000000000000
'''
dino_b = '''
0000000000111111100
0000000001101111111
0000000001111111111
0000000001111111111
0000000001111000000
1000000001111111100
1000000011110000000
1100001111110000000
1110011111111100000
0011111111110100000
0000111111110000000
0000011101100000000
0000010000100000000
0000011000100000000
0000000000110000000
'''

cactus = '''
0000001100000
0000011110000
1100011110000
1100011110000
1100011110011
1100011110011
1100011110011
1100011110110
0110011111100
0011011110000
0001111110000
0000011110000
0000011110000
0000011110000
0000011110000
'''
```

main.py
```
from machine import Pin
from lib.sprite import Sprite
from lib.game import Game
from res import dino,dino_a,dino_b,cactus

btn = Pin(14, Pin.IN, Pin.PULL_UP)

class MyGame(Game):
    def __init__(self):
        super().__init__(width=128,height=32,scl=5,sda=4)
    # override    
    def on_player_collision_with_enemy(self,player,enemy):
        player.life-=1
        enemy.life-=1
    # override  
    def waiting_input_when_gameover(self):
        if btn.value()==0 and game.gameover==True:
            self.restart()

game = MyGame()

class Player(Sprite):
    def __init__(self):
        super().__init__(img=dino,x=0,y=16,vx=0,vy=0)
        self.time=0
    # override
    def update(self):
        # jump 
        if btn.value()==0 and self.vy==0 and game.gameover==False:
            self.vy=-3
            
        if self.y<=-20:
            self.vy=3
        if self.y>16:
            self.vy=0
            self.y=16
        super().update()
        self.time+=1
        if self.time % 2==0:
            self.setimg(dino_a)
        if self.time % 4==0:
            self.setimg(dino_b)
        if self.time % 40==0:
            game.add_enemy_sprite(Cactus())

player = Player()

class Cactus(Sprite):
    def __init__(self):
        super().__init__(img=cactus,x=128,y=16,vx=-5,vy=0)
    # override
    def update(self):
        if self.x<=-1*self.w:
            self.life=0
            game.score+=1
        super().update()

game.set_player_sprite(player)
game.add_enemy_sprite(Cactus())
game.start()
```