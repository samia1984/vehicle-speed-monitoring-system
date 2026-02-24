# Vehicle Speed Monitoring System (Python GUI)

A beginner-friendly **Vehicle Speed Monitoring System** developed in **Python** with a **graphical user interface (GUI)**.  
This project demonstrates basic Python programming, GUI design, input validation, and logging 

## Project Overview

This program allows users to:

- Enter a vehicle speed.
- Check whether the speed exceeds a defined limit (100 km/h).
- Display the result in a GUI with **real-time feedback**.
- Log all entries with **date and time** in a text file (`speed_log.txt`).

This project is perfect for showcasing **Python basics, GUI development, and simple logging

## Features

- Simple and intuitive GUI using **Tkinter**.
- Real-time speed checking against a **predefined speed limit**.
- Color-coded GUI feedback:
  - **Red** → Overspeed warning
  - **Green** → Safe speed
- Input validation:
  - Handles empty input.
  - Handles non-numeric input.
- Logs every speed check with **date and time** to `speed_log.txt`.
- Clean, modular code using **functions** (`check_speed` and `log_event`).



## How It Works

1. User enters speed in the input box.
2. User clicks **Check Speed** button.
3. Program runs `check_speed()`:
   - Converts input to number.
   - Checks against speed limit.
   - Updates GUI with status + current time.
   - Calls `log_event()` to save speed, status, and timestamp to file.
4. Multiple entries are logged sequentially in `speed_log.txt`.
5. root.mainloop()

Keeps the window open
Listens for user actions (typing, clicking button)
Without this, window closes immediately

**Example log file:**
