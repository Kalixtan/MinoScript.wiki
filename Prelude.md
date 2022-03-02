Before any sections of the script is declared you have the space at the top for settings and game infomation.


***
## Author
`author [string]`

Your name goes here. This will appear in the title screen of the game.


***
## Color Palette
`color_palette [int/key]`

By default, when you use colour names, they are pulled from a variation of Arne's 16-Colour palette (carried over from the original PuzzleScript).
However, there are other palettes to choose from:
 1. mastersystem
 2. gameboycolour
 3. amiga
 4. arnecolors
 5. famicom
 6. atari
 7. pastel
 8. ega
 9. amstrad
10. proteus_mellow
11. proteus_rich
12. proteus_night
13. c64
14. whitingjp

_(you can also refer to them by their numerical index)_
_(these might change in the future)_


***
## Again Interval 
`again_interval [float]`

The amount of time it takes an 'again' event to trigger..


***
## Background Color 
`background_color [Color/Hex]`

Can accept a color name or hex code (in the form #412bbc). Controls the background color of title/message screens, as well as the background color of the website. Text_color is its sibling.


***
## Text Color 
`Text_color [Color/Hex]`

Can accept a color name or hex code (in the form #412bbc). Controls the font color of title/message screens, as well as the font color in the website. Background_color is its sibling.


***
## Debug
`debug`

This outputs the compiled instructions whenever you build your file. For instance, the line

`[ > Player | Crate ] -> [ > Player | > Crate ]`

is compiled into four instructions, as the output from debug shows:

```Rule Assembly : (4 rules )
===========
(52) UP [ up player | crate ] -> [ up player | up crate ] 
(52) DOWN [ down player | crate ] -> [ down player | down crate ] 
(52) LEFT [ left player | crate ] -> [ left player | left crate ] 
(52) RIGHT [ right player | crate ] -> [ right player | right crate ] 
===========```



















