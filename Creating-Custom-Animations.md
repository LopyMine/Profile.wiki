# About Custom Animations

Custom Animation in PatPat mod can be created via vanilla resourcepacks. Basicly, your resourcepack must have two main files, it's:
- Animation Texture
- Animation Settings
- (**Optional**) Animation Sound(s) 

Let's try to create our own resourcepack with custom animation for PatPat Mod.

# Custom Animation Texture
One of the main things in custom animation is the **animation texture**. Basically, your texture just will store all frames of your animation in one `.png` texture. Let's try to create texture which will store animated 2D piston.

1) First, we need to get side piston texture

[Picture here]

2) Second, we need to open it, add some frames, and edit each

*I will use Aseprite for this, you can use any other program*

[Picture here]

2.1) Let's add some frames

[Picture here]

2.2) Let's animate each frame

[Picture here]

3) Let's save our texture and done! 

[Picture here]

# Custom Animation Settings

Now we need to create config file for our animation. It can be only in `.json` and `.json5` format. We will use `.json5` to comment each setting.

1) First, let's find out what options exist:

# Описание параметров конфигурации
### `version` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Параметр указывает на версию конфигурационного файла. Он необходим для того, чтобы мод мог определить версию конфига и обрабатывать параметры соответственно. Если конфигурационный файл был создан в старой версии, мод уведомит о необходимости его обновления. Если же файл создан в более новой версии, мод попросит обновления для поддержки новых параметров. Обычно указывается максимальная версия, соответствующая используемым параметрам. Указывается строка с 3 числами через точку без пробелов

### `priority`
> Версия: 1.0.0 | Значение по умолчанию: 0

Параметр указывает на приоритет конфигурационного файла. Файлы анимации из одного ресурс пака выбираются по порядку убывания приоритета. Если приоритет одинаковый, то сравниваются пути файлов (например '/setting/test1/custom_hand.json' и '/setting/test2/custom_hand.json'). Указывается число от `-2147483648` до `2147483647`
> Старайтесь избегать крайностей, не ставьте параметр в максимальное или минимальное значение, диапазона [-10000, 10000] более чем достаточно!

### `animation` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Содержит параметры анимации, такие как параметры кадра и звук. Принимается объект animation. [Описание параметров объекта 'animation'](#описание-параметров-объекта-animation)

### `override`
> Версия: 1.0.0 | Значение по умолчанию: false

Параметр указывает??? Принимает логические значения `true` или `false` (Да/Нет)

### `blacklist`
> Версия: 1.0.0 | Значение по умолчанию: false

Параметр указывает, является ли список entities черным списком. Принимает логические значения `true` или `false` (Да/Нет)
* Если значение `false`, то анимация применяется только на сущности, перечисленных в поле [entities](#entities-)
* Если значение `true`, то анимация применяется на все сущности, не перечисленных в поле [entities](#entities-)

### `entities` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

В данном параметре перечислены сущности, на которых действует данная анимация или наоборот, если значение [blacklist](#blacklist) = `true`. Если нужно указать один тип сущности, то параметр может быть просто значением (строкой например), в других случаях указывается список значений. Значением является либо строка - тип сущности (например 'minecraft:player'), либо объект entity. [Описание параметров объекта 'entity'](#описание-параметров-объекта-entity). Также можно сразу указать всех сущностей строкой `'all'`

## Описание параметров объекта 'animation'
### `texture` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

В параметре указывается путь до текстуры, которая будет отображаться при проигрывании анимации. Указывается строка - путь до текстуры. Также можно указать идентификатор пространства (по английски: namespace) в формате `'namespace:путь'` (По умолчанию в модификации namespace = patpat, стандартные текстуры майнкрафта лежат в namespace = minecraft). Грубо говоря, namespace это название папки в ресурс паке после корневой папки 'assets'. Так же в пути необязательно указывать папку 'textures/', если она отсутствует, мод добавит её самостоятельно. Если у текстуры несколько кадров, каждый кадр должен иметь одинаковую ширину.  
**Внимание:** Текстура должна всегда располагаться в папке 'textures/', т.к. мод ищет ее там!

### `duration` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Параметр указывает длительность анимации в миллисекундах. Принимает положительное целое число.

### `frame` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Указывает параметры кадров. Принимает объект frame. [Описание параметров объекта 'frame'](#описание-параметров-объекта-frame)

### `sound` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Указывает звук, который будет проигрываться с анимацией. Принимает строку `'namespace:звук'` (Её можно взять из команды /playsound "Название звука", например `minecraft:entity.goat.screaming.ambient`) или объект sound. [Описание параметров объекта 'sound'](#описание-параметров-объекта-sound)

## Описание параметров объекта 'frame'
### `totalFrames` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Указывает итоговое количество кадров в текстуре. Принимает целое число.

### `scaleX`
> Версия: 1.0.0 | Значение по умолчанию: 0.9

Указывает коэффициент ширины текстуры в мире. Если число будет в 2 раза больше, текстура станет в 2 раза шире. При значении 1 текстура масштабируется до 1 блока, сохраняя пропорции. Принимает дробное число.

### `scaleY`
> Версия: 1.0.0 | Значение по умолчанию: 0.9

Указывает коэффициент высоты текстуры в мире. Если число будет в 2 раза больше, текстура станет в 2 раза выше. При значении 1 текстура масштабируется до 1 блока, сохраняя пропорции. Принимает дробное число.

### `offsetX`
> Версия: 1.0.0 | Значение по умолчанию: 0.0

Указывает смещение текстуры по горизонтали относительно центра. Принимает дробное число.

### `offsetY`
> Версия: 1.0.0 | Значение по умолчанию: 0.0

Указывает смещение текстуры по вертикали относительно центра. Принимает дробное число.

### `offsetZ`
> Версия: 1.0.0 | Значение по умолчанию: 0.0

Указывает смещение текстуры по глубине относительно центра, чем больше значение, тем дальше анимация от игрока и наоборот. Принимает дробное число.

![Desktop2024 05 27-22 04 37 01](https://github.com/nikita51bot/nikita51bot/assets/89354519/24f8cb5d-6fa4-4b17-af2c-7c06403c5452)

## Описание параметров объекта 'sound'
### `id` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Указывает идентификатор звука, который будет проигрываться с анимацией. Принимает строку `'namespace:звук'`.

### `minPitch`
> Версия: 1.0.0 | Значение по умолчанию: 1.0

Указывает минимальное значение тональности звука. Принимает дробное число.

### `maxPitch`
> Версия: 1.0.0 | Значение по умолчанию: 1.0

Указывает максимальное значение тональности звука. Принимает дробное число.

### `volume`
> Версия: 1.0.0 | Значение по умолчанию: 1.0

Указывает громкость звука. Принимает дробное число.

## Описание параметров объекта 'entity'
### `id` ![required](https://www.iconsdb.com/icons/download/red/star-11-16.ico)
> Версия: 1.0.0

Указывает тип сущности. Принимает строку (например `'minecraft:player'`).

### `name`
> Версия: 1.0.0

Указывает имя сущности. Имя сущности это строка, которая отображается над ней при наведении (Либо имя игрока, либо сущность с биркой), не имя типа сущности. Если имя не указано, то анимация будет работать на сущности с любым именем. Принимает строку.

### `uuid`
> Версия: 1.0.0

Указывает uuid сущности (уникальный идентификатор). Это можно использовать например на игроке, даже если он поменяет имя, идентификатор его сохранится и анимация продолжит с ним. Если идентификатор не указан, то анимация будет работать на сущности с любым идентификатором. Принимает строку (Например `'192e3748-12d5-4573-a8a5-479cd394a1dc'`).

## Пример файла конфигурации
```json5
{
	"version": "1.0.0",
	"priority": 1, // Опционально, по умолчанию 0

	"animation": {
		"texture": "patpat:textures/test1/custom_hand.png",
		"duration": 230, // Длительность анимации в миллисекундах
		"frame": {
			"totalFrames": 3, // Количество кадров в текстуре
			"frameWidth": 161, // Ширина кадра в мире, относительно ширины кадра текстуры
			"frameHeight": 161, // Высота кадра в мире, относительно ширины кадра текстуры
			"offsetX": 0, // Опционально, по умолчанию 0, поддерживает числа через точку, например 0.543, 0.2, 0.00002
			"offsetY": 0, // Опционально, по умолчанию 0, поддерживает числа через точку, например 0.543, 0.2, 0.00002
			"offsetZ": 0  // Опционально, по умолчанию 0, поддерживает числа через точку, например 0.543, 0.2, 0.00002
		},
		"sound": {
			"id": "patpat:bonk",
			"minPitch": 0.9, // Опционально, по умолчанию 1
			"maxPitch": 1.2, // Опционально, по умолчанию 1
			"volume": 2.5 // Опционально, по умолчанию 1
		}, // Или вы можете использовать "sound": "patpat:bonk"
	},

	"override": false, // Опционально, по умолчанию 'false'
	"blacklist": false, // Опционально, по умолчанию 'false'

	"entities": [
		"minecraft:goat",
		"minecraft:cat",
		{
			"id": "minecraft:player",
			"name": "LopyMine", // Опционально
			"uuid": "192e3748-12d5-4573-a8a5-479cd394a1dc" // Опционально
		},
		{
			"id": "minecraft:player",
			"name": "nikita51", // Опционально
			"uuid": "7b829ed59b74428f9b4dede06975fbc1" // Опционально
		}
	], // Также вы можете использовать "entities": "minecraft:goat", для одной сущности
}
```

## Custom Animations Priority
Yes, each custom animation has own priority.
When someone interacting with entity, the first custom animation will be used that meets three criteria:
- Entity Type
- Entity Name (if present in custom animation)
- Entity UUID (if present in custom animation).

If there are some custom animations that meets the criteria, then the order is adjusted as follows:
* If custom animations are in different resource packs, then will be used custom animation from resourcepack with a higher priority will be used
* If custom animations are in the same resource pack, then will be used custom animation with the higher [priority](#priority).
* * If the priority is the same, then it's sorted based on the file path.

# Custom Animation Sound(s)



