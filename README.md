# Garden Creator

Plan a Delaware native-plant garden around the light, moisture, and soil at your site. Garden Creator filters its plant catalog using those three conditions. You can draw a planting area to scale, place plants within a budget, and see which butterflies and moths the selected plants support.

![Garden Creator's Inputs screen with a budget of 150, loamy soil, full sun, and moist conditions selected](docs/images/garden-inputs.png)

*These settings match entries in the catalog, including sweet crab apple and black walnut. Change one of the three growing conditions to try a different selection.*

## Run on Windows

The application uses JavaFX. JDK 19 and the Windows JavaFX 20.0.1 SDK compiled the project and opened its desktop interface. With `java` and `javac` on your PATH, open PowerShell in the repository root. Set the first path to the `lib` directory of your extracted JavaFX SDK.

```powershell
$fx = 'C:\Program Files\Java\javafx-sdk-20.0.1\lib'
$modules = 'javafx.controls,javafx.fxml,javafx.swing'
New-Item -ItemType Directory -Force build/manual | Out-Null
$sources = (Get-ChildItem src/main/java -Filter '*.java').FullName
javac --module-path $fx --add-modules $modules -d build/manual $sources
java --module-path $fx --add-modules $modules -cp 'build/manual;src/main/resources' View
```

Keep `src/main/resources` on the classpath. It supplies the plant data and the photos on the opening screens. The project reads the same file as both `Plants.csv` and `plants.csv`, so the command above uses a loose resources directory on a case-insensitive Windows filesystem. The [original Gradle build](build.gradle) specifies JavaFX 12 and requires a separately installed Gradle.

## Design a garden

1. Open **Inputs**. Enter a numeric budget, select soil, sunlight, and moisture, then click **Save Your Specifications**.
2. Open **Draw**. Drag across the canvas to trace a bed. Under **Set Scale**, enter the length in feet represented by the blue rectangle. Choose **Save Drawing** to carry the outline into the planting screen. **Save Shape** also lets you export the outline as a PNG.
3. Open **Add Plants** and drag a plant from the available selection onto your bed. Watch the remaining budget and plant total as you place it. The plant thumbnails load from image URLs in the catalog. If a host rejects a request, that plant can be missing from the tray even when it matches your settings.
4. Open **Show Leps** to see the butterflies and moths associated with the plants you placed. Hover over a species for its names.

The [plant catalog](src/main/resources/plants.csv) contains the growing conditions and species associations. The [Java sources](src/main/java/) implement the filters and placement controls. The course project also includes a [class diagram](FinalUML.PNG), [generated Java documentation](doc/index.html), and the [original Asana board](https://app.asana.com/0/1200151536873061/board) (access may be required).
