# About Custom Animations

Custom Animation in PatPat mod can be created through vanilla resource packs. Basically, your resource pack must have two main files, it's:
- Animation Texture
- Animation Config
- (**Optional**) Animation Sound(s)

Let's try to create our own resource pack with custom animation for PatPat Mod.

**To get started, I recommend downloading this template resource pack [here](#template-resource-pack) (it's wiki link). This is optional.**


# Custom Animation Texture
One of the main things in custom animation is the animation texture. Basically, your texture just will store all frames of your animation in one `.png` file.

Let's try to create texture which will store animated 2D piston.

1) First, we need to get side piston texture (I got it from Minecraft Assets):

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/creating_animation_texture_0.png?raw=true" width="600px" alt="showcase"/>

2) Second, we need to open it, rotate it, and add some frames:

*I will use Aseprite for this, you can use any other program*

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/creating_animation_texture_1.png?raw=true" width="600px" alt="showcase"/>

3) Let's animate each frame:

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/creating_animation_texture_2.png?raw=true" width="600px" alt="showcase"/>

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/creating_animation_texture_3.png?raw=true" width="600px" alt="showcase"/>

4) Let's save our texture and done!

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/creating_animation_texture_4.png?raw=true" width="600px" alt="showcase"/>

# Custom Animation Config

Now we need to create a config file for our animation. It can be only `.json` and `.json5`. You can put this file in any subfolder of the `assets/patpat/` folder.

1) First, let's find out what options exist:

## Main Options
### `version` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `String` | Example: `1.5.2`

Indicates a version of the config file. This is necessary so that in the future the mod can process old config options. Specify a string with three numbers separated by a dot without spaces.

---

### `priority` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Integer` | Example: `10` | Default Value: `0`

Indicates priority of custom animation. Specify a number from `-2147483648` to `2147483647`.

**Try to avoid MIN and MAX values, range [-10000, 10000] is more than enough!**

<details>
<summary>How Priority Works?</summary>
<br>

>Each custom animation has its own priority.
>When someone interacts with an entity, the first custom animation will be used that meets three criteria:
>
>- Entity Type
>- Entity Name
>- Entity UUID
>
>If there are some custom animations that meet the criteria, then the order is adjusted as follows:
>* If custom animations are in different resource packs, then will be used custom animation from resource pack with a higher priority will be used
>* If custom animations are in the same resource pack, then will be used custom animation with the higher [priority](#priority-img-srcimgoptionalpng-width60px-altstatus).
>* * If the priority is the same, then it's sorted based on the file path.
</details>

---

### `animation` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | See "[About "animation" Object](#about-animation-object)"

Contains animation settings, like duration, sounds, etc.

---

### `blacklist` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Boolean` | Example: `false` or `true` | Default Value: `false`

Switch `entities` list to whitelist[false] mode, or blacklist[true].
* If `true`, then the list will work like a blacklist. Will be accepted all entities, except entities from `entities` list
* If `false`, then the list will work like a whitelist. Will be accepted only entities from `entities` list

---

### `entities` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | See "[About "entity" Object](#about-entity-object)"

Contains entities on which this animation will play. You can set it to `all` to select all entities.

---

## About "animation" Object
### `texture` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `String` | Example: `patpat:textres/path/to/texture.png`

Contains a path to texture that will be used on playing animation.

**All animation textures should be in 'textures/' folder, because mod will search texture in this folder!**

---

### `duration` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Integer` | Example: `300`

Indicates animation duration in ms. Cannot be negative.

---

### `frame` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | See "[About "frame" Object](#about-frame-object)"

Contains frame settings, like total frames count, offsets, scaling, etc.

---

### `sound` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | See "[About "sound" Object](#about-sound-object)"

Indicates a sound that will be played with animation, and optionally sound min/max pitch and volume.

---

## About "frame" Object
### `totalFrames` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Integer` | Example: `5`

Indicates total frames at your [texture](#custom-animation-texture).

---

### `scaleX` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `1.5` | Default Value: `0.9`

Indicates texture scaling by X axis. For example, if the value is `2.0`, then the texture will be two times larger.

---

### `scaleY` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `1.5` | Default Value: `0.9`

Indicates texture scaling by Y axis. For example, if the value is `2.0`, then the texture will be two times larger.

---

### `offsetX` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `-1.5` | Default Value: `0.0`

Indicates texture offset by X axis.

---

### `offsetY` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `1.5` | Default Value: `0.0`

Indicates texture offset by Y axis.

---

### `offsetZ` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `-1.5` | Default Value: `0.0`

Indicates texture offset by Z axis.

---

## About 'sound' Object
### `id` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/required.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `String` | Example: `patpat:pat_sound`

Indicates sound id.

---

### `minPitch` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `1.5` | Default Value: `1.0`

Indicates min value of sound pitch.

---

### `maxPitch` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `1.5` | Default Value: `1.0`

Indicates max value of sound pitch.

---

### `volume` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `Double` | Example: `1.5` | Default Value: `1.0`

Indicates volume of sound.

---

## About 'entity' Object
### `id` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `String` | Example: `minecraft:pig`

Indicates an entity type. If not present, PatPat mod will pass comparing this option.

---

### `name` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `String` | Example: `My Cute Dog`

Indicates an entity name. Entity name means entity name, not entity type name. For example, I named my dog to `My Cute Dog` and I want to use my animation only for entities, which has this name, then I should write here `My Cute Dog`.

---

### `uuid` <img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/optional.png?raw=true" width="60px" alt="status"/>
> Version: `1.0.0` | Type: `String` | Example: `192e3748-12d5-4573-a8a5-479cd394a1dc`

Indicates entity UUID. Usually you will use it to specify your animation on a specific player, which has its own unique UUID. For example, I want to use my animation only at player `LopyMine`, I will write here his UUID: `192e3748-12d5-4573-a8a5-479cd394a1dc`.

## Example of Custom Animation Config

PatPat Mod has own example of Custom Animation Config with all options, you can look at it [here]().

## Creating Own Custom Animation Config

Well, now we know what options exist.

1) Let's try to create our own simple config file based on this [example](#example-of-custom-animation-config):

`animated_piston.json5`
```json5
{
	"version": "1.0.0",
	"animation": {
		"texture": "patpat:textures/animated_piston_texture.png",
		"duration": 300,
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

2) Let's save it in the same directory where we saved the texture:

<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/creating_animation_config.png?raw=true" width="600px" alt="showcase"/>

3) Let's try to load our resource pack in game and pat zombie

<p><a href="https://youtu.be/sst0NKRAGnQ">
<img src="https://github.com/LopyMine/Profile/blob/main/img/wiki/video_preview_1.png?raw=true" width="450px" alt="showcase" title="*Open Video on YouTube*"/>
</a></p>

4) How we can see it works, but we don't hear any sounds because we forgot to add custom sound for our animation. Let's do it:

# Custom Animation Sound(s)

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

# Example Ready-To-Use Resource Pack

If you want, you can download ready-to-use resource pack with custom animation **[here](https://github.com/LopyMine/Profile/tree/main/files/Ready-To-Use%20Resource%20Pack)**. This resource pack was based on this wiki. You can do whatever you want with it for free, use/change, etc.

# Template Resource Pack

If you want, you can download template resource pack **[here](https://github.com/LopyMine/Profile/tree/main/files/Template%20Resource%20Pack)**. This resource pack just contains some folders and files which you will need to edit. You can do whatever you want with it for free, use/change, etc.
