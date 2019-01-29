Here's a little sample of some code I used to enable keyboard input to test a game.

> #!/usr/bin/python
> from ple import PLE
> from ple.games.pong import Pong
> import pygame, time, sys
> 
> game = Pong(300,200,11)
> 
> p=PLE(game, fps=30, display_screen=True, force_fps=True)
> p.init()
> 
> print(p.getActionSet())
> 
> nb_frames = 1000
> action = None
> 
> for f in range(nb_frames):
>     if p.game_over():
>         p.reset_game()
>     obs = p.getScreenRGB()
>     events = pygame.event.get()
>     for event in events:
>         if event.type == pygame.QUIT:
>             sys.exit()
>         elif event.type == pygame.KEYDOWN:
>             if event.key:
>                 action = event.key
>                 print(action)
>         elif event.type == pygame.KEYUP:
>             action = None
>     p.act(action)
>     time.sleep(.05)


I've used Pong for an example.

First print statement prints out the int value for the available actions, these match up with pygame constants for various keys. For Pong this outputs "[119, 115, None]" which matches the w and s keyboard keys. As you press a key, the event is caught and the key passed to ple for the next action. This event trigger also prints the action, as an int, to show which key is pressed. p.act(action) takes the action, and time.sleep(.05) makes the game run at 20fps.

I'm sure there is a reference somewhere for the pygame key constant integer values [citation needed], or you can peak in the game's source for the constant name if you can't figure what an action key is.