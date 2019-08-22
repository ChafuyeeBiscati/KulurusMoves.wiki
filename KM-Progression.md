#  AS91896/AS91897

# Progression

91896 (version 1) Use advanced programming techniques to develop a computer program (6 credits)

91897 (version 1) Use advanced processes to develop a digital technologies outcome (6 credits)

Digital Technologies 2.7_2.8 Version 1

# Zachary Saunders - Year 12

## First Development 
![](https://github.com/ChafuyeeBiscati/KulurusMoves/blob/master/KMExample_1.PNG)

****The original pillars of my design involve three central elements. The first element is the Panel and Form(size and location of form and panel). The second element is the display of numeric and alphabetic inputs. And the final element is the aesthetic variance(Background images, border-styles, colours, etc). The size of my original form is minimalist in proportion and I plan to keep this consistent among further developments. Layout of the game panel is in line with the start button, the game title, level label and lives label. I did this to make the form's presentation feel clear and concise while contributing to the flow of the design. The numeric and alphabetic inputs are shown using the papyrus and OCR-A fonts accompanied with the DeepSkyBlue colour. I made sure to add custom picture box borders around my level and lives display to add an extra level of detail to the design. The background image for my form is a pixelated cobblestone background to fit with the video game style. While I plan to add more levels in future development the only level in the first development is 'seagull assault', this level features the background of a docked pirate ship.****

![](https://github.com/ChafuyeeBiscati/KulurusMoves/blob/master/KMCode_1.PNG)

****The code attributed to the first development is rather simple involving only a single set of properties for my panel. At this point many of the dodge elements are still to be integrated. The current state of my program is very bare-bones with only basic elements like draw commands and a click void. I plan on fleshing out my program in the future developments.****

## Second Development 
![](https://github.com/ChafuyeeBiscati/KulurusMoves/blob/master/KMExample_2.PNG)

****Many of the details that I set up in the first development of my game's design have carried over to the second development. I have now begun building on one of the main features in my plan, varying levels. Many elements of this version are synonymous with my previous version like the use of colour and positioning. However I have now integrated the skeletal layout that will become my level selection screen. Adorned with it's own title the level selection section makes use of the space that the unused panel once occupied. With four large buttons and clear indication towards the centre of the form, the level selection adds an extra level of authenticity to my game's layout. Keeping all fonts the same I have decided to position a footer featuring my name at the bottom of the form.****  

![](https://github.com/ChafuyeeBiscati/KulurusMoves/blob/master/KMCode_2.PNG)

****The code in my second development has much greater substance than the previous version. At this point my program has an enemy(s) and player character being drawn and then directed across the panel. My character is directed using the boolean commands 'left', 'right', 'up' and 'down'. I set up timers that correlate with enemy and character actions, TmrKrool and TmrEnemy. The main level select feature is still in development phase as I finalize the method that I am going to use. I have settled on having a single panel switching properties rather than multiple different panels with different properties. This is because having a single panel is much easier to program and puts less strain on the processor. All known integers have been set up and linked with their corresponding output displays.****

## Third Development
![](https://github.com/ChafuyeeBiscati/KulurusMoves/blob/master/KMDesign/PROGRESSION/KMExample_3.PNG)

****This is the finalized design for my program 'KulurusMoves'. It is a refined version of my previous iterations and takes aspects from all my different considerations over the development period. The top most section of the form contains the same elements as version one and two; however I have changed the lives label to a text box for easier input. The level select section has been altered with aesthetic in mind, drawing the players eye to the centre console. There is now five buttons rather than four adorned with their own emblem unique to the enemy of said level. Blue columns have been added to either side of the buttons creating a more streamlined effect and making the form appear succinct. Other than that minor positioning changes have been made to solidify the polish of the form, though a good portion of the changes are found in the code.****

![](https://github.com/ChafuyeeBiscati/KulurusMoves/blob/master/KMDesign/PROGRESSION/KMCode_3.PNG)

**For the finalization of my code many aspects had to be altered as they presented issues for the player. An 'isLetter' function was added to ensure that the game could not start unless text was entered in the name text box. Along with removing the ability to add numeric values to the name text box. Parameters have been set around the score and speed values, ensuring that the enemies will get progressively faster as the score reaches certain values. I have made is so the player is unable to enter a lives integer >1000 and <1. The program now has an expanded 'game over' process for when the player's lives count is <1. The level select process was also completed using a 'start_game' void and a myriad of level integers. As for design changes, five music tracks exclusive to their respective levels have been added for the purpose of expanding the game's appeal to a younger audience.**