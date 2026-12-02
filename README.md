<h1 align="center">Digital Twin Cutplane</h1>

<p align="center">
  <b>Real-time section views of 3D models in the browser.</b><br>
  Move a cutting plane through a model and see the cut surface hatched like on a technical drawing.<br>
  Three.js + Angular, all on the GPU.
</p>

<p align="center">
  <a href="https://simonzanta.github.io/digital-twin-cutplane/"><b>Live demo</b></a>
</p>

<p align="center">
  <img src="docs/images/screenshots/full-vs-cut.gif" alt="The robotic arm whole on one side of a divider and cut with hatched surfaces on the other" width="100%">
</p>

## How it works

The model is never split or rebuilt. The cut happens while rendering, in three passes per mesh:

1. **Clip.** A clipping plane hides everything on one side of the cut.
2. **Count.** Front faces increment the stencil buffer, back faces decrement it. Where the value doesn't end at zero, the camera is looking into the inside of a solid.
3. **Cap.** A plane sitting on the cut is drawn only on those stencil pixels, so it fills exactly the cut surface. Its fragment shader draws the 45° hatching used for sections in ISO 128-3.

Because nothing is recomputed on the CPU, moving the plane costs the same as rendering any other frame, even on detailed models.

## What's inside

- **Slice mover.** A slider moves the plane along the Z axis. Its range fits the model's depth automatically.
- **Per-part caps.** Every mesh in the model gets its own cap sized to its bounding box, so assemblies cut cleanly part by part.
- **Camera controls.** Pan, orbit and zoom with the mouse; the camera fits the model on load.
- **OBJ loading** with a progress indicator.
- **Performance panel.** Records FPS over time, draws a live chart and exports the measurements as CSV.

## Moving the plane

<table>
  <tr>
    <td align="center"><img src="docs/images/cut-1.png" alt="Plane near the back of the arm" width="270"><br><sub>Plane near the back</sub></td>
    <td align="center"><img src="docs/images/cut-2.png" alt="Plane through the middle of the arm" width="270"><br><sub>Through the middle</sub></td>
    <td align="center"><img src="docs/images/cut-3.png" alt="Plane near the front of the arm" width="270"><br><sub>Near the front</sub></td>
  </tr>
</table>

## Built with

[Three.js](https://threejs.org/) with custom GLSL shaders, [Angular 18](https://angular.dev/) with signals, Angular Material for the UI and [camera-controls](https://github.com/yomotsu/camera-controls). Needs a browser with WebGL 2.

The project started as part of my bachelor's thesis on visualising digital twins with technical cuts ([BP](https://github.com/SimonZanta/BP)).

## License

[MIT](LICENSE). The robotic arm model comes from [free3d.com](https://free3d.com/3d-model/industrial-robot-arm-53669.html) and keeps its own terms.
