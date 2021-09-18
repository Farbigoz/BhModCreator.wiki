# Tutorial on "How to create a mod":  

_**This tutorial was made for those who already know how to mod the game files**_  
  
(Wiki was translated by "Qewstone™#2230")  
  

## Step 1

1. Open the Brawlhalla ModCreator (BMC) and click to Create mod button.  
![open](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/1.png)  
![create](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/2.png)  

2. Write mod name, author credit, game version, etc...  
![set_name](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/3.png)  

3. Fill the description ([Wiki on description text formatting](https://github.com/Farbigoz/BhModCreator/wiki/Text-formatting))  
![set_descroption1](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/4.png)  
![set_description2](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/5.png)  

## Step 2

### Sprites

1. <a name="open_sources"></a>Open the folder ../BMC/Mods Sources (Or press the folder button in BMC)  
![open_sources](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/1sp.png)  

2. Open the mod source (ex. ../BMC/Mods Sources/My First Mod)  
![open_source](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/2sp.png)  

3. <a name="open_swf"></a>Open the modded .swf file in JPEXS FFDec  
![open_swf](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/3sp.png)  

4. Choose the modded sprites  
**! Those sprite should have a name, either way they won't be added to the mod**  
![search_modified](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/4sp.png)  
_Named sprites_  
![named_sprites](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/5sp.png)  

5. Export chosen sprites in .swf format  
![export_sprite1](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/6sp.png)  
![export_sprite2](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/7sp.png)  

6. <a name="find_sources"></a>Find a mod folder (ex. ../BMC/Mods Sources/My First Mod)  
![find_source](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/8sp.png)  

7. <a name="swf_folder"></a>Create a new folder in it by pressing a New Folder button and rename it to the exact same name as the modded .swf file (ex. ..BMC/My First Mod/Bones_Katar.swf/)  
![new_folder](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/9sp.png)  
![name_folder](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/10sp.png)  

8. Enter this folder (ex. ../BMC/Mods Sources/My First Mod/Bones_Katar.swf/) and export all chosen sprites in it  

Result:  
![result1](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/11sp.png)  
![result2](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/12sp.png)  


### Scripts
1. Open the modded .swf file in JPEXS FFDec  
2. Find the scripts that were changed  
3. Choose them and export (only in Action Script format, .as!)  
![select_scripts](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/1sc.png)  
![export_scripts2](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/2sc.png)  

4. Find a mod folder (ex. ../BMC/Mods Sources/My First Mod) ([Sprites - point 6](#find_sources))  

5. Create a new folder in it by pressing a New Folder button and rename it to the exact same name as the modded .swf file (ex. ../BMC/Mods Sources/My First Mod/Bones_Katar.swf/)  ([Sprites - point 7](#swf_folder))  

6. Enter this folder (ex. ../BMC/Mods Sources/My First Mod/Bones_Katar.swf/) and export all chosen sprites in it.  
![export_scripts3](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/3sc.png)  

Result:  
![result1](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/4sc.png)  
![result2](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/5sc.png)


### Sounds
1. Open the modded .swf file in JPEXS FFDec  
2. Find the sounds that were changed  
3. Choose them and export   
![select_sounds](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/1so.png)  
![export_sounds2](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/2so.png)  

4. Find a mod folder (ex. ../BMC/Mods Sources/My First Mod) ([Sprites - point 6](#find_sources))  

5. Create a new folder in it by pressing a New Folder button and rename it to the exact same name as the modded .swf file (ex. ../BMC/Mods Sources/My First Mod/Sounds03.swf/)  ([Sprites - point 7](#swf_folder))  

6. Enter this folder (ex. ../BMC/Mods Sources/My First Mod/Sounds03.swf/) and export all chosen sprites in it.  
![export_sounds3](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/3so.png)  

Result:  
![result1](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/4so.png)  
![result2](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/5so.png)


### Game files
(The .png, .jpg & .mp3 files)  

1. Create a new folder with literally any name (in mod folder)  
![new_folder](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/1f.png)  

2. Copy & Paste modded files in this new folder  
![copy_files](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/2f.png)  

(The amount of these folders is unlimited)  
![folders](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/3f.png)

## Step 3  

1. Build a mod (Press the Build button)  
![build](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/6.png)  

2. After that, there should appear the Install button. Test the mod by installing it  
![install](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/7.png)  
![test](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/8.png)  

3. Add previews to the mod and press the Build button again to confirm changes  
![preview](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/9.png)  

4. Mod is done! You can find it in the ../BMC/Mods folder.  
![done](https://github.com/Farbigoz/BhModCreator/blob/main/wiki/make_mod/10.png)  

