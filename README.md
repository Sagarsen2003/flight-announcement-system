<div align="center">

# ✈️ Flight Announcement System

**Automated Python Desktop GUI & Audio Announcement System with Pre-Announcement Chime and Offline Text-to-Speech**

Built with **Python**, **Tkinter**, **pygame**, and **pyttsx3** — manages a scheduled flight queue, displays live departure announcements inside an interactive **Airport Flight Announcement System** window, plays an attention chime + voice prompt MP3, and speaks each flight status offline in a continuous broadcast loop.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-Desktop_GUI-10B981?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![pygame](https://img.shields.io/badge/pygame-Audio_Mixer-F59E0B?style=for-the-badge&logo=python&logoColor=white)](https://www.pygame.org/)
[![pyttsx3](https://img.shields.io/badge/pyttsx3-Offline_TTS-0EA5E9?style=for-the-badge&logo=python&logoColor=white)](https://pyttsx3.readthedocs.io/)

Developed by **[Sagar Sengupta](https://github.com/Sagarsen2003)**

</div>

---

## Demo

### Live Announcement Walkthrough

> End-to-end execution of [`Flight_announcement_system.py`](./Flight_announcement_system.py) with live captures of the Tkinter **Airport Flight Announcement System** window: registering all 5 scheduled flights in `self.flights`, playing the `5.12s` pre-announcement chime/voice MP3 via `pygame.mixer.music`, speaking each formatted announcement offline via `pyttsx3`, advancing through all 5 flights (`AA102` → `AB102` → `CA108` → `AA102` → `AA102`), and resetting the board on the next `while True:` pass.

<div align="center">
  <img src="./docs/demo/flight-announcement-demo.gif" alt="Flight Announcement System Live Demo Walkthrough" width="100%" />
</div>

### Visual Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Stage 1: System Init &amp; Flight Queue</strong><br />
      <img src="./docs/screenshots/01-flight-registration-and-init.png" alt="AirportAnnouncementSystem initialization and 5-flight queue registration in terminal" />
    </td>
    <td width="50%" align="center">
      <strong>Stage 2: Pre-Announcement MP3 &amp; TTS</strong><br />
      <img src="./docs/screenshots/02-audio-chime-and-tts-pipeline.png" alt="Playing the 5.12s attention MP3 waveform with pygame and synthesizing voice with pyttsx3" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Stage 3: Live Tkinter Announcement Board</strong><br />
      <img src="./docs/screenshots/03-live-tkinter-gui-progression.png" alt="Real captured Tkinter Airport Flight Announcement System GUI showing progressive flight updates" />
    </td>
    <td width="50%" align="center">
      <strong>Stage 4: Full 5-Flight Cycle &amp; Loop Reset</strong><br />
      <img src="./docs/screenshots/04-full-cycle-and-loop-reset.png" alt="Complete 5-flight Tkinter display and continuous while True refresh cycle" />
    </td>
  </tr>
</table>

<details>
<summary><strong>View Configured Flight Schedule (5 Flights) &amp; Spoken Announcement Strings</strong></summary>
<br />

| # | Flight No. | Destination | Departure | Gate | Status | Spoken &amp; Displayed String (`str(flight)`) |
| :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| `1` | `AA102` | `Washington DC` | `22:30` | `A13` | `On Time` | `Flight AA102 to Washington DC Departuring at 22:30 from gate A13. Status:On Time` |
| `2` | `AB102` | `Singapore` | `15:00` | `B15` | `Delayed` | `Flight AB102 to Singapore Departuring at 15:00 from gate B15. Status:Delayed` |
| `3` | `CA108` | `Edinburg` | `16:30` | `D08` | `On Time` | `Flight CA108 to Edinburg Departuring at 16:30 from gate D08. Status:On Time` |
| `4` | `AA102` | `New Dellhi` | `14:00` | `B14` | `Delayed` | `Flight AA102 to New Dellhi Departuring at 14:00 from gate B14. Status:Delayed` |
| `5` | `AA102` | `Agartala` | `13:00` | `C118` | `Delayed` | `Flight AA102 to Agartala Departuring at 13:00 from gate C118. Status:Delayed` |

</details>

---

## How It Works

[`Flight_announcement_system.py`](./Flight_announcement_system.py) models flight records with the `Flight` class and orchestrates GUI rendering, MP3 chime playback, and offline speech synthesis inside `AirportAnnouncementSystem`, running the announcement loop on a worker thread while Tkinter handles the main desktop window loop.

### Step-by-Step Working

1. **Flight Data Model (`Flight`)**
   - Stores `flight_number`, `destination`, `departure_time`, `gate`, and `status` on each instance.
   - Implements `__str__(self)` to produce the exact announcement sentence used across terminal logs, the Tkinter board, and text-to-speech:
     `" Flight {flight_number} to {destination} Departuring at {departure_time} from gate {gate}. Status:{status} "`.
2. **System Initialization (`AirportAnnouncementSystem.__init__()`)**
   - Creates `self.flights = []` to hold queued `Flight` instances.
   - Initializes `pygame.mixer.init()` (`44.1 kHz`, 16-bit stereo) for MP3 playback and `pyttsx3.init()` for offline system speech synthesis (e.g., Windows SAPI5).
   - Builds the Tkinter window (`self.root = tk.Tk()`) titled `"Airport Flight Announcement System"` and packs a `tk.Text(self.root, height=15, width=50)` display widget (`self.text_widget`).
3. **Queue Population (`add_flight(flight)`)**
   - Instantiates 5 flights (`AA102` to Washington DC, `AB102` to Singapore, `CA108` to Edinburg, `AA102` to New Dellhi, and `AA102` to Agartala) and appends each to `self.flights`, printing `Added : <flight>` to stdout.
4. **Background Announcement Worker (`announce_flights()`)**
   - Launched on a background thread via `threading.Thread(target=announcement_system.announce_flights).start()` right before `announcement_system.root.mainloop()`.
   - Inside an infinite `while True:` loop:
     - Clears the text board (`self.text_widget.delete(1.0, tk.END)`) and writes the header `"\nCurrent Flight Announcements :\n"`.
     - Loops through every `flight` in `self.flights`:
       1. Prints `str(flight)` to the terminal and inserts `announcement + "\n"` into `self.text_widget` (wrapping at 50 columns).
       2. Calls `play_announcement_sound()` to load and play the `5.12s` attention MP3 (`192 kbps`, `44.1 kHz` stereo, `123,644 B`), polling `pygame.mixer.music.get_busy()` at `pygame.time.Clock().tick(10)` until playback finishes.
       3. Queues and blocks on speech synthesis with `self.engine.say(announcement)` followed by `self.engine.runAndWait()`.
       4. Calls `self.root.update()` and pauses `time.sleep(10)` seconds before moving to the next flight (~`19–21s` per flight, ~`95–105s` per 5-flight pass).

### Component & Runtime Breakdown

| Component | Implementation in `Flight_announcement_system.py` | Runtime Behavior |
| :--- | :--- | :--- |
| **Flight Model** | `class Flight` (`__init__`, `__str__`) | Formats flight number, destination, time, gate, and status into a single announcement string |
| **GUI Window** | `tk.Tk()` + `tk.Text(height=15, width=50)` | Renders `"Airport Flight Announcement System"` and appends each announced flight line-by-line |
| **Pre-Announcement Audio** | `play_announcement_sound()` (`pygame.mixer.music`) | Plays the `5.12s` chime + *"May I have your attention please!"* MP3 before every flight |
| **Offline Voice TTS** | `pyttsx3.init()`, `engine.say()`, `engine.runAndWait()` | Speaks the flight announcement offline using the OS speech engine (SAPI5 on Windows) |
| **Scheduling &amp; Threading** | `threading.Thread(...)` + `root.mainloop()` | Runs the continuous `while True:` broadcast loop alongside the Tkinter UI event loop |

### Logic Flow

```mermaid
flowchart TD
    A["Run python Flight_announcement_system.py"] --> B["AirportAnnouncementSystem.__init__(): init pygame.mixer, pyttsx3, and tk.Tk()"]
    B --> C["add_flight(): Register 5 Flight objects into self.flights & print to stdout"]
    C --> D["Start worker thread announce_flights() & enter root.mainloop()"]
    D --> E["Clear tk.Text & insert 'Current Flight Announcements :'"]
    E --> F["Next flight in self.flights"]
    F --> G["Print str(flight) & append to tk.Text widget"]
    G --> H["play_announcement_sound(): Play 5.12s attention MP3 until finished"]
    H --> I["engine.say(announcement) & engine.runAndWait()"]
    I --> J["self.root.update() & wait time.sleep(10)"]
    J --> K{"More flights in queue?"}
    K -- "Yes" --> F
    K -- "No (pass complete)" --> E
```

---

## Key Features

- **Dual Audio + Visual Broadcast**: Combines an authentic `5.12s` airport attention chime MP3 (`pygame`) with live text updates inside a `Tkinter` window and terminal console output.
- **100% Offline Text-to-Speech**: Uses `pyttsx3` (Windows SAPI5 / macOS NSSpeechSynthesizer / Linux eSpeak) so spoken flight announcements require no external API keys or internet access.
- **Object-Oriented Flight Queue**: Encapsulates flight attributes (`flight_number`, `destination`, `departure_time`, `gate`, `status`) inside `Flight` and registers schedules cleanly via `add_flight()`.
- **Continuous Airport Display Loop**: Automatically clears and cycles through all queued flights with a `10s` pause between broadcasts (`time.sleep(10)`).
- **Self-Contained Attention Sound Effect**: Ships with the royalty-free [`May I have your attention please! sound effect  No Copyright  Free Download.mp3`](./May%20I%20have%20your%20attention%20please!%20sound%20effect%20%20No%20Copyright%20%20Free%20Download.mp3) audio track ready for playback.

---

## Project Structure

```text
flight-announcement-system/
├── docs/
│   ├── demo/
│   │   └── flight-announcement-demo.gif               # Animated live walkthrough (GUI + audio + logs)
│   └── screenshots/
│       ├── 01-flight-registration-and-init.png        # Stage 1: System init & 5-flight queue
│       ├── 02-audio-chime-and-tts-pipeline.png        # Stage 2: 5.12s MP3 chime & pyttsx3 TTS
│       ├── 03-live-tkinter-gui-progression.png        # Stage 3: Live Tkinter GUI window captures
│       └── 04-full-cycle-and-loop-reset.png           # Stage 4: Full 5-flight pass & loop reset
├── Flight_announcement_system.py                      # Core Tkinter GUI, pygame & pyttsx3 script
├── May I have your attention please! sound effect  No Copyright  Free Download.mp3  # 5.12s chime + prompt MP3
└── README.md                                          # Project documentation, demo & working guide
```

---

## Getting Started

### Prerequisites

- **Python 3.10+** (verified on Python 3.13 with `tkinter` enabled)
- **Python Packages**: `pygame`, `pyttsx3`
- **OS Speech Backend**:
  - **Windows**: Built-in SAPI5 voices work out of the box
  - **Linux**: Install `espeak` / `espeak-ng` and `python3-tk` via your system package manager
  - **macOS**: Built-in `nsss` speech synthesizer

### Run Locally

> **Path Note:** [`Flight_announcement_system.py`](./Flight_announcement_system.py#L40-L42) loads `"Flight Deparure & Arrival Announcement System/May I have your attention please! sound effect  No Copyright  Free Download.mp3"` (note the folder spelling `Deparure`), while the `.mp3` file is stored at the repository root. Stage that subfolder before running the script without modifying source code.

**Windows (PowerShell):**

```powershell
# 1. Clone the repository
git clone https://github.com/Sagarsen2003/flight-announcement-system.git
cd flight-announcement-system

# 2. Install Python dependencies
pip install pygame pyttsx3

# 3. Stage the expected audio subfolder path for Flight_announcement_system.py
New-Item -ItemType Directory -Force -Path "Flight Deparure & Arrival Announcement System" | Out-Null
Copy-Item "May I have your attention please! sound effect  No Copyright  Free Download.mp3" "Flight Deparure & Arrival Announcement System\"

# 4. Launch the Airport Flight Announcement System GUI
python Flight_announcement_system.py
```

**macOS / Linux (Bash):**

```bash
# 1. Clone the repository
git clone https://github.com/Sagarsen2003/flight-announcement-system.git
cd flight-announcement-system

# 2. Install Python dependencies
pip install pygame pyttsx3

# 3. Stage the expected audio subfolder path for Flight_announcement_system.py
mkdir -p "Flight Deparure & Arrival Announcement System"
cp "May I have your attention please! sound effect  No Copyright  Free Download.mp3" "Flight Deparure & Arrival Announcement System/"

# 4. Launch the Airport Flight Announcement System GUI
python Flight_announcement_system.py
```

### Expected Terminal Output

```text
pygame 2.6.1 (SDL 2.28.4, Python 3.13.17)
Hello from the pygame community. https://www.pygame.org/contribute.html
 Added :  Flight AA102 to Washington DC Departuring at 22:30 from gate A13. Status:On Time 
 Added :  Flight AB102 to Singapore Departuring at 15:00 from gate B15. Status:Delayed 
 Added :  Flight CA108 to Edinburg Departuring at 16:30 from gate D08. Status:On Time 
 Added :  Flight AA102 to New Dellhi Departuring at 14:00 from gate B14. Status:Delayed 
 Added :  Flight AA102 to Agartala Departuring at 13:00 from gate C118. Status:Delayed 
 Flight AA102 to Washington DC Departuring at 22:30 from gate A13. Status:On Time 
 Flight AB102 to Singapore Departuring at 15:00 from gate B15. Status:Delayed 
 Flight CA108 to Edinburg Departuring at 16:30 from gate D08. Status:On Time 
 Flight AA102 to New Dellhi Departuring at 14:00 from gate B14. Status:Delayed 
 Flight AA102 to Agartala Departuring at 13:00 from gate C118. Status:Delayed 
```

Alongside the terminal logs, the **Airport Flight Announcement System** Tkinter window opens and appends each flight as its `5.12s` pre-announcement MP3 and spoken `pyttsx3` announcement play.

---

## Author

**Sagar Sengupta**
- GitHub: [@Sagarsen2003](https://github.com/Sagarsen2003)

*Built with Python, Tkinter, pygame, and pyttsx3.*
