# Garden Creator

Garden Creator is a Java desktop planner for Delaware native-plant gardens. Give it a budget and describe the site. It finds plants suited to those growing conditions, lets you arrange them on a drawing of your garden, and shows which butterflies and moths use the plants you chose.

![Garden Creator's Inputs screen with a budget of 150, loamy soil, full sun, and moist conditions selected](docs/images/garden-inputs.png)

*A $150 budget and a site with loamy soil, full sun and moist ground. Sweet crab apple and black walnut are among the catalog matches for this combination.*

## From a site description to a planting plan

The planner filters its [plant catalog](src/main/resources/plants.csv) by soil, light and moisture. The budget comes into play during planting. Each time you drag a plant into the bed, the garden records its price and updates your remaining budget and plant count. A plant can match the site and still be missing from the tray if its external thumbnail fails to load.

The **Draw** screen provides the outline for the planting bed. Trace a shape and set the length in feet represented by the scale marker. Saving the drawing carries the outline into **Add Plants**. **Save Shape** also exports a PNG. Once the bed has plants, **Show Leps** collects their associated butterfly and moth species so you can see what a planting choice supports.

## Inside the desktop application

- [Garden.java](src/main/java/Garden.java) keeps site preferences, candidate plants, placed species and costs together. The catalog supplies the species relationships.
- [DrawScreen.java](src/main/java/DrawScreen.java) uses a JavaFX canvas for drawing. JavaFX's Swing bridge and Java Image I/O convert the drawing into a PNG.
- [Controller.java](src/main/java/Controller.java) connects the garden model to the JavaFX screens. The [class diagram](FinalUML.PNG) and [generated Java documentation](doc/index.html) show how those screens and model objects fit together. The course team's [Asana board](https://app.asana.com/0/1200151536873061/board) may require access.

## Opening the planner

The verified Windows build used JDK 19, the JavaFX 20.0.1 SDK and the `View` entry point. Keep the resources directory on the classpath on a case-insensitive filesystem because the source uses both `Plants.csv` and `plants.csv`. See the [Windows build commands](https://github.com/mikelit15/gardenSimulator/blob/edfc686d1355a8eb80366bf253110353f388159d/README.md#run-on-windows) or the [original Gradle configuration](build.gradle), which specifies JavaFX 12.
