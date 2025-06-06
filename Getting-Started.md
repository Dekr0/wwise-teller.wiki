# Workflow

- To get started on using Wwise Teller, it's useful to take a look on the usual 
workflow when working with Wwise Teller.
- The overall workflow of Wwise Teller can simply split into 3 main sections:
    1. Extract Wwise sound banks (optional)
    2. Modify the extracted sound banks at Step 1
    3. Save the modified sound banks, or repackage the extracted sound banks 
    into a specific file format (optional)

- Depends on the design of a game and the game engine used in that game, step 1 
and step 3 usually are different. This is because Wwise sound banks can be 
stored and managed by a game in different ways. Here are two examples:
    1. Helldivers 2 store its Wwise sound banks in a specific file format Stingray 
    engine can recognize. This type of file format has a unique structure / 
    schema. In order to access / obtain Wwise sound banks in this type of file, 
    we need to first parse through this file following a defined schema, and then 
    obtain the locations of Wwise sound banks in this type of file. If a game is 
    powered by Unity or Unreal Engine, this is the case as well.
    2. Killing Floor 2 stores its Wwise sound banks directly in a specific 
    location inside of users file system / disk, and reads them directly off 
    the disk. Thus, Step 1 and Step 3 can be completely omitted because Wwise 
    sound banks are standlone `.bnk` files without compressed into an 
    intermediate file format.
- Wwise Teller comes with integrations that attempt to handle the process in 
step 1 and step 3.
- For detail information about Step 1 and Step 3, please read [Integrations](https://github.com/Dekr0/wwise-teller/wiki/Integrations) page.
- For detail information about Step 2, please read [Modify Sound Bank](https://github.com/Dekr0/wwise-teller/wiki/Modify-Sound-Banks) page.