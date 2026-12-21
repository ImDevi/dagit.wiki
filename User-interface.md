The user interface (UI) consists of the toolbar, script editor, screen, asset manager and scene manager.

## Toolbar
<img width="728" height="72" alt="image" src="https://github.com/user-attachments/assets/a14d98c6-f749-4280-ab29-bc9c917f8868" />

The toolbar is located in the top-left of the dagit UI. It contains a Git button, which links to this repository, two export buttons, an import button, grid toggle and start/stop control buttons.
- The export buttons can be used to export a finished game as a playable .html or as a .zip, which can then be imported into dagit.
- The grid toggle button (grid icon) toggles a grid on the game screen in the top right. You can drag your mouse across it to see coordinates, which can then be used to draw objects via the script editor.
- The start button (green circle) starts the project using the code in the script editor and your assets. The stop button (red circle) stops it.

## Script editor
<img width="234" height="240" alt="image" src="https://github.com/user-attachments/assets/5b13268b-c4ea-4090-bf56-9d4d4c83739a" />

The script editor is located on the left side of the UI, above the scene manager. It allows you to write code in the [egiscript](https://github.com/ImDevi/dagit/wiki/egiscript) programming language.

## Screen
<img width="284" height="171" alt="image" src="https://github.com/user-attachments/assets/f0c12a32-41ec-4d25-bb1e-f1f3a96175a3" />

The screen is located in the top right of the UI. It displays the visual output of the code in the script editor when the start button is pressed.


## Asset manager
<img width="506" height="201" alt="image" src="https://github.com/user-attachments/assets/9f523cfb-342a-4618-810f-004fb4cd0880" />

The asset manager is located in the bottom left of the UI, below the screen. It allows you to import images and audio files that can then be drawn on screen or played via the script editor. Pressing the "+" button opens the import UI.
- The "x" button in the top-right corner of an asset deletes it.
- The "⧉" button in the top-right corner of an asset duplicates it.
- You can right-click assets to rename them. Two assets cannot have the same name. If you pick a name that is already in use, it will be suffixed with a number.
- Assets are imported to specific scenes, not globally. Switching to a different scene will show the assets imported to that scene, not all assets in the game.

## Scene manager
<img width="728" height="105" alt="image" src="https://github.com/user-attachments/assets/062b8653-6e0c-4a9d-ae3f-75006c619887" />

The scene manager is located in the bottom left of the UI, below the script editor. It allows you to create and switch scenes. Each scene can have its own backdrop and set of imported assets.
- The "x" button in the top-right corner of a scene deletes it.