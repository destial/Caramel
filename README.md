# Caramel

![Caramel editor](https://img001.prntscr.com/file/img001/wxTsCkIWTFmO6FFEottVkg.png "Caramel")

Caramel is a Java 2D/3D game engine and visual editor built with LWJGL and Dear ImGui. It provides scene and object editing, components, physics, rendering, audio, prefabs, serialization, and hot-loadable Java scripts.

## Features

- Scene and GameObject editor with an ImGui-based interface
- 2D and 3D rendering, cameras, meshes, sprites, text, shaders, and animations
- 2D and 3D rigid bodies and colliders
- Audio playback and joystick, keyboard, and mouse input
- Java script components with live editing
- Prefabs and scene serialization
- Runtime packaging for Windows
- Included Java API documentation

## Technology

- Java 8
- Maven multi-module build
- LWJGL 3
- Dear ImGui Java bindings
- JOML
- jBox2D and ode4j

## Project Layout

| Path | Description |
| --- | --- |
| `core/` | Engine implementation, editor UI, renderer, physics, scene loading, and script loader |
| `api/` | Public scripting and game-development API |
| `build/` | Maven packaging configuration for the runnable Windows distribution |
| `assets/` | Example scenes, scripts, shaders, models, textures, fonts, and sounds |
| `docs/` | Generated Java API documentation |
| `output/` | Generated runnable JAR, Windows executable, bundled JDK, and assets |

## Requirements

- JDK 8
- Maven 3
- Windows for the configured LWJGL natives
- OpenGL-capable graphics support

A portable JDK is included under `output/jdk/`. The prebuilt distribution is under `output/`.

## Run the Editor

On Windows, run:

```powershell
.\output\Caramel.exe
```

You can also run the packaged JAR from the `output` directory:

```powershell
cd output
java -jar Caramel.jar
```

The executable and JAR should remain alongside their `assets/`, `jdk/`, and `settings.json` files.

## Build from Source

From the repository root:

```powershell
mvn clean package
```

The reactor builds the `api`, `core`, and `build` modules. Packaging writes:

- `dist/api.jar`
- `dist/core.jar`
- `output/Caramel.jar`
- `output/Caramel.exe`

The build targets Java 8 and Windows-native LWJGL libraries.

## Working with Scenes

1. Launch Caramel.
2. Use the Hierarchy panel to create or select a GameObject.
3. Use the Inspector panel to add and configure components.
4. Add assets from the `assets/` directory or save the current scene from the editor menu.
5. Press the editor play control to run the scene.

Example assets and a starter scene are included in `assets/`.

## Creating a Script

Scripts extend `caramel.api.scripts.Script` and are loaded from Java source files.

```java
package scripts;

import caramel.api.scripts.Script;
import caramel.api.objects.GameObject;
import caramel.api.Input;

public class PlayerController extends Script {
    public float speed = 5f;

    public PlayerController(GameObject gameObject) {
        super(gameObject);
    }

    @Override
    public void start() {
    }

    @Override
    public void update() {
        if (Input.isKeyDown(Input.Key.D)) {
            transform.position.x += speed;
        }
    }
}
```

The `start()` method is called when the script initializes. The `update()` method is called once per frame. Fields marked with `@ShowInEditor` can be exposed in the Inspector, while `@HideInEditor` fields can be hidden from it.

Example scripts are available in `assets/scripts/`.

## Using the API in Maven

Add the Caramel repository and API dependency to your Maven project:

```xml
<repository>
    <id>caramel-repo</id>
    <url>https://repo.destial.xyz/</url>
</repository>

<dependency>
    <groupId>xyz.destiall.gameengine</groupId>
    <artifactId>api</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

Generated API documentation is available in `docs/index.html`.

## License

Caramel is available under the [MIT License](LICENSE).
