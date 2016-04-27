#Functional Issues (LL)
1.Problem of ship placement   
2.Problem with right and up placement buttons  
3.After clicking the refresh button, the previous position checking still exists  
 

#List all files with description(LL)
/  

+ bin  
  * Debug
    * Resources
      * animation
        * splash.txt
        * startup.txt
      * bundles
        * FileDialog.txt
        * splash.txt
      * fonts
        * arial.ttf
        * cour.ttf
        * ffaccess.tff
        * maven _pro_regular.ttf
      * images
        * deploy.jpg
        * deplay_button_hl.png
        * deplay_dir_button_horiz.png
        * deploy_play_button.png
        * deploy_randomize_button.png
        * discover.png
        * explosion.png
        * fdFile.png
        * fdFolder.png
        * FileDialog_Active.png
        * FileDialog_Background.png
        * FileDialog_Inactive.png
        * FileDialog_Scroll.png
        * Filedialog_ScrollSmall.png
        * loader_empty.png
        * loader_full.png
        * main_page.png
        * ship_deploy_horiz_1.png
        * ship_deploy_horiz_2.png
        * ship_deploy_horiz_3.png
        * ship_deploy_horiz_4.png
        * ship_deploy_horiz_5.png
        * ship_deploy_vert_1.png
        * ship_deploy_vert_2.png
        * ship_deploy_vert_3.png
        * ship_deploy_vert_4.png
        * ship_deploy_vert_5.png
        * splash.png
        * SplashBack.png
        * Swinburne.jpg
        * SwinGameAni.jpg
        * SwinGameAni.png
      * panels
        * FileDialog.txt
      * sounds
        * error.wav
        * hit.wav
        * horrordrone.mp3
        * lose.wav
        * sink.wav
        * SwinGameStart.ogg
        * SwinGameStart.wav
        * watershot.wav
        * winner.wav
      * highscore.txt
      * SwinGame.icns
      * SwinGame.ico  
    * BattleShip2.exe
    * BattleShip2.pdb
    * jpeg.dll
    * libfreetype-6.dll
    * libogg-0.dll
    * libpng12-0.dll
    * libpng13.dll
    * libtiff-3.dll
    * libvorbis-0.dll
    * libvorbisfile-3.dll
    * mikmod.dll
    * ogg.dll
    * SDL.dll
    * SDL_gfx.dll
    * SDL_image.dll
    * SDL_mixer.dll
    * SDL_net.dll
    * SDL_ttf.dll
    * SGSDK.dll
    * smpeg.dll
    * SwinGame.dll
    * zlib.dll
+ lib  
  * godly
    * libSGSDK.dylib
  * mac
    * libSGSDK.dylib
  * sdl13
    * libSGSDK.dylib
  * win
    * jpeg.dll
    * libfreetype-6.dll
    * libogg-0.dll
    * libpng12-0.dll
    * libpng13.dll
    * libtiff-3.dll
    * libvorbisfile-3.dll
    * mikmod.dll
    * ogg.dll
    * SDL.dll
    * SDL_gfx.dll
    * SDL_image.dll
    * SDL_mixer.dll
    * SDL_net.dll
    * SDL.ttf.dll
    * SGSDK.dll
    * smpeg.dll
    * swingame.rc
    * zlib.dll
  * cygpath
  * SwinGame.dll
  * SwinGame.dll.mdb
+ Resources  
  * animation
    * splash.txt
    * startup.txt
  * bundles
    * FileDialog.txt
    * splash.txt
  * fonts
    * arial.ttf
    * cour.ttf
    * ffaccess.tff
    * maven _pro_regular.ttf
  * images
    * deploy.jpg
    * deplay_button_hl.png
    * deplay_dir_button_horiz.png
    * deploy_play_button.png
    * deploy_randomize_button.png
    * discover.png
    * explosion.png
    * fdFile.png
    * fdFolder.png
    * FileDialog_Active.png
    * FileDialog_Background.png
    * FileDialog_Inactive.png
    * FileDialog_Scroll.png
    * Filedialog_ScrollSmall.png
    * loader_empty.png
    * loader_full.png
    * main_page.png
    * ship_deploy_horiz_1.png
    * ship_deploy_horiz_2.png
    * ship_deploy_horiz_3.png
    * ship_deploy_horiz_4.png
    * ship_deploy_horiz_5.png
    * ship_deploy_vert_1.png
    * ship_deploy_vert_2.png
    * ship_deploy_vert_3.png
    * ship_deploy_vert_4.png
    * ship_deploy_vert_5.png
    * splash.png
    * SplashBack.png
    * Swinburne.jpg
    * SwinGameAni.jpg
    * SwinGameAni.png
  * panels
    * FileDialog.txt
  * sounds
    * error.wav
    * hit.wav
    * horrordrone.mp3
    * lose.wav
    * sink.wav
    * SwinGameStart.ogg
    * SwinGameStart.wav
    * watershot.wav
    * winner.wav
  * highscore.txt
  * SwinGame.icns
  * SwinGame.ico
+ src  
  * Model  
    * AIHardPlayer.vb  (Contains logic for hard level AI player)
    * AIMediumPlayer.vb (Contains logic for medium level AI player)
    * AIOption.vb --
    * AIPlayer.vb (Contains logic for easy bot/default bot, base class for AI)
    * AttackResult.vb(Checks for result of attacking)
    * BattleShipsGame.vb (Ensures essential parts of the gameflow are executed)
    * Direction.vb --
    * ISeaGrid.vb (Displays in-game grid and allow player to attack opponent)
    * Player.vb (Defines player object)
    * ResultOfAttack.vb ( )--
    * SeaGrid.vb (Grid for deployment phase)
    * SeaGridAdapter.vb (Displays different view for deployment phase)
    * Ship.vb (Defines ship object)
    * ShipName.vb (Enumeration for ship)
    * Tile.vb (Defines tile object)
    * TileView.vb  ()--
  * DeploymentController.vb  (This file is to control the deployment phase of the game)
  * DiscoveryController.vb (This file is to control the start game phase) 
  * EndingGameController.vb (This file is to manage end game phase such as recording high score )
  * GameController.vb (This file is to draw game screen and accept input ) 
  * GameLogic.vb (This file is to control essential logic of the game)
  * GameResources.vb (Contains directories of resources used in the game )
  * GameState.vb (This file is to control and manage game states)
  * HighScoreController.vb (This file is to record and display high score )
  * MenuController.vb (Control interactions in main menu)
  * UtilityFunctions.vb (Check for mouse position in order to interact with interface)
+ .gitignore  
+ build.sh  
+ clean.sh  
+ contributors.txt  
+ out.log  
+ README.md  
+ run.sh  


#List out files which are not needed (A)
+ tmp folder  
This folder is empty and does nothing for the battleship program.  
No codes has been found to be useless as of now. 

#Tool to convert VB to C# (AL)

## Telerik Code converter
link: http://converter.telerik.com/
http://converter.telerik.com/batch.aspx
Telerik Code converter is simple online converter that converts VB codes to C# code almost instantly. 
 
![startscreen](http://i.imgur.com/ZSCnmQz.png?1)

## Carlosag
Link: http://www.carlosag.net/tools/codetranslator/
Carlosag Code converter is simple online converter that converts VB codes to C# code instantly with colorize output

![startscreen](http://i.imgur.com/TyJNcZt.png)

## Sharpdevelop
Link: http://codeconverter.sharpdevelop.net/SnippetConverter.aspx
Sharpdevelop provides code converter for several language. Besides online conversion, Sharpdevelop also provide offline converter. 

![startscreen](http://i.imgur.com/eSTqHub.png)


#Coding standard used (AL)

## Microsoft coding standards
Link: https://blogs.msdn.microsoft.com/brada/2005/01/26/internal-coding-guidelines/

![startscreen](http://i.imgur.com/4x67HH7.png)

sharpDevelop coding style
link: http://goo.gl/YeJ5VY
![startscreen](http://i.imgur.com/XaGnART.png)




#Check for TODO, BUGS and FIXME comments (A)
* SeaGrid.vb  
When the seagrid is changed, the seagrid has to be redrawn.  




#Find missing features, bugs and extension ideas (A)
+ Missing features:     
 * There is no file dialog appearing at the start menu.  
 * There should have left and down buttons. 
+ Extension ideas:  
 * Having a mute button for the music, as the music can be quite distracting.  
+ Bugs:
 * Problem with game mode