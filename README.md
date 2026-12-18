# 🏁 Asphalt Rally 3D (아스팔트 랠리)

Drive from the cockpit on a timed course that passes through a mountain forest and a desert.

[Open the live demo](https://car-rally-1.netlify.app/)

<img src="docs/screenshots/app.png" width="860" alt="The first stage from the driver’s seat, with the speedometer, course progress and vehicle health visible.">

*The first stage from the driver’s seat, with the speedometer, course progress and vehicle health visible.*

## ✨ Features

* Steer through the course, use the handbrake to drift and watch speed, gear and RPM change.
* Track progress and vehicle health. Hitting a guardrail reduces durability.
* Complete both stages to compare times and see a driver rating.

## 🛠️ Built With

JavaScript, Three.js, SVG, Tailwind CSS and the Web Audio API.

## How it works

A Catmull–Rom curve connects the course waypoints. The game samples the curve to estimate progress and check the car’s distance from the road. The camera follows the car’s heading from the cockpit.

## Try it

The car starts facing away from the course. Hold **A** or **D** while stationary until the road comes into view. Use **W** to accelerate, **S** to brake or reverse, **Space** for the handbrake and **M** to toggle the display.

Use a keyboard and a WebGL-capable browser. Both stages follow the same course with different scenery.

## Run locally

From the repository folder, start a local web server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with an internet connection to load the external libraries.
