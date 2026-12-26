# Autonomous Taxi Manager

**Run six electric taxis across Mumbai’s Bandra Kurla Complex.** Assign rides, set fares against RapidCab and keep the fleet charged through the evening rush. Play with a keyboard and mouse or plug in the team’s ESP32 console over USB.

[Quick start](#quick-start) · [Controls](#controls) · [ESP32 console](#esp32-console) · [Engineering](#engineering) · [Tests](#tests) · [Project report (PDF)](docs/report/Autonomous_Taxi_Manager_Final_Report.pdf)

![Unity view of a G-Block intersection in BKC with traffic, pedestrians, a highlighted location and the city minimap](docs/images/evidence/city-unity-play.png)

*G-Block, BKC in Unity 6. The city is a stylised simulation, with a road network stretching from Bandra Station to Kurla.*

## The morning rush

It’s **09:00**. Two people are waiting. Only AT-03 can take the ₹159 ride from Bandra Station to the US Consulate. The passenger will wait 16 minutes and the pickup is 13 minutes away. A road closure could wipe out that **three-minute margin**.

| Dispatch · Which trip gets AT-03? | Fleet · Who can cover the next call? |
| :--- | :--- |
| ![Dispatch display showing two requests and a 13-minute pickup for AT-03](docs/images/tft/tft-dispatch-rush.png) | ![Fleet display showing three taxis charging and two idle taxis at 12 and 13 percent battery](docs/images/tft/tft-fleet.png) |

*Console screen mockups from the earlier rotary-control design. On the current controller, click the right stick to cycle through choices.*

The two idle taxis have just 12% and 13% battery. Every trip must leave a **10% reserve**. You can release AT-02 from its charger at 75% to cover the next pickup, or leave it charging and risk losing a passenger to RapidCab.

A shift runs from **06:00 to 22:00**. At normal speed that’s 48 minutes, or six minutes at 8×. Your score weighs profit (50%), passenger satisfaction (30%) and fleet efficiency (20%). The shift ends early if cash falls below −₹2,000 or satisfaction drops below 20%.

## Quick start

You can play the full shift without an ESP32. You’ll need **Unity Hub** and **Unity 6 LTS**. The repository supplies the assets and an editor tool that builds the scene.

```bash
git clone https://github.com/opzain/autonomous-taxi-manager.git
cd autonomous-taxi-manager
```

1. In **Unity Hub**, create a **Universal 3D** project named `TaxiManager` in a separate folder.
2. Copy the entire [`_Project` folder](unity/TaxiManager/Assets/_Project) into the new project’s `Assets` folder. You should now have `Assets/_Project/Scripts`.
3. Once Unity finishes compiling, select **Taxi Manager → Setup BKC 3D World (Ultra)**. The [setup tool](unity/TaxiManager/Assets/_Project/Scripts/Editor/TaxiSimSetup.cs) configures rendering and opens `Assets/_Project/Scenes/BKC_World.unity`. Let any recompilation finish.
4. Press **Play**, pick a difficulty and choose **Start Dispatch Shift**. When the first request appears, press `/` to see the pickup, then `Enter` to send the suggested taxi.

**Want to see the city first?** Choose **Explore the City**. Press `P` to plot a route, `Shift+P` to close a road on it and `Shift+O` to reopen the roads. During a dispatch shift, `P` pauses the clock instead.

[Windows walkthrough](docs/12-windows-setup-guide.md) · [Optional textures and sky](docs/13-textures-guide.md) · [City and landmarks](docs/11-3d-world-bkc.md)

## Controls

Use `←` and `→` to switch pages, `↑` and `↓` to select a row, and `,` and `.` to cycle through options. The action keys change with the page.

| Page | What to watch | `Enter` | `Backspace` |
| --- | --- | --- | --- |
| **Dispatch** | Pickup time, fare and remaining charge | Send the selected taxi | Decline the request |
| **Fleet** | Battery, location and delays | Charge, reroute or release a taxi | Reposition an idle taxi |
| **Money** | Your fare multiplier and RapidCab’s price | Apply the selected price | — |
| **Events** | Road closures, weather and demand spikes | Reroute blocked taxis | — |

**Shift shortcuts** · `P` pause or resume · `-` / `=` change speed · `/` show selection · `Delete` reset choice · `I` page help

<details>
<summary><strong>Camera, weather and display shortcuts</strong></summary>

| Keys | Action |
| --- | --- |
| `WASD` · mouse wheel · right drag · middle drag | Pan, zoom, orbit and drag the map |
| `Q` / `E` · `R` / `F` · `Z` / `X` | Rotate, tilt and zoom |
| `Tab` / `Shift+Tab` · `Space` · `G` | Visit landmarks, follow a taxi or switch to the street camera |
| `C` · `J` · `H` | Toggle the cinematic tour, advance a shot or return home |
| `M` · `Y` · `V` · `B` | Cycle weather, festivals and visual styles, or toggle tilt-shift |
| `T` · `[` / `]` · `1`–`4` | In free roam, control time-lapse, adjust the hour or jump to a time of day |
| `O` · `K` · `L` | Toggle the free-roam traffic overlay, cycle the minimap or show labels |
| `N` · `U` · `F9` | Toggle sound, hide the interface or save a screenshot |
| `F1`–`F5` · `Esc` | Choose graphics quality or exit the current view and open the menu |

</details>

[Dispatch strategy and scoring](docs/16-dispatch-game.md) · [Full control guide](docs/08-user-manual.md)

## ESP32 console

The controller shares its four pages with the Unity dashboard. The ESP32 sends button and joystick input over USB serial at **115,200 baud**. Unity sends back the current page, status messages and buzzer cues. If the cable comes out, you can finish the shift on the keyboard.

<p align="center">
  <img src="docs/images/evidence/console-selftest-tft.jpg" width="570" alt="Early prototype running the taxi console self-test on a physical TFT display">
  <br>
  <em>Early TFT self-test on the bench. The current firmware uses two joysticks and eight panel buttons.</em>
</p>

**Controller v0.15 · Firmware v0.7** — Move the left stick to pan and the right stick to rotate or zoom. Click the right stick for **Next** or hold it to show the selection in the city. Use **Accept** to confirm, **Info** for page help and hold **Back** to pause.

<details>
<summary><strong>Build the firmware and connect over USB</strong></summary>

1. Follow the latest revision notes at the top of the [hardware guide](docs/03-hardware.md) and the [current wiring layout](docs/images/breadboard-layout.png). Older diagrams and the original report show a rotary encoder.
2. With PlatformIO Core installed, run these commands from the repository root. Connect the ESP32 with a USB data cable first. The second command flashes the board.

```bash
pio run -d firmware/dispatch_console
pio run -d firmware/dispatch_console -t upload
```

3. Leave both sticks centred during startup. Check the inputs on the self-test screen.
4. Close the serial monitor and start a shift in Unity. Check the top bar for the connected port.

[PlatformIO project](firmware/dispatch_console) · [Wokwi simulator files](firmware/wokwi) · [Enclosure plans](docs/10-enclosure.md) · [Prototype photo](docs/images/evidence/console-wired-power-on.jpg)

</details>

## Engineering

The [C# simulation](unity/TaxiManager/Assets/_Project/Scripts/Core) runs in fixed steps of 15 simulated seconds. Unity draws the city between steps. This separation lets the test suite replay a whole shift without opening the editor.

| Question | How the game answers it |
| --- | --- |
| [Which route is fastest?](unity/TaxiManager/Assets/_Project/Scripts/Core/Routing/RouteFinder.cs) | Dijkstra’s algorithm uses travel time adjusted for traffic, skips closed roads and breaks ties by node ID. |
| [Which taxi should go?](unity/TaxiManager/Assets/_Project/Scripts/Core/Sim/Simulation.cs) | The dispatcher checks the battery reserve, then ranks feasible taxis by fare, energy cost, urgency, pickup time and the risk of losing the passenger. |
| [What if I raise prices?](unity/TaxiManager/Assets/_Project/Scripts/Core/Sim/GameTheory.cs) | Riders weigh price against waiting time. RapidCab can respond to your choice across five fare levels from 1× to 2×. |
| [Can I reproduce a shift?](unity/TaxiManager/Assets/_Project/Scripts/Core/Sim/SaveGame.cs) | The core records the seed, difficulty, tick and commands. Loading replays the decisions and checks the resulting state hash. |
| [How do the controls stay in sync?](unity/TaxiManager/Assets/_Project/Scripts/World/Game/ConsoleBridge.cs) | The USB bridge and keyboard feed the same [dispatch controller](unity/TaxiManager/Assets/_Project/Scripts/Core/Dispatch/DispatchConsole.cs), so the rules stay consistent across devices. |

[Simulation parameters](unity/TaxiManager/Assets/_Project/Scripts/Core/Sim/SimConfig.cs) · [3D world code](unity/TaxiManager/Assets/_Project/Scripts/World) · [ESP32 firmware](firmware/dispatch_console/src/main.cpp) · [Design and balancing](docs/06-game-design-balancing.md)

## Tests

With the **.NET 8 SDK** installed, run the following from the repository root. These tests run without Unity or the controller.

```bash
dotnet test sim-tests
```

The [v0.15 changelog](CHANGELOG.md) reports **73 passing test cases** and **33 firmware checks**. The xUnit suite covers [city geometry](sim-tests/CityMapTests.cs) (10), [routing](sim-tests/RouteFinderTests.cs) (7), [simulation and replay](sim-tests/SimulationTests.cs) (26) and [console behaviour](sim-tests/ConsoleTests.cs) (30).

<details>
<summary><strong>Extended checks and troubleshooting</strong></summary>

For the wider checks on Linux or WSL, install the .NET 8 SDK, Python 3, curl, glslang-tools and g++ with sanitizer support. The [verification script](tools/verify/run_checks.sh) downloads dependencies on its first run.

```bash
bash tools/verify/run_checks.sh
```

It checks C# compilation, shaders, procedural sounds and the firmware protocol. Some Unity package types use stand-ins, and the shader checks use glslang. Confirm rendering in Unity Play mode and test USB behaviour on the physical board.

| Symptom | What to try |
| --- | --- |
| Setup menu missing | Check the `Assets/_Project` path and resolve the first compiler error in Unity’s Console. |
| Input errors | Set **Edit → Project Settings → Player → Active Input Handling** to **Both**. |
| Low frame rate | Press `F2` for Medium or `F3` for High. |
| Pink materials or flat water | Inspect shader errors in `Assets/_Project/Shaders` and check **Depth Texture** on the URP asset. |
| Serial disabled or stuck searching | Rerun the setup menu for .NET Framework compatibility, close any serial monitor and check the data cable. |

</details>

## Team

**Tirth · Sarthak · Zain · Sahil**

Pinnacle 1 · Game Design Engineering · Project 15 · B.Tech AI & ML, Semester I

**Coordinator** · Dr. Rishika Aggrawal · **Supervisor** · Prof. Dr. Rabinder Henry

[Final report](docs/report/final-report.md) · [PDF](docs/report/Autonomous_Taxi_Manager_Final_Report.pdf) · [Word](docs/report/Autonomous_Taxi_Manager_Final_Report.docx) · [Test plan](docs/07-test-plan.md) · [Changelog](CHANGELOG.md)
