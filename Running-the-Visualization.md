![Screenshot](https://raw.githubusercontent.com/TAU-CGL/uav-fdml/refs/heads/main/figures/images/simulation/screenshot.png)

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

### Environment Panel

Select the environment you want to visualize, then press on `Load`.
The environments in the dropdown are all `*.obj` and `*.ply` files that were located in the `resources/fdml/scans` directory (recursive) when packaging the `*.dat` archive.

### Drone Panel

Use the `xyzr` sliders to control the drone's placement in the visualization (when available). Press on `Random` to sample a random pose in the environment. This pose may not be valid, as it is sampled uniformly in the bounding box.

You may choose the toggle between an offline and online demonstrations, as described in the paper.

You may choose either `Crazyflie` ToF crown (looking forward, backward, left, right and down), or an `Elaborate Crown`, looking at 16 different directions, aimed 45 degrees downward.

### Experiment Panel

You may choose `epsilon` that is a distance measurement error bound, as described in the paper. You may also choose whether you want to clean the voxel cloud result by clustering near voxels.

Press `Clear Trajectories` to clear the screen, if necessary.

### Offline Trajectory Panel

![Screenshot of offline panel](https://github.com/TAU-CGL/uav-fdml/blob/main/figures/images/simulation/screenshot_offline.png?raw=true)

Select an available trajectory, then press `Load Trajectory`. The available trajectories are all `*.json` files located in the `resources/fdml/trajectories` directory.

After loading a trajectory, you can use the playback buttons to play the pre-recorded trajectory. Use the speed slider to change playback speed. Note that depending on `epsilon` choice, actual playback speed may be slower.

### Online Demonstration Panel

![Screenshot of online panel](https://github.com/TAU-CGL/uav-fdml/blob/main/figures/images/simulation/screenshot_online.png?raw=true)

Press either `Start` or `Stop` to connect or disconnect (respectively) from the remote server.

### Graphics Settings

Various graphics settings that affect the 3D viewport.

* Face culling - enable to cull faces (when environment is a triangle soup).
* FOV - set the camera's field of view.
* Point Size and opacity - affects the rendered size and opacity of point clouds.