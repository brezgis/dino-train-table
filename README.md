# Dino Junction

This is exactly what it sounds like. It is a train table where the cars are dinosaurs (or other prehistoric animals).

**Play it at [brezgis.com/dino-train-table](https://brezgis.com/dino-train-table/).**

![A plesiosaur car being lifted out of the tray and set down on the wooden track](docs/demo.webp)

| | |
|---|---|
| ![A train turning round after its engine is tapped](docs/turn-around.webp)<br>Tap an engine and its whole train turns around. | ![A switch lever being flipped as a train comes up to the junction](docs/switch.webp)<br>Flip a switch lever and the next train goes over the bridge. |
| ![Two engines stopped nose to nose beside the lake](docs/argument.webp)<br>Two trains that meet nose to nose will argue about it. | ![One train crossing the bridge while another passes underneath](docs/bridge.webp)<br>One train takes the bridge while another passes underneath. |

You open the page and you are sitting at a wooden train table. A couple of trains are already
trundling around, and the rest of the animals wait in the tray at the side. There are no goals, no score, and
no settings.

## Things a hand can do

- **Pick anything up** and put it somewhere else, whether that is a rail, the felt, or the tray. The wild
  dinosaurs grazing on the felt move too.
- **Tap an engine** and its whole train turns around and heads back the other way.
- **Tap an animal** and a little caption below the table introduces it. Each one chimes its own note when picked up.
- **Tap a switch lever** (the yellow-knobbed pins at the junctions) to choose where the track sends the trains.
- Drop cars **behind** an engine and they couple on. Leave them **in front** and the engine has to push. If
  there are too many it bogs down, puffing hard, and after a while gives up and backs away.

The trains have some manners of their own. Two trains meeting nose to nose will argue about it for a moment,
and the smaller one usually backs down. They take turns at the switches, and a car left standing on the points
gets nudged clear. A lever flipped under a moving train splits it, and the loose cars roll on a little way by
themselves. This is a feature, as anyone who grew up with a wooden train set knows.

The volcano is mostly dormant. Mostly.

## The table

You could actually build this layout from a box of wooden track. Every curve is the same standard
eighth-of-a-circle piece, every switch is a straight leg plus one of those curves, and the whole thing closes up
exactly. An oval runs over the lake on a low trestle and through the mountain in a tunnel. Across the middle,
two diagonals make an X, and one of them climbs a ramp and crosses the other on a bridge. Along the bottom, a
passing siding makes a two-track station. There are six switches in all.

## Run it

It is plain SVG and one script, with no dependencies and no build. You can open `index.html` straight from
disk, or serve the folder.

```sh
git clone https://github.com/brezgis/dino-train-table.git
cd dino-train-table
python3 -m http.server 8000
# open http://localhost:8000
```

## Licence

[MIT](LICENSE)
