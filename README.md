# Space-Shooter
Space shooter game!
You can find tons of space shooter sprites and background images online!

CODE:
```python
# LIBRARIES
import os
os.chdir(r"C:\Users\pc\Desktop\PYTHON\Pygames\Space wars")
import pygame
import time
import random


# CLASSES AND SPRITES
# laser class
class Laser(pygame.sprite.Sprite):
    def __init__(self, x, y):
        super().__init__()
        self.laser = pygame.image.load("laser.png")

        self.image = self.laser
        self.rect = self.image.get_rect(center = (x, y))
    
    def update(self):
        self.rect.y -= 10
        if self.rect.y < 0:
            self.kill()

# player class
class Player(pygame.sprite.Sprite):
    def __init__(self):
        super().__init__()
        self.player = pygame.image.load("player.png")
        self.image = self.player
        self.rect = self.image.get_rect(center = (640, 500))
        # self.lasers_group = pygame.sprite.Group()
        self.cooldown = 0

    def player_keyboard_input(self):
        keys = pygame.key.get_pressed()
        if keys[pygame.K_d]:
            self.rect.x += 7
        if keys[pygame.K_a]:
            self.rect.x -= 7
        if keys[pygame.K_w]:
            self.rect.y -= 7
        if keys[pygame.K_s]:
            self.rect.y += 7
        if keys[pygame.K_w] and keys[pygame.K_d]:
            self.rect.y -= 1
            self.rect.x += 1
        elif keys[pygame.K_w] and keys[pygame.K_a]:
            self.rect.y -= 1
            self.rect.x -= 1
        if keys[pygame.K_s] and keys[pygame.K_d]:
            self.rect.y += 1
            self.rect.x += 1
        elif keys[pygame.K_s] and keys[pygame.K_a]:
            self.rect.y += 1
            self.rect.x -= 1

    def player_input_shoot(self):
        mouse_buttons = pygame.mouse.get_just_pressed()
        if mouse_buttons[0]:
            laser_sound.play()
            lasers_group.add(Laser(self.rect.centerx, self.rect.top))
            self.cooldown = 12

    def update(self):
        self.player_keyboard_input()
        self.player_input_shoot()
        lasers_group.update()
        if self.cooldown > 0:
            self.cooldown -= 1

# stars class
class Stars(pygame.sprite.Sprite):
    def __init__(self):
        super().__init__()
        self.star = pygame.image.load("star.png")

        self.image = self.star
        self.rect = self.image.get_rect(center = (random.randint(0, 1280), random.randint(0, 720)))

# astroid class
class Astroids(pygame.sprite.Sprite):
    def __init__(self):
        super().__init__()
        self.astroid = pygame.image.load("meteor.png")

        self.image = self.astroid
        self.rect = self.image.get_rect(center = (random.randint(100, 1200), -3))

    def move_astroid(self):
        self.rect.y += 5

    def kill_astroid(self):
        if self.rect.y >= 720:
            self.kill()

    def update(self):
        self.move_astroid()
        self.kill_astroid()


# FUNCTIONS
def collision_sprites():
    global score
    if pygame.sprite.groupcollide(lasers_group, astroid_group, True, True):
        score += 1
        explosion_sound.play()
        # time.sleep(3) DONT comment this out - hard mode

def collision_player():
    if pygame.sprite.spritecollide(player_group.sprite, astroid_group, True):
        return False
    else: 
        return True

def display_score(score):
    score_text = font.render(f"Score: {score}", False, (0,0,0))
    score_rect = score_text.get_rect(center = (640, 700))
    SCREEN.blit(score_text, score_rect)

def game_over():
    SCREEN.fill("blue")
    game_over_text = font.render("You lost!, Press E to try again", False, "Black")
    game_over_text_rect = game_over_text.get_rect(center = (640, 360))
    SCREEN.blit(game_over_text, game_over_text_rect)

# def show_start_menu():
    # SCREEN.fill("blue")
    # game_starting_text = font.render("Press E to start the game!", False, "Black")
    # game_starting_rect = game_starting_text.get_rect(center = (640, 360))
    # SCREEN.blit(game_starting_text, game_starting_rect)

# MAIN VARS
pygame.init()
SCREEN_SIZE = (1280, 720)
SCREEN = pygame.display.set_mode(SCREEN_SIZE)
clock = pygame.Clock()
font = pygame.font.Font("Oxanium.ttf", 50)
game_title = pygame.display.set_caption("Space shooters")
FPS = 60
score = 0

# SOUNDS 
explosion_sound = pygame.mixer.Sound("explosion.wav")
explosion_sound.set_volume(0.25)
laser_sound = pygame.mixer.Sound("laser.wav")
laser_sound.set_volume(0.25)
game_sound = pygame.mixer.Sound("game_music.wav")
game_sound.set_volume(0.2)
game_sound.play()


# GROUPS
# plr group
player_group = pygame.sprite.GroupSingle()
player_group.add(Player())

# laser group
lasers_group = pygame.sprite.Group()

# star group (background stars)
stars_group = pygame.sprite.Group()
for i in range(13):
    stars_group.add(Stars())

# astroid group
astroid_group = pygame.sprite.Group()

# CUSTOM EVENTS
spawn_astroid = pygame.USEREVENT + 1
pygame.time.set_timer(spawn_astroid, 500)


# MAIN LOOP
running = True
game_state = True
# start_game = False
while running:
    SCREEN.fill((0, 0, 51))
    for event in pygame.event.get():
        # quit game
        if event.type == pygame.QUIT:
            running = False

        if game_state:
            if event.type == spawn_astroid:
                astroid_group.add(Astroids())

        if not game_state:
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_e:
                    astroid_group.empty()
                    lasers_group.empty()
                    player_group.sprite.rect.center = (640, 500)
                    game_state = True
                    score = 0

    if game_state:
        # display other surfaces
        display_score(score)

        # display groups 
        player_group.draw(SCREEN)
        player_group.update()
        lasers_group.draw(SCREEN)
        stars_group.draw(SCREEN)
        astroid_group.draw(SCREEN)
        astroid_group.update()

        # collisons
        collision_sprites()
        game_state = collision_player() 
    else: 
        game_over()

    # mandotary stuff
    pygame.display.update()
    clock.tick(FPS)
```
