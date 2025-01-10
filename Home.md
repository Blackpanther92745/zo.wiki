
import pygame
from pygame.locals import *
import random 

pygame.init()

#windos for the game
width=500
height=500
screen_size=(width, height)
screen= pygame.display.set_mode(screen_size)
pygame.display.set_caption('car game')

#color for car
gray = (100,100 ,100)
green =(76, 208, 56)
red =( 200, 0, 0)
white = (255, 255, 255)
yellow = (255,232,0)

#game setting
gameover = Flase
speed = 2
score = 0

#game loop
clock = pygame.time.clock()
fps = 120
runnig = True
while running:

    clock.time(fps)

    for event in pygame.event.get():
        if event.type == QUIT:
            running = False

    pygame.display.update()

pygame.quit()