# Creating a map template
This page will explain how you can use the Template Creator tool found in the `SCP:CBR` tab at the top of the screen, labeled as `Map Editor`, to create your own layouts.

<img width="225" height="89" alt="image" src="https://github.com/user-attachments/assets/93fa34e3-61f8-4b00-9ca1-b15104530cff" />

## How does it work?
The `MapGenerator.cs` located in the `3_Game`scene in the `Scenes/Main` folder currently does not support fully random map generation. Instead, the developer draws a map layout using the `Map Editor` tool and adds them to an array on said `MapGenerator.cs`. When map generation begins the script picks a random MapTemplate and grabs its pre-drawn layout as the basis in which to create rooms. Rooms are then fitted randomly in this layout based on the seed (ie. The developer places a 3-Way room in a cell. The generator will pick a random 3-Way room available in it's room list to place there).

The map generator will now automatically determine if rooms are overlapping, and re-position the aforementioned overlapping rooms. If a generation fails, the generator will pick a new template to work with, which is especially helpful as more required rooms are added and the templates are not updated to account for all said rooms.

## How to create a MapTemplate
1. Navigate to the following folder: `Data/MapGen`
2. Duplicate an existing `MapTemplate` with `CTRL+D`, as they already contain important and recommended zone data. Rename it to `Template(#)` for consistency 
3. Locate the aforementioned `MapEditor` in the `SCP:CBR` category at the top of the Unity Editor and open it
4. You will be greeted with this new editor window. Click and drag your `MapTemplate` into the empty field (Or click the circle and select it)
5. Click the `Clear All` button to reset the field. You may now begin drawing your map layout
6. The map view is a top down view of the games progression (LCZ at the bottom and upwards)
7. `[LMB]` places a room with your selected shape and rotation. `[RMB]` removes it
8. The black single row between zones is reserved for checkpoint rooms. Ensure the rotation is 0 before placing them so the direction is correct in game
9. The bottom middle cell must have an open doorway at the bottom, indicated by a red arrow. This is so that it connects properly to the intro rooms

<img width="408" height="707" alt="image" src="https://github.com/user-attachments/assets/c1f2967e-0401-4282-a64b-6ce8fea708b3" />

## Adding your MapTemplate
1. Locate the `[ MapGenerator ]` GameObject in the `3_Game` scene
2. Add your template to the `Available Map Templates` array

<img width="417" height="494" alt="image" src="https://github.com/user-attachments/assets/0f6e0b04-09cd-4e1e-93b1-ee3f384ac5d5" />