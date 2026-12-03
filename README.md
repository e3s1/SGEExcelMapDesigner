# SGEExcelMapDesigner
A map designer using Excel for the simpleGameEngine in MATLAB
<img width="800" height="414" alt="image" src="https://github.com/user-attachments/assets/38a81882-c875-45a5-b23e-496a17659b0f" />

## Simple Setup (using retro_pack.png)
> [!NOTE]
> The provided Excel file `MapDesigner.xlsx` is already set up to use the retro_pack spritesheet. \
> It contains 4 example maps whose widths and heights can be changed using the Settings sheet in the bottom left.

To use the map designer, copy the MATLAB code below and paste it into your main MATLAB file. [Download MapDesigner.xlsx](https://raw.githubusercontent.com/e3s1/SGEExcelMapDesigner/main/MapDesigner.xlsx) and save it to the same folder as your MATLAB file. Make sure `simpleGameEngine.m` and `retro_pack.png` are in this folder, too.


## MATLAB Code
```matlab
  % reads the game map directly from the spreadsheet file
  function map = changeMap(newMapIndex)
    mapSettings = readmatrix("MapDesigner.xlsx", Sheet="Settings");
    mapWidth = mapSettings(1, 2); % Cell B1
    mapHeight = mapSettings(2, 2); % Cell B2
    map = readmatrix("MapDesigner.xlsx", Sheet="Map"+newMapIndex, Range=[1 1 mapHeight mapWidth]);
    map(isnan(map)) = 1; % Replace empty cells with an empty sprite
  end

  scene = simpleGameEngine("retro_pack.png", 16, 16, 5, [50 50 50]);

  % EXAMPLE: load and switch between all 4 provided maps
  for mapIndex = 1:4
    map = changeMap(mapIndex);
    scene.drawScene(map);
    pause(2);
  end
```

## Adding a New Map
<details>
  <summary>Click to expand...</summary>

  1. Right click any of the MapX worksheets at the bottom of the spreadsheet. Select `Move or Copy`.
  <img width="251" height="356" alt="move or copy" src="https://github.com/user-attachments/assets/ecde1854-cb1d-4aef-888c-02c9a52584db" />
  
  2. Click `Sprites` in the `Before Sheet` selection, and check `Create a copy`. Then, click OK.
  <img width="274" height="356" alt="image" src="https://github.com/user-attachments/assets/fa92f30f-d9c7-4081-9ec8-25960e712375" />
  
  3. Right click the new, copied worksheet, select `Rename`, and change it to `MapY`, where Y is the largest map number plus 1.

  

     
</details>

## Advanced Setup (custom spritesheet)
<details>
  <summary>Click to expand...</summary>
  
  **If you're using `retro_pack.png` as your spritesheet, just download `MapDesigner.xlsx` and skip this section - it is already set up inside the spreadsheet.**
  
  1. Go to https://ezgif.com/sprite-cutter and upload your spritesheet PNG file. Example settings for `retro_pack.png` are below:
  <img width="800" height="356" alt="sprite-cutter settings" src="https://github.com/user-attachments/assets/74361594-9a15-4fb1-84ac-ce51cb103c57" />
  
  2. Press `Cut!`, then `Download frames as ZIP`. Extract this zip file to a folder.
  
  3. Download and open `MapDesigner.xlsx` in Excel. Click on the `Sprites` sheet, click on column B > right click > Clear Contents.
  <img width="299" height="356" alt="image" src="https://github.com/user-attachments/assets/f0792a79-0563-49c9-b556-c53eca1a8a3b" />
  
  5. Click on cell B1. Click Insert > Pictures > Place in Cell > Insert from This Device and select every sprite PNG in the folder you extracted earlier using `CTRL`+`A`. Then, click Insert. This may take a while depending on how large the spritesheet was.
  <img width="467" height="356" alt="explorer popup" src="https://github.com/user-attachments/assets/fa1dc1cd-9cae-4df1-922c-48e4738e512c" />

  6. Make sure `MapDesigner.xlsx`, your spritesheet PNG, `simpleGameEngine.m`, and your main MATLAB file are all in the same folder, next to each other.

</details>

