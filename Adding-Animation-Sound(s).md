And finally, let's try to add our own sound for custom animation. Actually, there is nothing new if you ever added custom sounds to game with resource packs.

## Converting Sound From `.mp3` to `.ogg`

1) First, we will need to get our sound. For example, I downloaded the piston activation sound from Internet, but it's `.mp3` which is wrong us.

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/adding_sound_2.png?raw=true" width="600px" alt="showcase"/>

2) **Because we will need to convert our sound from `.mp3` to `.ogg`. For it, you can use any online converter. You cannot just rename file!** 

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/adding_sound_1.png?raw=true" width="600px" alt="showcase"/>

3) Good, now we have the right sound. All that remains is to register this sound.

## Registering Sound

1) First, we need to put this sound to `assets/namespace/sounds/` folder (for us `namespace` will be `patpat` folder).
   Second, we need to create file at `assets/namespace/sounds.json` and register our sound in it. You can read this [wiki](https://minecraft.fandom.com/wiki/Sounds.json) to know more about this file.

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/adding_sound_0.png?raw=true" width="600px" alt="showcase"/>

Here is a simple example of this file content:

`sounds.json`
```json
{
	"here_you_must_write_unique_sound_id": {
		"sounds": [
			"namespace:here_you_must_write_your_sound_name_from_sounds_folder"
		]
	}
}
```

2) Let's edit it for us:

`sounds.json`
```json
{
	"patpat_piston_sound_id": {
		"sounds": [
			"patpat:piston_sound"
		]
	}
}
```

3) Finally, let's tell PatPat Mod, which sound we want to play with animation.
   For it, we need to edit `animated_piston.json5`.
   Also, we will specify min/max pitch, and volume for our sound.

Here is what we want to add:

`animated_piston.json5`
```json5
{
	// ...
	"animation": {
		// ...
		"sound": {
			"id": "patpat:patpat_piston_sound_id",
			"min_pitch": 0.5,
			"max_pitch": 1.5,
			"volume": 0.8
		},
		// ...
	}
	// ...
}
```

<details>
<summary>See Full File</summary>
<br>

`animated_piston.json5`
```json5
{
	"version": "1.0.0",
	"animation": {
		"texture": "patpat:textures/animated_piston.png",
		"duration": 300,

		"sound": {
			"id": "patpat:patpat_piston_sound_id",
			"min_pitch": 0.5,
			"max_pitch": 1.5,
			"volume": 0.8
		},

		"frame": {
			"totalFrames": 5,

			"scaleX": 1,
			"scaleY": 1,

			"offsetX": 0,
			"offsetY": 0,
			"offsetZ": 0
		}
	},
	"entities": [
		"minecraft:zombie"
	]
}
```

</details>

4) So, let's test our ready-to-use resource pack!

<p><a href="https://youtu.be/rNBidvtxwKg">
<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/video_preview_2.png?raw=true" width="450px" alt="showcase" title="*Open Video on YouTube*"/>
</a></p>

---

<p>

<a href="https://github.com/LopyMine/Profile/wiki/Creating-Animation-Config">
<img style="vertical-align: left" src="https://github.com/user-attachments/assets/54f3e415-214a-4a47-960d-f3b7ac4b5001" width="345px" alt="showcase"/>
</a>
<img style="vertical-align: left" src="https://github.com/user-attachments/assets/56794abc-206a-4127-9f97-8850473170cf" width="10px" alt="showcase"/>

<a href="https://github.com/LopyMine/Profile/wiki/Ready%E2%80%90To%E2%80%90Use-Resource-Pack">
<img style="vertical-align: left" src="https://github.com/user-attachments/assets/63b6b482-0936-48e6-9142-d0df19cf42ce" width="345px" alt="showcase"/>
</a>

</p>