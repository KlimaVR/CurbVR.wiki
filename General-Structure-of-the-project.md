## Storytelling/Scenes

The app is currently structured into three different chapters. The chapters are consecutively unlocked by the player. The first chapter also serves as a hub to the other chapters.

#### Chapter 1: Earth

The first chapter “**Earth**” is contained in the Unity Scene with the same name, it can be found under _Assets/Scenes/Earth.unity_. It aims to provide knowledge about the Greenhouse Gas effect. After completing the chapter, the players can the press a button, which switch the scene to chapter two.

#### Chapter 2: Skalenspiel

The second chapter “Skalenspiel” (German for "A Play of Proportions") let's players experience the scale of the human emission of CO².This scene can be found under _Assets/Scenes/SkalenSpiel.unity_ The player starts by exploring their own emissions, and will be scaled up to experience the emissions of a whole country, and even the whole emissions of humanity. After the player has finished, he'll return to chapter one. This is a different scene however, which can be found under _Assets/Scenes/Earth_2_

#### Chapter 3: Scenarios
Here players can explore different scenarios on how the climate change will impact the lives of humans all around the globe. The " _Earth_2_ " scene acts as a hub for the different scenarions. Currently, only one scenario, a forest fire, is provided. It is located under _Assets/Scenes/ForestFire.unity_

## Graphics:
Due to the restrictions on mobile hardware, we settled for a simple, cartoonish style. It is mainly defined by simple, board-game-figure like shapes and textureless, brightly colored materials.

The scenarios from Chapter 3 however are very different, as we want to provide a realistic as possible outlook on how climate change might impact the lives of the players. In Chapter 3, photogrammetric models are used, in combination with different FX effects like particles, fog and sound, to create immersive and photorealistic environments. Careful optimization needs to be done here, to stay within the performance limits.


## Scripts:
As most scenes are only slightly interactive and most of the content is linear, a lot of our scenes are scripted via Unity Events. These allow us to provide a scripting, which can also be done without programming experience. For more information, take a look at this wiki page