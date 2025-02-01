## Running the executable
To use the UAV-FDML visualization, run the `visualization` executable. Running without any arguments disables online demonstration mode.

To run in online mode, add the FDML server url as the first argument, e.g.:

```
./visualization http://<YOUR_HOSTNAME>:9989
```

See the [FDML Server README.md](https://github.com/TAU-CGL/uav-fdml/blob/main/python/server/README.md) file for more details about hosting your FDML server.

## Packaging resources

The visualization assumes all files (environments, shaders, trajectories, etc.) are located in a single `*.dat` file, usually `fdml.dat`.
To package your resources:

1. Add all relevant files to the `resources/fdml` directory. Environments should be placed in the `resources/fdml/scans` directory, and trajectories should be placed in the `resources/fdml/trajectories` directory.
2. Run the packaging script. In UNIX based systems, run the following from the project's root folder:
    ```
    ./scripts/pkg-resources.zsh
    ```
    On Windows systems, you should follow the instructions in the install guide.

Make sure you have created an updated `fdml.dat` file in the `bin` folder, next to the executable.

## Controlling the camera

To control the camera, keep pressing the _left_ mouse button on the 3D viewport, and then:

* _WASD_ keys to move forward, left, backward and right, respectively.
* _EQ_ keys to move up and down, respectively.
* _Move the mouse_ to look around.

## Visualization sidebar

The left sidebar contains all properties for controlling the simulation.