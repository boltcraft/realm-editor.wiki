To make the connection between two maps, let's start by taking advantage of the map created in Tutorial 1 and make another map to connect with it.

Create a new file and start filling the terrain.

![img-01](https://user-images.githubusercontent.com/24687357/178388754-fa3189ba-024d-45f5-be0f-0c84e1f9e937.png)

It is possible to fill with several items at once by changing the amount of fill.

![img-02](https://user-images.githubusercontent.com/24687357/178388767-39fa2c1f-1a35-4202-aca5-f832d54834ac.png)

![img-03](https://user-images.githubusercontent.com/24687357/178388771-80f24718-edce-4c50-b498-f44b409aa927.png)

It is possible to be adding a weather in the field indicated in the image below, the list of available weathers can be seen in the folder _**"data\weather"**_.

![img-04](https://user-images.githubusercontent.com/24687357/178388783-6f431809-f887-419e-ba56-f455f247de3f.png)

Now let's add a player spawn portal as done in Tutorial 1.

![img-05](https://user-images.githubusercontent.com/24687357/178388789-2823e5c7-c035-42f4-9fbb-b48c14d48df9.png)

Now, to make the transition, open the Portals Tab and select the Blue Item, after that, change its settings to configure the region to take to the first map.

![img-06b](https://user-images.githubusercontent.com/24687357/178392926-c97923ef-c587-4dbb-bb26-c8f67fe6a2c2.png)

It is important to note that the index must be updated to the value 1, because the portal with index 0 is the initial portal of the map and we intend to put the user to have the spawn on the other side of the map.

![img-06](https://user-images.githubusercontent.com/24687357/178388806-6edd05a2-5c51-4a33-9037-6c7178cb1eeb.png)

After configuring the index, size and name of the map where the portal will lead, click on the region where you want the portal to be created.

![img-07](https://user-images.githubusercontent.com/24687357/178388838-226c0ab3-4c4e-4a47-ab08-8d49e8a886d7.png)

To make this map special, let's add a market by going to the Merchant Tab and selecting a market of our choice.

![img-08](https://user-images.githubusercontent.com/24687357/178388844-506b3c72-8ad9-41ce-80a7-43c6f7904390.png)

![img-09](https://user-images.githubusercontent.com/24687357/178388871-b788810e-b3d7-46cd-9cb5-ab05a5852e04.png)

It is now possible to name the map and save it.

![img-10](https://user-images.githubusercontent.com/24687357/178388894-63f293f8-de50-4dbe-b500-157071a8660d.png)

### Returning to the first map

Now we are going to be adding another player spawn portal, but when adding it, set the Default value to 0 and set the Index to 1 (the same index indicated in the portal of the previous map). The value of Default indicates that the preference of the first spawn of the map will always be from the first portal created (for cases when a new game starts on the map for example).

![img-11](https://user-images.githubusercontent.com/24687357/178388909-8b859ab7-979a-4f99-bd9a-1fb315811f8c.png)

![img-12](https://user-images.githubusercontent.com/24687357/178388927-74b1b35f-e28a-4db5-b438-0a7a016bec83.png)

The way the portal was placed, the chest was in the middle of the way, it is possible to move it by activating the item selection mode 'I', clicking on the chest and then moving it to the indicated direction, according to the image below, after editing, it is possible to deactivate the item selection mode by pressing the same activation key.

![img-13](https://user-images.githubusercontent.com/24687357/178388943-a5212080-334b-442a-82db-6e861bb843ca.png)

The next step is now to place a new blue portal to be the connection with the second map, for that just select the same as was performed on the second map and configure so that the target index is 0, indicating the Player Spawn and the name of the map is the second saved map.

![img-14](https://user-images.githubusercontent.com/24687357/178388961-a2572da4-285a-4531-b808-3cde2129b132.png)

After that, just place the portal in the indicated place, always taking care to keep your distance with the yellow portals.

![img-15](https://user-images.githubusercontent.com/24687357/178388984-87d9a12d-769b-4d49-831c-c205ae3d1514.png)

Let's enjoy and add some more details on the map like shadow for the bush, for that select the Environment Tab and select the oval shadow.

![img-16](https://user-images.githubusercontent.com/24687357/178389006-5de884e9-4955-45c8-8171-6197cf9c85af.png)

With the shadow selected, change its subtype to 1, which indicates that it is a shading subtype.

![img-17](https://user-images.githubusercontent.com/24687357/178389017-7ce4e96d-4c13-43b3-a696-e99a3958c99e.png)

Now it is possible to place it on the map, even if it appears visibly above in the editor, when loading the map into the game it will be properly superimposed.

![img-18](https://user-images.githubusercontent.com/24687357/178389045-877c47ae-2bd7-47dc-9592-c851c0699056.png)

However, when testing the map, a small problem will arise, where are the skills?

![img-19](https://user-images.githubusercontent.com/24687357/178400600-42229292-45ed-4239-a095-5c406064f7ab.png)

![img-20](https://user-images.githubusercontent.com/24687357/178389062-b274c628-44e7-426b-80d9-df0b9e6f5db2.png)

Let's go back to the triggers session created in Tutorial 2.

![img-21](https://user-images.githubusercontent.com/24687357/178389103-aceb999f-4cac-4aae-9d4b-3d23576a57a6.png)

And in the "triggers" group add the following code below:

`{   
            "events":
            [
                {"event": "initialization"}
            ], 
            "then": 
            [
                {"action" : "set-gold-all-players", "integerValue": 5000}, 
                {"action" : "game-select-subclass"}
            ]
        }`

![img-22](https://user-images.githubusercontent.com/24687357/178389109-d63e213b-1d39-4b11-875e-ffad02844244.png)

{"event": "initialization"} -> indicator that triggers the event, in this case when opening the map.

{"action" : "set-gold-all-players", "integerValue": 5000} -> add gold for the player.

{"action" : "game-select-subclass"} -> opens the subclass selection menu according to the selected class, same as in Campaign.

Once this is done, it is now possible to save the file and test it in the game.

![img-23](https://user-images.githubusercontent.com/24687357/178389128-96066620-c4df-4d71-bd78-9eb46d05dc5d.png)

![img-24](https://user-images.githubusercontent.com/24687357/178389141-ec1e34bd-d138-4448-9cdc-1ca19b37f51d.png)

![img-25](https://user-images.githubusercontent.com/24687357/178389150-01ed41b7-4b81-4999-821c-eacb5a3a64fd.png)

#

[Return to Wiki](https://github.com/boltcraft/realm-editor/wiki/realm-editor)