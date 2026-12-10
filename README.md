<h1 align="center">Motion-Controlled Android Soccer</h1>
<p align="center"><strong>Turning phone tilt into real-time ball movement using Android motion sensors and numerical physics.</strong></p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&amp;logoColor=white" />
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&amp;logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-UI-4285F4?logo=jetpackcompose&amp;logoColor=white" />
  <img alt="Motion sensors" src="https://img.shields.io/badge/Motion%20Sensors-Gravity%20%2F%20Accelerometer-087E8B" />
</p>

## Overview

A Kotlin Android application that simulates a soccer ball rolling across a field as the user tilts their device. It was developed as a UW–Madison CS 407 mobile application lab, exploring the connection between hardware sensor events, numerical motion integration and reactive UI updates.

The user controls the ball by changing the orientation of the phone. The application transforms the measured acceleration into screen-space motion, constrains the ball to the field boundaries and updates its visual position using Jetpack Compose.

This is a single-player motion simulation, rather than a complete soccer match with opponents or scoring.

<p align="center">
  <img src="./app/src/main/res/drawable/field.webp" width="260" alt="Original soccer field artwork used in the application" />
  <br/>
  <em>Original field artwork from the application resources (not a runtime screenshot).</em>
</p>

## Features

| Feature | Implementation |
| --- | --- |
| Tilt-based input | Android gravity sensor, with accelerometer fallback |
| Real-time motion | Sensor-driven acceleration, velocity and position updates |
| Variable time step | Elapsed time calculated from nanosecond sensor timestamps |
| Boundary handling | Clamp the ball inside the field and stop motion along the impacted axis |
| Reactive rendering | StateFlow and lifecycle-aware Jetpack Compose state collection |
| Reset | Return the ball to the center and clear motion and timestamp state |
| Screen scaling | Field dimensions measured at runtime; 50 dp ball converted to pixels |

## System architecture

```mermaid
flowchart TD
    A["Phone tilt"] --> B["Android SensorManager"]
    B --> C{"Gravity sensor available?"}
    C -->|Yes| D["Gravity sensor"]
    C -->|No| E["Accelerometer fallback"]
    D --> F["SensorEventListener"]
    E --> F
    F --> G["BallViewModel"]
    G --> H["Timestamp conversion and axis mapping"]
    H --> I["Ball physics model"]
    I --> J["Boundary constraints"]
    J --> K["Position StateFlow"]
    K --> L["Jetpack Compose rendering"]
    L --> M["Ball moves on field"]
    M -.-> A
```

The application separates hardware integration, simulation state and presentation into three main Kotlin components.

| Component | Responsibility |
| --- | --- |
| [MainActivity.kt](app/src/main/java/com/cs407/lab09/MainActivity.kt) | Sensor registration, field measurement, Compose UI and reset controls |
| [BallViewModel.kt](app/src/main/java/com/cs407/lab09/BallViewModel.kt) | Sensor-event processing, timestamp conversion and reactive ball position |
| [Ball.kt](app/src/main/java/com/cs407/lab09/Ball.kt) | UI-independent position, velocity, acceleration and collision-boundary logic |

## Engineering details

### 1. Android sensor integration

The game screen obtains the Android `SensorManager` and requests the device's gravity sensor. If no gravity sensor is available, it falls back to the accelerometer.

A `SensorEventListener` forwards hardware events to the ViewModel. The listener is registered with `SENSOR_DELAY_GAME` and unregistered when the Compose `DisposableEffect` is disposed.

The sensor update interval is not assumed to be constant. The ViewModel uses consecutive sensor timestamps to calculate elapsed seconds:

```math
\Delta t = \frac{t_k-t_{k-1}}{10^9}
```

To map sensor measurements into screen coordinates, the implementation inverts the horizontal axis and applies a scale factor of 100:

```math
a_x=-100g_x,\qquad a_y=100g_y
```

This scaling is a gameplay mapping into screen-space motion, not a calibrated real-world distance measurement.

### 2. Numerical motion integration

The `Ball` model retains the previous acceleration, velocity and position for each axis. Its first update initializes acceleration; subsequent positive time steps advance the simulation.

Velocity uses trapezoidal integration of consecutive acceleration values:

```math
v_1=v_0+\frac{a_0+a_1}{2}\Delta t
```

The current source computes displacement as:

```math
\Delta x=v_0\Delta t+\frac{3a_0+a_1}{6}\Delta t^2
```

The same calculation is applied independently to the vertical axis.

**Numerical detail:** the implemented displacement coefficient differs from the exact result for acceleration varying linearly between samples, which is `(2 * a0 + a1) / 6`. Correcting and testing this coefficient would improve physical accuracy. The existing implementation has been preserved.

### 3. Collision and boundary handling

The game models the soccer ball using its top-left position and its rendered size. For field width `W`, height `H` and ball size `b`, valid positions satisfy:

```math
0\leq x\leq W-b,\qquad 0\leq y\leq H-b
```

When the ball crosses a boundary, the position is clamped and velocity and acceleration on that axis are set to zero. Motion parallel to the wall is preserved. This creates a stopping/sliding boundary, rather than an elastic bounce.

```mermaid
flowchart LR
    A["New position and velocity"] --> B{"Outside field?"}
    B -->|No| C["Keep updated state"]
    B -->|Yes| D["Clamp impacted coordinate"]
    D --> E["Zero velocity and acceleration on that axis"]
    E --> F["Preserve other axis"]
    F --> G["Publish ball position"]
    C --> G
```

### 4. Reactive UI and state management

The ViewModel exposes a read-only `StateFlow<Offset>`. The Compose screen observes this flow using `collectAsStateWithLifecycle()` and updates the ball image's pixel offset.

The game field is measured using `onSizeChanged`, and the model is initialized once its dimensions are known. The ball graphic is drawn at 50 dp, with its size converted to pixels for physics calculations.

```mermaid
sequenceDiagram
    participant S as Android sensor
    participant U as Compose UI
    participant V as BallViewModel
    participant B as Ball model
    U->>V: Initialize with measured field size
    loop Incoming sensor samples
        S->>U: Sensor event
        U->>V: Forward event
        V->>V: Calculate elapsed seconds and scaled acceleration
        V->>B: Update physics state
        B->>B: Apply boundary constraints
        V->>U: Publish position through StateFlow
        U->>U: Update image offset
    end
    U->>V: Reset button
    V->>B: Center ball and clear motion
    V->>V: Clear previous sensor timestamp
    V->>U: Publish reset position
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin 2.0.21 |
| UI | Jetpack Compose, Material 3 |
| Hardware | Android SensorManager, SensorEventListener |
| State | Android ViewModel, Kotlin StateFlow |
| Simulation | Variable-step numerical integration, axis-wise boundary constraints |
| Build | Gradle 8.13, Android Gradle Plugin 8.13.1 |
| Android versions | Minimum API 24; compile and target API 36 |

## Repository structure

```text
Android-Soccer-Game-Using-Motion-Sensors/
├── app/
│   ├── src/main/
│   │   ├── java/com/cs407/lab09/
│   │   │   ├── MainActivity.kt    Compose UI and sensor registration
│   │   │   ├── BallViewModel.kt   Sensor processing and reactive state
│   │   │   ├── Ball.kt            Motion and boundary model
│   │   │   └── ui/theme/          Application theme
│   │   ├── res/drawable/
│   │   │   ├── field.webp         Soccer field artwork
│   │   │   └── soccer.xml         Vector ball graphic
│   │   └── AndroidManifest.xml
│   ├── src/test/                  Example local unit test
│   └── src/androidTest/           Example instrumentation test
├── gradle/                       Wrapper and version catalog
└── README.md
```

## Run locally

### Requirements

- Android Studio with Android SDK 36 and a compatible Gradle JDK (JDK 17 recommended).
- An Android device running API 24 or later, preferably with a gravity sensor or accelerometer.

```bash
git clone https://github.com/sagoyal22/Android-Soccer-Game-Using-Motion-Sensors.git
cd Android-Soccer-Game-Using-Motion-Sensors
./gradlew assembleDebug
```

On Windows, use `gradlew.bat assembleDebug`.

Alternatively, open the repository in Android Studio, sync Gradle, select a device and run the application. If necessary, regenerate the local SDK path configuration for your machine rather than reusing a checked-in machine-specific path.

Tilt the phone to move the ball and press **Reset** to return it to the center. Emulator motion can be explored using its virtual sensor controls, but a physical device is preferable for testing the interaction.

## Current scope and future improvements

- The current app implements tilt-based motion, not touch-based kicking, goals, scoring or opponent AI.
- The model initializes its dimensions once, so a field resize or orientation change may require reinitialization.
- The accelerometer fallback can include device-motion effects beyond gravity.
- The simulation does not model friction or elastic wall rebounds.
- Future work could correct and unit-test the integration formula, clamp unusually large time intervals after interruptions, add lifecycle-aware sensor pausing and introduce scoring mechanics.
- Example tests are present; the source was inspected for this documentation, but the Android build and physical-device behavior were not verified here.

## Skills demonstrated

Android hardware APIs · Kotlin · Numerical integration · Physics simulation · Reactive state management · Jetpack Compose · Mobile interaction design

Developed by [Saniya Goyal](https://github.com/sagoyal22) as a CS 407 coursework project.
