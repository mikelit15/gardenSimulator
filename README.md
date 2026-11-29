# Garden Creator

Garden Creator is a JavaFX desktop application for exploring a practical question: **what could I plant in this Delaware garden, and which butterflies and moths could those plants support?** You describe the soil, light and moisture, sketch the bed to scale, lay out plants and see what the planting costs. The final screen identifies butterflies and moths associated with the species you placed. The application was built as a CISC275 course project.

![Garden Creator’s planting screen with two plants in a freehand bed, a plant profile on the left, a tray below and budget and wildlife totals on the right.](docs/images/garden-planting.png)

*A shaded bed planted with toadshade and Small's ragwort. The panel on the left describes the ragwort. On the right, the original $150 budget has $138 left, the plant count is two and the Butterfly Total is three.*

## Choosing plants for a particular site

**Home** opens with a welcome screen. **Info** explains the Delaware native-plant focus and links to the Mt. Cuba Center. On **Inputs**, one budget and one set of growing conditions apply to the whole bed. You can choose clay, sandy or loamy soil, shade, partial sun or full sun, and dry, moist, wet or flooded ground. **Save Your Specifications** sends those choices to the model. It compares all three growing conditions with the catalog entries. The budget affects the running cost after placement and does not narrow the plant list. [Input screen](src/main/java/InputScreen.java) · [Matching rules](src/main/java/Garden.java)

![Inputs screen with a $150 budget, loamy soil, full sun and moist ground selected.](docs/images/garden-inputs.png)

*The sun setting changes which plants you can place. For full sun in this example, the model found seven candidates, including sweet crab apple and black walnut. Changing just the sunlight to shade produced the three candidates in the planting example: toadshade, Small's ragwort and Virginia strawberry.*

Five of those seven full-sun records actually say `Full` in the CSV. New England aster says `Partrial` and Nuttall's mudflower says `Partia`. The importer assigns full sun to an unrecognized sunlight value, which explains why those two appear in this search. [Sunlight conversion](src/main/java/Model.java)

## Drawing the bed and setting its scale

On **Draw**, drag across the green canvas to trace the shape of the bed. **Set Scale** asks how many feet the long side of the blue reference rectangle represents. Its short side represents one fifth of that distance. The example below uses six feet, making the short side 1.2 feet. The same scale determines the size of the plant circles in the layout. The application takes you back to the drawing screen if you try to plant before entering a positive scale.

![Drawing screen showing a freehand bed outline and a blue scale marker labeled 6.0 feet by 1.2 feet.](docs/images/garden-outline.png)

*Save Drawing carries this outline into the planting screen. Reset Drawing clears the canvas so you can trace another bed.*

The outline is a visual guide. The application stores the drawing as an image and draws the plants over it. You decide which side of the line a plant belongs on. **Save Shape** exports the outline as a transparent PNG. **Upload Shape** targets the background image on the planting screen and depends on that view having been initialized. [Drawing and PNG export](src/main/java/DrawScreen.java)

## Arranging plants and tracking the budget

The tray across the bottom of **Add Plants** contains the available plant photos. Hover over one to see its common and scientific names, the project's price and the catalog's count of associated butterflies and moths. Drag a plant from the tray onto the bed. Its circle changes from a standard thumbnail to a footprint sized using the catalog's root-spread value and your scale. Drag a placed plant again to reposition it. A red shadow warns when its bounds overlap another plant's bounds. You can still leave it there.

The right panel keeps four running figures. Here is what the application recorded in one planting session:

| Plant added | Project price | Budget left | Plant Total | Butterfly Total |
| --- | ---: | ---: | ---: | ---: |
| Start with an empty shaded bed | | $150 | 0 | 0 |
| Toadshade (*Trillium sessile*) | $6 | $144 | 1 | 2 |
| Small's ragwort (*Packera anonyma*) | $6 | $138 | 2 | 3 |

Right-click a placed plant and confirm **Compost** to remove it and reverse its contribution to the running figures. At zero or below, a budget dialog lets you enter a new total, dismiss the warning once or suppress future warnings. Prices come from the application. Its plant class defines $20 and $6 prices, but the catalog importer compares the woody flag by Java string identity, which can cause woody entries to receive the $6 price too. [Plant placement](src/main/java/AddPlantsScreen.java) · [Root-spread display](src/main/java/PlantView.java) · [Pricing](src/main/java/Plant.java)

## Reading the butterfly and moth gallery

**Show Leps** uses the plants actually placed in the bed. “Leps” is short for Lepidoptera, the group that includes butterflies and moths. Hover over a gallery photo to see its common and scientific names. In this bed, toadshade contributed the Black-patched Clepsis Moth (*Clepsis melaleucana*), and Small's ragwort contributed the Serpentine Webworm (*Herpetogramma aeglealis*).

![Detail of Show Leps with two moth photographs and the Serpentine Webworm’s scientific and common names.](docs/images/garden-species.png)

*The same two-plant garden produced two gallery entries. Here the pointer is over the Serpentine Webworm.*

The gallery and **Butterfly Total** answer different questions. The total adds the numeric host count printed in each plant's catalog row. For toadshade and Small's ragwort that is 2 + 1. The gallery instead looks up named associations in the wildlife list and shows each matching name once. The current importer keeps only the first named association from each plant's row, even when the row lists more. That explains how this bed can show a total of three and photos of two species. These are catalog associations, not observations of wildlife visiting the bed. [Catalog importer](src/main/java/Model.java) · [Gallery](src/main/java/LepScreen.java)

Repeated plantings reveal another difference. Two specimens of the same plant each add to the cost and running counts, but the gallery keeps one entry for their shared host plant. Composting either specimen removes that entry. Its moth can therefore disappear from the gallery while the second specimen is still visible in the bed. [Plant removal and species tracking](src/main/java/Garden.java)

## What you can save or revisit

**Save Drawing** keeps the outline in memory for the planting screen. **Save Shape** produces a reusable PNG of the outline alone. The top-level **Save Garden** and **Load Garden** controls are unfinished. Saving the two-plant example failed because the program tries to serialize a set of `Plant` objects and `Plant` does not implement `Serializable`. The load dialog filters for `.txt` and expects a different object type from the one the save path writes. Use a screenshot to keep a record of a populated layout.

Returning to **Add Plants** can also change the figures. In the example above, returning from the gallery left both plants in the model but reset the model's remaining budget to $150 and Butterfly Total to zero. Record the totals before leaving the planting screen. **Restart** asks for confirmation, returns to Home and clears the input selections, drawing and visible planting and wildlife areas. [Screen navigation](src/main/java/AScreen.java) · [State updates](src/main/java/Controller.java) · [Save and load](src/main/java/Model.java)

## Data and implementation

The [plant catalog](src/main/resources/plants.csv) contains 82 plant records with names, a photo URL, root spread, site conditions and wildlife associations. The separate [wildlife catalog](src/main/resources/leps.csv) contains 142 common and scientific name pairs. The application reads both files locally. Java's URL connection loads the plant photographs from the individual hosts listed in the plant CSV. A failed request or unsupported image can leave a candidate without a usable thumbnail. The wildlife gallery uses [bundled photographs](src/main/resources/img/leps/) instead.

[View](src/main/java/View.java) switches between the JavaFX screens. The [controller](src/main/java/Controller.java) connects mouse actions and form submissions to the garden model, which tracks site preferences, candidate plants and placed species. JavaFX Canvas records the freehand outline, and the Swing bridge and Java Image I/O write the PNG. For a visual map of the project, see the [final class diagram](FinalUML.PNG), [generated Java documentation](doc/index.html) or the [team's Asana board](https://app.asana.com/0/1200151536873061/board), which may require access.

## Running the application

The walkthrough used Windows, JDK 19 and the JavaFX 20.0.1 SDK with `View` as the entry point. Keep `src/main/resources` on the classpath. The source opens the plant file as both `Plants.csv` and `plants.csv`, so the verified commands use a loose resources directory on a case-insensitive filesystem. [Windows build and launch commands](https://github.com/mikelit15/gardenSimulator/blob/edfc686d1355a8eb80366bf253110353f388159d/README.md#run-on-windows) · [Original Gradle build using JavaFX 12](build.gradle)
