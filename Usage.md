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
    power by Unity or Unreal Engine, this is also the case as well.
    2. Killing Floor 2 stores its Wwise sound banks directly in a specific 
    location inside of users file system / disk, and reads them directly off 
    the disk. Thus, Step 1 and Step 3 can be completely omitted because Wwise 
    sound banks are standlone `.bnk` files without compressed into an 
    intermediate file format.
- Wwise Teller comes with integrations that attempt to handle the process in 
step 1 and step 3.

# Integrations

## Normal Users

- If you're able to locate Wwise sound banks files (usually with a file extension of `.bnk`) 
on your file system, you can jump to straight into `Modify Sound Banks` section.
- Otherwise, please pick one of the following sections based on how the game you 
play integrate with Wwise Sound Engine.

### Helldivers 2

#### Extracting Wwise Sound Banks

- To extract a Wwise sound bank you want to work with, please refer to this 
[Google Spreadsheet](https://docs.google.com/spreadsheets/d/1oQys_OI5DWou4GeRE3mW56j7BIi4M7KftBIPAl1ULFw/edit?gid=828891450#gid=828891450) 
to locate the hash ID of the game archive which contains that Wwise sound bank.
- Once you know the hash ID of the game archive, navigate to the "Integration" tab.

![image](https://github.com/user-attachments/assets/545cbd59-6427-4461-98e6-3f73ac264354)

- A save file dialog will appear. Use this save file dialog to navigate the game data 
directory of Helldivers 2. (e.g. `D:\Program Files\Steam\steamapps\common\Helldivers 2\data`).
- Once you're at the game data directory of Helldivers 2, look for file whose filename is the 
hash ID of the game archive you just found, select / highlight that entry.
    - Important! Make sure the file you select does not have an file extension of `.stream` or 
    `gpu_resources`.

![image](https://github.com/user-attachments/assets/46cfdacf-646c-41c0-892e-e7b40cda2c36)

- Click on `Open`, and then use the same save file dialog to select the destination folder you 
want to save all the Wwise sound banks.

#### Repacking Wwise Sound Banks

- Go to the `Bank Explorer` window, and navigate to the `File` tab.
- Go to "Integration", "Helldivers 2", and select the Wwise sound bank you want to repack (
Repacking multiple sound banks into a single game archive is coming soon in future).

![image](https://github.com/user-attachments/assets/5ee61239-85bc-43e7-bf24-e4c125b465c7)

- Use the save file dialog to select the destination folder for the output game archive.

### General Case: Games Powered By Unity

- This section is worked in progress.

### General Case: Games Powered By Unreal Engine

- Wwise sound banks are typically stored alongside with other Unreal game asset 
in a file format called `.pak`.
- Wwise Teller currenly does not comes with builtin integration to handle 
extracting Wwise sound banks from `.pak` files and repacking them into `.pak` files.
- Your best bet is to make use of other open source tools such as `repak` to 
handle the unpacking and repacking process.
- Let's say you're using `repak`, your overflow workflow might looks like the 
following (untested):
    1. Use `repak` to locate the `.pak` file that contains the Wwise sound bank 
    you want to modifiy, and extract it and its related files (e.g., companion 
    files from sound bank generation, `.wem` files, etc.)
    2. Modify the data of the unpacked sound bank.
    3. Save the modified sound bank as a regular `.bnk` file.
    4. Use `repak` to repack the modified sound bank and its related files back 
    into `.pak` file.

## Contributors

- Wwise Teller is currently written in Go. I might consider porting it in a 
lower level language (Zig and Odin are the two I have in mind) in the future.
- If there's no integration that automate / handle step 1 and step 3 for a 
game you're working with, and you're interesting in implement an integration 
for this, you can create a new Go package under `integration/` in the Wwise 
Teller project, and provide the necessary implementations.
- After finishing the implementations, I suggest you open a PR because the 
current state of the UI code is quiet messy to navigate in my opinion for new 
contributors. Once the PR is reviewed and passed, I will invoke the implementations 
when some UI interactions happen.
