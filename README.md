<p align="center"><img src="docs/images/banner.png" alt="Headroom" width="100%"></p>
<p align="center"><b>Find the iRacing graphics settings that give you the smoothest ride on <i>your</i> PC.</b></p>
<p align="center">English · <a href="README.da.md">Dansk</a></p>
<p align="center">
  <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white">
  <img alt="iRacing" src="https://img.shields.io/badge/for-iRacing-D32F2F">
  <img alt="Status: pre-release" src="https://img.shields.io/badge/status-pre--release-F5B942">
</p>

<p align="center"><img src="docs/images/features.png" alt="Highlights" width="100%"></p>

<p align="center"><img src="docs/images/demo.gif" alt="Demo" width="860"><br><sub>Headroom measuring in demo mode: live numbers, plan and where the frame rate dips. (Example data.)</sub></p>

Headroom runs short, repeatable test laps, measures every frame with Intel PresentMon, and tells you which graphics settings cost you the most CPU time, GPU time and smoothness. Then it lets you spend the headroom you have on the things you care about, and nothing more.

It does not guess from a table of "best settings". Every result comes from measurements on your own machine, so it works the same on a strong CPU with a weak GPU as the other way round, on one screen, three screens or in VR.

## Highlights

- **Measures, does not guess.** Frame times from PresentMon, with the run-to-run noise measured so small differences are not mistaken for real ones.
- **Repeatable tests.** Same car, same track, same weather, every time. Run live, or from a replay that Headroom starts for you.
- **Turns settings up as well as down.** Aims for a CPU and GPU load you choose (for example around 90 %), so spare power is spent on better looks instead of being left unused.
- **Your priorities.** *What matters most?* One dot in a triangle (Smoothness, Awareness, Detail) decides what Headroom protects and what it may trade away.
- **Stutters are shown, not hidden.** A lap map shows where on the track the frame rate dips and where stutters happen.
- **What it costs.** A table of what each graphics setting costs in CPU time, GPU time and 1 % lows, built up from all your tests.
- **Learns from your own PC.** History from earlier tests guides the order of the next ones, and Headroom notices when your hardware or drivers change.
- **Live graphs while it measures.** Where your frames land, and how long CPU and GPU take per frame, drawn live against your starting point. The lap map and the graphs share one screen, and you click any of them to make it the big one.
- **Three ways to choose.** After the measurements you pick what to apply as Quick pick (Safe, Balanced or Max smooth), Guided (one yes or no at a time) or the Full list. The graphs follow your choice, and Headroom remembers it.
- **See how far along you are.** While Headroom measures, the page shows the time left in big numbers, which test is running right now, and the seven steps as one bar with a small field for every measurement.
- **Graphs you can read at a glance.** Every graph card shows the hill of your frames with green where it is good and red where it is too slow, and two speedometers beside it: how many frames are fast enough, and how close the CPU or GPU is to its limit. Your starting point stays visible in lilac.
- **Change what matters most while you choose.** On the Choose page you can drag the priority dot and Headroom builds new packages from the same measurements. Settings has a switch for which mode (Quick pick, Guided or Full list) the page starts in.
- **Combination matches what was tested.** The combined settings now use exactly the steps that were measured (for example MSAA one step down), and the 3D map shows during the check by driving.
- **Steps down from where you are, and a measured second step.** If a setting is already at or below Headroom's usual first step, the next step below it is tested instead. Settings with a clear gain get a second measured step, and on the Choose page you move between the measured steps with - / +.
- **Range per setting, and a rolling plan.** In "What it costs" every setting has a range: how far down Headroom may test it (Off, 1 step, 2 steps, Auto while it pays, or to the lowest) and whether the fine-tuning may raise it again. Headroom suggests Auto; you can change the default or one setting. The test page shows the plan as a rolling drum (running test in front, finished ones behind with their results), and the Choose page just shows which step was used.
- **Cockpit camera set reliably.** Headroom now reads your car and the cockpit camera group from iRacing in a more tolerant way, checks that iRacing really switched, tries again if not, and checks once more right before the run. If it still fails, the log says exactly what was missing.
- **Menu helper made safer.** The helper that opens the replay in iRacing's menu no longer presses a window's own close button (that could shut the menu down and make every later try fail). Where the menu shows only its window frame, it announces a screen reader for the time of the run so the page shows its content, it waits longer for the replay list, and on failure the log says what the menu showed.
- **Calmer replay start.** A replay Headroom has seen before is opened straight at 4 seconds before the green light (no jump to frame 0 and back). A new replay is searched with a few quick looks while paused, instead of fast forwarding past the green light and winding back. If the search does not work on a PC, the old way is used.
- **Up works like Down.** In "What it costs" the Up choice now has Off, 1 step, 2 steps, Auto and To the top, for all settings or one at a time. With fine-tuning on, Headroom takes several steps up one round at a time while there is room under your CPU and GPU ceilings and the goal holds, and a setting it cut earlier may come back up one step. Also fixed: a session summary error that only made the app use a slower reader.
- **Goal judged the way you drive.** With a live lap to compare against, Headroom moves the goal over to the replay before it chooses what to turn down, so a fast-looking replay no longer makes it pick nothing. The menu helper also never presses the menu's own Close Window button.
- **Live lap comes with the replay.** A replay you have used before brings its saved live lap; the Start page shows it in green and the final check is always one live lap. Which replay? lists usable replays first and switches to a new live lap, with a message, when yours cannot be used.
- **Who decides, and a goal that may be out of reach.** Choose to continue with the recommended choices or to choose everything yourself, and choose between "as good as this PC can get" and "reach my minimum or tell me". Recommended options carry a green tag in all four themes.
- **Padlock in What it costs.** Lock a setting and Headroom keeps it as it is. A new bar shows only the step it tries.
- **Learns CPU and GPU separately.** The factors between replay and live are learned from your final check and reused with the same replay.
- **GPU memory.** A live bar while measuring, a row in the before/after table, and Headroom does not raise a setting that fills the graphics card memory above 90 %.
- **Clearer final report.** A scale from "Worse than before" to "Goal reached", a box for what this PC could do, and in VR a note (an assumption) when it looks like the headset used reprojection while it was off.
- **Frame limit and small fixes.** Replay runs lift iRacing's frame limit, the overlay reads Run 1 of 2 in the final check, chosen settings stay after a restart, clearer fine-tuning messages, and new spoken explanations.
- **Tighter Measure page.** CPU, GPU and GPU memory sit together in one slim frame across the whole width, the short status is bold over the running step, and Mirror the shape moved up so the 3D map is bigger.
- **Clearer range bars in What it costs.** A coloured band with an arrow shows the stretch Headroom tries between now and the test value. A setting you already sit on shows the next step down as its test value.
- **Your line.** You choose the frame rate you want to hold (60, 72, 90, 144 Hz ... picked by Headroom or by you, with a strictness of 95 % in VR and 90 % on a screen). Graphs, fine-tuning and the result are judged by the share of frames that reach your line; FPS is the default unit, with a switch to milliseconds on the CPU and GPU graphs, and the 1 % low is shown for information only. Fine-tuning raises quality only while the share holds and measures a doubtful round again. The final check compares with a lap from the same session (or a second replay lap, with a warning that a replay can load the GPU differently). Optional and experimental: a new on-screen box in Settings.
- **Fixes in 0.15.31.** A lowered setting could start unticked on the result page, so the final check measured fewer changes than the test recommended; now everything recommended is ticked from the start. A leftover PresentMon from an earlier run no longer blocks the next measurement. The CPU/GPU graph no longer shows a spike at 0 FPS or a grey block at the left. The result page uses the same graphs as the Measure page.
- **Click to see, and a new Analysis tab (0.15.32).** On What Headroom found, click a row to see that one test against the baseline on the graph (alone, all ticked together, or all tests faint). The Final report now has Summary and Analysis tabs: Analysis lists every replay test against the baseline, or shows your live lap before and after. In What now?, the option that applies your ticked changes has its own Apply button and a green frame once used.
- **A demo you can click around in (0.15.47).** "Watch a demo" now puts a yellow frame and a yellow DEMO MODE bar on the whole window, so it is obvious that you are in the demo. You can click freely between all pages (the six steps and Settings, What it costs, History and Profiles) while the example measurement plays in the background; every page has example data, and Settings changes only live inside the demo. Stop demo ends it. Nothing is saved and nothing in iRacing is touched.
- **Recording a lap in a race replay is more reliable (0.15.49).** Headroom only looks inside the race part of the replay, goes back 30 seconds if it lands after the start/finish line, and never saves a measurement from the wrong part. "Drive a new AI lap first" now also has "Which laps to record", and the speedometers are gone from the Measure page (they stay on the other pages).
- **A recorded race can always be used again (0.15.48).** The race is kept with its replay the moment the replay is found, so the replay is offered in the list even if the baseline measurement on it failed; the first test on it measures the baseline. Earlier recordings are picked up when Headroom starts. A replay that is missing something no longer throws you back to "Drive a new AI lap first": your choice stays and a yellow note says what is missing. "Record a race" is now "Record an online race" and the question online or AI race is gone. The self start from 0.15.46 is removed: press Start whenever you like, with iRacing open or a race about to begin, and Headroom joins it and waits for the green light. Demo: the measurement just plays over and over.
- **Starts by itself, and jumps straight to your lap (0.15.46).** When no test is running and you join a race that is at the grid or has just begun, Headroom starts the test by itself (Settings, on by default; it never closes iRacing for it and looks at each race once). "Record a race" now asks whether it is an official online race or an AI race, and the Recommended lap follows (all laps online, lap 1 against AI). The replay list says what was recorded and marks the newest replay, a test on lap N jumps straight to the start/finish line of that lap and remembers where it was, buttons react at once, the Setup page is quicker, and the Measure page shows empty graphs and bars while it waits for your race.
- **Record a race lap by lap, and a match quality number (0.15.45).** In "Which replay?" the third choice is now "Record a race": pick Lap 1, Lap 2, Lap 3 or Record all (laps run from the start/finish line to the start/finish line; online races default to all three, AI races to lap 1). Headroom waits for the green light, tells you with a Heart/George voice when each lap is saved, and keeps every lap with its own position, so a later test can jump straight to the start/finish line of the lap you choose. Every replay also gets a Match quality number (how close your PC behaves in the replay compared with your live lap, from the CPU and GPU times), shown in the replay list, the replay info and the result page, and "Which one matches best?" compares official races with AI races once you have both. Headroom never closes iRacing while you are in a live official race (a voice asks you to close it yourself; once the replay is saved it may close it), the old overlay is gone (only the new box is left), a new test starts with a clean board, and the lap map on the Measure page redraws much less often to save CPU.
- **Clearer graph labels and a smoother window (0.15.44).** While a test measures, the graphs on the Measure page say before and measuring now; when it is finished, and on the result page, they say before and after. Headroom also stops stalling for about half a second every few seconds while it reads the process list during a measurement (protected system processes are skipped after the first try, and the list is read every second time), so the window feels smoother.
- **Replay jump to the race is checked (0.15.43).** Headroom now reads which session the replay stands in after the jump to the race. If iRacing ignored the jump, it goes to the start of the replay and steps to the next session until it is the race. If it cannot reach the race, the saved comparison with the live race is left as it was.
- **Official race replay is calibrated again (0.15.42).** When you reuse an official race replay, the comparison between your live race and the replay (how much heavier live is) is now recalculated from the new baseline. Before, a wrong figure from an earlier test that ran in practice or qualifying stayed.
- **Official race replay jumps to the race (0.15.41).** A replay with practice and qualifying before the race used to start measuring in practice, with no other cars. Headroom now stores where the green light was and jumps there; an older race replay jumps to the start of the race session and finds the green light from that point. The race ends when your own car crosses the line after the winner, the Measurement done box is cleared when the next run starts, the tick is no longer garbled, the race messages use the Heart and George voices, and the Stream Deck tip is gone.
- **Official race as a benchmark (0.15.40).** A replay recorded from an official race now stays marked as one. Pick it under Reuse an earlier replay and the tests start at the same place in the replay as your live lap, with no new race and no new live lap. The end of the test offers the same choices as after a fresh race. Official races change every week, so a race older than 7 days is flagged: an AI race is recommended, and Headroom shows the track, car and number of cars to set up. A check in another kind of race is marked loose. Fixed: the start position of a lap 2 or lap 3 race replay was forgotten when you started tests by hand.
- **Pause and Continue keep everything (0.15.39).** A paused test now returns to exactly the same place: fine-tuning keeps its round, time used and tested steps, and the chosen line, the official race position and the race final check are kept too. Before, parts of this were forgotten and tests could repeat. If you pause right after an official race, save the replay first.
- **Official race recording, padlocks, margin badge (0.15.38).** Which replay? has a third choice, Record an official race (beta, not yet tried in a real race): Headroom waits until you join a race, measures by itself from the green light, lap 2 or lap 3, and asks you to save the replay afterwards. Check by driving can watch your next official race by itself, or you drive an AI race like yours. The on-screen box shows Waiting, Ready, Measuring, Measurement done and the link states Reconnecting, Reconnected and Failed to connect. Padlocks on Set up and What it costs keep a setting out of every test. The margin below the headset's rate has a green Recommended badge and shows the Hz range. A run that averages less than half of the baseline is measured again, and the result page says that replay gains may be a little smaller live.
- **Whole-run on-screen box, in-between step, clearer result page (0.15.37).** The on-screen box shows during the whole run and has Test the box and a smooth drag. When two steps both pay (for example 20 cars and then 10), Headroom also tests the middle. The result page graph matches the tiles, says what improved in yellow, and the What now options can be clicked. The 3D map and the on-screen box are lighter on the CPU, and the problem report lists each part's CPU use and contains `ANALYSE-WITH-CLAUDE.md`, a ready prompt for Claude.
- **New box first, old countdown as the safety net (0.15.36).** The new on-screen box is tried first. If it cannot start, does not answer or dies three times, Headroom goes back to the old countdown by itself, and Settings > Overlay says which one is used. The old one will be removed later.
- **Fix: the new box now starts (0.15.35).** Its script file was written with two byte-order marks that Windows PowerShell cannot read. Errors are now written to the problem report.
- **Fix: the new on-screen box (0.15.34).** The box could never fetch its numbers (it used an address Windows refuses), so it closed itself. It now works like the page, Settings > Overlay says which overlay is in use, and while a test runs the Measure step in the left menu takes you back from Settings.
- **Fix, VR margin, in-between step and a pinned on-screen box (0.15.33).** Apply no longer writes a raised value you did not tick (it could undo MSAA or car shadows cuts). In VR, Setup has a Margin below the headset's rate (5 % by default, 2 % or 10 %): the line stays the headset's rate and frames from a little below it count, shown as a band on the graphs, and a PC that already holds the headset's rate says so. When a mild step showed nothing but the extreme test did, Headroom also tries a value halfway between, and Settings > Overlay > Place the box lets you drag the new on-screen box anywhere (also on another screen) and pin it. On What Headroom found, the tests under Not worth changing can be clicked too. Results highlight what got better even when your line is out of reach (Better, goal not reached), and Settings can be opened during a test, with what would affect the test greyed out and updates locked.
- **Titles in the test list.** The list on the Measure page says Testing settings, The combination and Fine-tuning (round by round) and turns to the next by itself. The in-sim overlay counts inside a fine-tuning round instead of the whole plan.
- **Lap map fixed on the first run.** The map on the Measure page could stay an empty grey box, because an empty list from Windows PowerShell stopped it from being built. Errors nothing caught now reach the log.
- **Four bars on the Measure page.** CPU over RAM and GPU over GPU memory, with the last run's memory dimmed between measurements and CPU/GPU live during the first baseline. A RAM peak row in the before/after table. Hover on the graphs shows the numbers for the baseline and this run.
- **Back left, forward right.** On the result pages the bottom bar has the way back or out on the left (Back, Start over, Cancel test) and the way on on the right, with the main button last. Check by driving has one Start the check button. The step numbers follow the page (Test 5 of 11), and What now? no longer recommends the Thorough test.
- **Results page stays reachable.** The big graph card scrolls away with the page, and a slim summary bar (your selection, 1 % low, average, CPU and GPU) stays on top, so every tab below is always within reach.
- **The last few FPS, by itself.** If your combination misses the goal by a few FPS, Headroom can add the next settings that were measured to help and measure again (up to two extra rounds, switch in Settings). The voice also follows the sound device iRacing uses, and the graphs are smoother and more detailed.
- **Spoken explanations.** A small speaker button beside each heading: press it and a voice explains in a few words what that part does. The numbers above the lap map have them too.
- **Safe by design.** Your settings file is backed up before anything changes, you choose what to apply at the end, and everything can be undone.
- **Screens and VR.** Single screen, triples and OpenXR VR.

## How it works

1. **Set up** – choose how you drive, how many laps each measurement lasts (1, 2 or 3), what matters most to you and how thorough the test should be.
2. **Measure** – Headroom runs the laps and changes one setting at a time.
3. **Choose what to apply** – it recommends a set of changes and shows what each one gives and costs.
4. **What Headroom found** – the measured result, with a colour (green: goal reached, yellow: close, red: below half of your refresh rate). Tick the changes you want and apply them. Your original settings stay backed up.
5. **Check by driving** – drive one lap with your original settings and one with Headroom's, so you can feel the difference. Headroom sees by itself when you are in the car.
6. **Final report** – the finished before and after. Keep Headroom's settings, or go back to your original ones.

<p align="center">
  <img src="docs/images/measuring.png" alt="Measuring: live numbers and a map of where the frame rate dips" width="900"><br>
  <sub>While measuring: live numbers, the plan, and a map of where on the lap the frame rate dips. (Example data.)</sub>
</p>

<p align="center">
  <img src="docs/images/costs.png" alt="What it costs: the cost of each graphics setting" width="900"><br>
  <sub>What it costs: the price of every setting in CPU time, GPU time and 1 % lows. (Example data.)</sub>
</p>

<p align="center">
  <img src="docs/images/history.png" alt="History of earlier tests" width="900"><br>
  <sub>History: every test is kept, and Headroom tells you how much it counts toward new advice. (Example data.)</sub>
</p>

## Requirements

- Windows 10 or 11 (64-bit)
- iRacing, run at least once on the PC
- [Intel PresentMon](https://github.com/GameTechDev/PresentMon/releases) (the newest installer ending in `.msi`)
- Microsoft WebView2 (included in Windows 11 and most Windows 10; Headroom offers to fetch it if it is missing)

## Install

1. Install Intel PresentMon.
2. Download `Setup.exe` from the newest entry under [Releases](../../releases/latest).
3. Run it, choose a folder and shortcuts, and press *Install*. It installs for your user only and needs no administrator rights.

> **Windows warnings.** Headroom is new and not yet code-signed, so Windows SmartScreen may show a blue "Windows protected your PC" screen. Choose *More info*, then *Run anyway*. If Windows Security blocks the file, check the file's SHA-256 sum against the one in the release notes.

## First run

Headroom opens in its own window and walks you through *Check your machine*. Everything there should turn green before you start.

If **Permission to measure** is red, press *Grant access*, answer *Yes*, then sign out of Windows and in again. Windows only lets administrators and members of *Performance Log Users* read frame times, and PresentMon cannot measure without it. The button adds your user to that group and changes nothing else; uninstalling removes it again.

**What this permission is, and is not.** *Performance Log Users* is a standard Windows group made for programs that measure performance. Being a member lets your user read frame-time data on this PC, nothing more. It does not make you an administrator, does not give access to your files, passwords, camera, microphone or the internet, and does not change iRacing, Windows or your antivirus. It applies to your user on this one PC and takes effect after you sign out and in again.

Press *Run test measurement*. Headroom opens a small test window and measures it, so you know the whole chain works before you spend time on a real test.

## Running a test

- Pick what matters most in the triangle, the length of each measurement (1, 2 or 3 laps) and how thorough the test should be.
- Choose how to measure: drive every test yourself, start the replay yourself, or let Headroom start the replay (automatic).
- Use the same car, track, weather and start position every time.
- When the voice says it is finished, leave the session. Headroom restores your settings and shows the results.
- For each recommended change, keep it or step it back. Headroom then measures the combination.
- *Thorough* is the maximum: every setting in your iRacing file that Headroom knows, and up to 60 minutes of fine-tuning.
- Every step in the menu has a speaker button that explains it in a short spoken clip (the clips are fetched on first use).
- Headroom needs a recent Intel PresentMon (version 2 or newer). If yours is too old, Headroom stops the test, tells you, and lets you resume it after you update PresentMon.

After a test, the result folder (`Documents\Headroom\sessions`) holds an HTML report with graphs and a file called `FOR-CLAUDE.md`. Drag that file into a conversation with Claude, or another assistant, if you want help reading the numbers.

## Your settings are safe

- A copy of your settings file is made before anything changes. You can name the copies, choose the folder and put one back.
- Only the lines the test is about are changed. The rest of the file is untouched.
- If you close Headroom in the middle of a test, your file is put back the next time it starts.
- *Apply* makes one more copy first, and *Undo* puts it back.

## Privacy

Headroom works on your PC. It sends nothing anywhere unless you turn on the optional phone notification (off by default), which sends only the result of a test: no hardware and no file names. There is no account, no licence key and no tracking in this version.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "Headroom could not start its engine" | Install again. If it still happens, check Windows Security → Protection history for a blocked file and tell us the name of the threat. |
| PresentMon not found | Install PresentMon from the link above and press *Check again*. |
| "Permission to measure" is red | Press *Grant access*, then sign out and in again. |
| No frame data | Make sure iRacing is running in the same Windows session and press *Run test measurement* to check the chain. |

Press **Save problem report** in the left menu to collect the logs into one zip file you can send.

## Uninstall

*Settings → Apps → Installed apps → Headroom → Uninstall*, or *Uninstall Headroom* in the Start menu. This also removes the measuring permission.

## Updates

Headroom checks for new versions itself and updates from *Settings → Updates*. Every release is listed here with a short *What's new* text and a SHA-256 sum.

## Not affiliated

Headroom is an independent tool. iRacing is a trademark of iRacing.com Motorsport Simulations, and Intel and PresentMon belong to Intel. Neither company has anything to do with this project. Headroom changes only your own graphics settings files. It does not simulate mouse clicks inside the simulator. It controls iRacing's menu by button name, and in VR it can press one key you choose for *Recenter VR View*.

## Licence

Free for personal use. Copyright © Anders Daniel Rasmussen, all rights reserved: you may not redistribute, resell or modify Headroom without permission. A paid edition may be added later.
