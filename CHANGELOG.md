# Christmas Bubble Cards release notes

## v1.0.5

- The animated scenery uses less rendering time by reusing tree artwork between small changes in wind and snow.
- The optional `motion=still` resource setting keeps the winter scenery visible without continuously animating it. The scene still follows the light level.

## v1.0.4

- Choose Normal, Never or Always for snowfall and wind independently, and Normal, Always day or Always night for the sky. Existing on/off settings keep their behaviour.

## v1.0.3

- Save or share a scenery code from the card editor. Paste it into another slider or switch to recreate the same village and star map, with lighting and weather set per button.

## v1.0.2

- Customize each button in the new **Christmas scenery** editor. Set tree and chalet counts, wind direction and slider twilight. Built-in help includes the installed version and a GitHub link.
- **Shuffle layout** previews a new village. Use the arrows to revisit layouts from the current editing session, then save your favorite.
- Choose chalet placement, size and spacing. Left and Right keep the whole village on the chosen side. Pines form groves along its edges, with smaller trees in front of chalet corners.
- **Always night** keeps the scene dark while the icon shows the device state. Hover over or drag the dimmer to reveal daylight and the slider fill. The percentage badge stays visible.
- **Always snowing** and **Always windy** work independently per button, including between storms and gusts. Chimney smoke appears lighter in daylight.
- Keep the default icon and badge styling, or bring both controls above the scenery with tinted or solid backgrounds.

## v1.0.1

- Each button supports `christmas_trees` (0–36) and `christmas_houses` (0–8) in YAML. Set either count to zero to hide it.
- Pines of different heights form groves in the foreground and background. In gusts, trunks and lower branches sway gently while the treetops bend freely.
- The largest Alpine chalet sits in the center, flanked by smaller chalets with varied roofs, timber finishes, balconies and window light. Even in dense groves, the facades stay visible. A small pine may stand at a front corner.
- Chimney smoke rises diagonally in a light breeze. Even in the strongest gusts, the plume stays short and full near the chimney and breaks into separate wisps at its downwind tip.
