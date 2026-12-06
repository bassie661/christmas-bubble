# Christmas Bubble for Home Assistant

Your light switch asked for a Christmas bonus. It got a chalet, seventeen pine trees and a chimney it now has to maintain.

Give a Bubble Card light slider or switch a little Alpine village of its own. Turn on a switch and morning comes to the village. Raise a dimmer above 50% and daylight rolls in. Pines sway in the wind, smoke drifts from the chimneys and snow settles on the roofs.

A Christmas gift for anyone who thought their light switch needed a ski resort.

## Installation

1. Install [Bubble Card](https://github.com/Clooos/Bubble-Card#installation) through HACS.
2. Download [christmas-buttons.zip](https://github.com/bassie661/christmas-bubble/releases/download/v1.0.5/christmas-buttons.zip) and unzip it. Copy `dashboard-christmas-snow.js` into the `www/` folder in your Home Assistant configuration directory. If you just created the folder, restart Home Assistant once.
3. Go to **Settings → Dashboards → ⋮ → Resources**. Add `/local/dashboard-christmas-snow.js?v=1.0.5` and choose **JavaScript module**. If Resources is hidden, turn on Advanced Mode in your profile.
4. Add a **Manual** card to your dashboard. Paste the [light slider example](examples/light-slider.yaml), the [switch example](examples/switch.yaml) or [both cards together](dashboard.yaml). Replace the example light or switch with your own entity ID, save and reload the dashboard.

### Updating an existing village

Replace `dashboard-christmas-snow.js` with the new copy, change the resource URL to `v=1.0.5` and reload the dashboard. Keep any existing wind or motion parameter. If you’re upgrading from v1.0.2 or earlier, also update the `styles:` block in each Christmas card from the matching example.

## Make the village yours

Edit your card and open **Christmas scenery**. The preview shows your changes as you go.

- **Trees and chalets** — Plant up to 36 pines and add up to 8 chalets. Set either count to zero to leave them out. Pick a side for your village, choose the size of the houses and decide how closely they huddle together.
- **Shuffle layout** — Try a new arrangement. If you liked the last one better, use the arrows to go back and forth before saving.
- **Scenery code** — Found a keeper? Click the copy icon beside the code to save it somewhere or send it to a friend. Paste it into another card’s **Scenery code** field, select **Apply code** for a preview, then **Save**. The trees, chalets and stars line up across phones and desktops. Each button still controls its own light and weather.
- **Snowing and Wind** each offer Normal, Never and Always. Normal lets storms and gusts come and go. Try Always snowing with Never wind for a steady snowfall in still air. The separate wind direction setting lets neighbouring cards share a direction.
- **Day / night** follows the device in Normal. Choose Always day for sunlight or Always night for a dark sky. The icon still shows the device state. In Always night, hovering over or dragging a dimmer briefly reveals daylight and the slider fill.
- **Icon and badge** — Keep the usual look, or bring the controls in front of the snow with a tinted or solid background.
- **Twilight edge** — On a slider, choose how softly daylight blends into night. Use 0 for a sharp edge and 10 for the softest fade, or link a Number helper to adjust it from your dashboard.

<details>
<summary>YAML options</summary>

Set these keys alongside `entity` in the card YAML.

| Setting | Values |
| --- | --- |
| `christmas_trees`, `christmas_houses` | 0–36 trees and 0–8 chalets. Defaults are 4 trees on a slider, 7 on a switch and 1 chalet. |
| `christmas_house_position` | `left`, `center` (default), `right`, `spread` |
| `christmas_house_size`, `christmas_house_clustering` | `smaller`, `normal`, `bigger` for size. `tight`, `normal`, `loose` for spacing. Both default to `normal`. |
| `christmas_seed`, `christmas_profile` | Layout seed and landscape style (`slider` or `switch`). Applying a scenery code fills these in for you. |
| `christmas_wind` | `shared`, `left`, `right`, `independent`. Omit to follow the dashboard wind. |
| `christmas_always_snowing`, `christmas_always_windy` | `normal` (default), `never`, `always`. Existing `true` selects Always and `false` selects Normal. |
| `christmas_always_night` | `normal` (default), `day`, `night`. Existing `true` selects Always night and `false` selects Normal. |
| `christmas_controls` | `default`, `tinted`, `solid` |
| `christmas_twilight` | 0–10 (default 6), or a Number helper such as `input_number.christmas_twilight`. Sliders only. |

For YAML-managed dashboard resources, use the installation URL with `type: module`. The dashboard wind defaults to `shared`. To change it, append a parameter such as `&wind=left` to the resource URL.

Append `&motion=still` to keep the winter scenery and its day/night response without continuous animation.

</details>

## Previews

<img src="previews/winter-buttons-en-v1.0.2-r2.gif" width="374" alt="Christmas light slider at 0% and tree switch on">

**Shared wind**

<img src="previews/shared-wind-en-v1.0.2-r2.gif" width="374" alt="Two cards with the same wind direction and independent snowfall">

**Switch on/off**

<img src="previews/switch-en-v1.0.2-r2.gif" width="374" alt="Tree switch transitioning between night and daylight">

<details>
<summary>Slider previews: dimming and twilight edge</summary>

<img src="previews/dim-v1.0.2-r2.gif" width="374" alt="Dimmer at 0%, 26% and 62% brightness">

<img src="previews/twilight-edge-v1.0.2-r2.gif" width="374" alt="Twilight edge widths of 0, 6 and 10 at 45% brightness">

</details>

**Star twinkle**

<img src="previews/twinkle-en-v1.0.2-r2.gif" width="374" alt="Star twinkling above the village at night">

<details>
<summary>Snowstorm</summary>

<img src="previews/storm-en-v1.0.2-r2.gif" width="374" alt="Wind bending the pines and blowing snow past the chalets">

</details>

[Home Assistant Community discussion](https://community.home-assistant.io/t/christmas-bubble-it-started-with-a-bit-of-snow-on-my-balcony-light-slider/1036838) · [Release notes](CHANGELOG.md) · [MIT license](LICENSE.txt)
