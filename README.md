# Jarvis Voice Assistant

A voice assistant for Windows, written in Python. Say a command in English, and Jarvis opens programs, searches the web, reads from Wikipedia or takes a screenshot, and answers aloud.

## How it works

```mermaid
flowchart LR
    A[Microphone] --> B[Speech to text<br>Google Speech Recognition]
    B --> C{Which command?}
    C --> D[Open programs<br>Notepad, camera, command prompt]
    C --> E[Search the web<br>Google, YouTube, Wikipedia]
    C --> F[Send messages<br>Gmail, WhatsApp]
    C --> G[Take a screenshot]
    D & E & F & G --> H[Spoken answer<br>pyttsx3]
    H --> A
```

## Commands

| Say | What happens |
|---|---|
| "open notepad" | Opens Notepad |
| "open command prompt" | Opens a command window |
| "open camera" | Shows the webcam. Press Esc to close it. |
| "open google" | Asks what to search for and shows the results |
| "open youtube", "open facebook", "open stack overflow" | Opens the website |
| "play songs on youtube" | Plays a song on YouTube |
| "wikipedia" and a topic | Reads a two-sentence summary |
| "ip address" | Tells your public IP address |
| "take a screenshot" | Saves a picture of the screen in Pictures |
| "you can sleep now" | Stops the assistant |

## Built with

| Library | Used for |
|---|---|
| SpeechRecognition, PyAudio | Listening and turning speech into text |
| pyttsx3 | Speaking |
| OpenCV | Webcam |
| wikipedia, requests, pywhatkit | Web lookups, YouTube and WhatsApp |
| pyautogui | Screenshots |

## Run it

You need Windows, Python 3, a microphone and an internet connection.

```
git clone https://github.com/NahidRahman13/Jarvise.py.git
cd Jarvise.py
pip install -r requirements.txt
python jarvis.py
```

### Email and WhatsApp

These two commands read their details from environment variables, so no password is in the code:

| Variable | Value |
|---|---|
| `GMAIL_ADDRESS` | The Gmail address that sends |
| `GMAIL_APP_PASSWORD` | A Google app password, not the normal one |
| `FRIEND_EMAIL` | Who gets the email |
| `FRIEND_PHONE` | WhatsApp number with country code |

## Limitations

- Works only on Windows, because it uses the Windows voices
- Speech recognition needs the internet: the recorded audio is sent to Google
- Commands must contain the exact words in the table

## Next steps

- Listen for the wake word "Jarvis"
- Understand Bangla commands
