# Webcam-Based Face Tracking for Hands-Free Computer Control

A Python tool that lets you control a Windows computer using only a webcam, head movement and facial gestures. It is aimed at people with paralysis or other conditions that limit hand use but who keep control of their head and face.

## What it does

| Action | Gesture |
|---|---|
| Move the cursor | Move your head (relative, mouse-like pointing) |
| Left click | Close your eyes for 0.45 to 1.5 s, then open them |
| Double click | Keep your eyes closed for 1.5 s or longer |
| Right click | Open your mouth for 0.4 to 1.5 s, then close it |
| Pause / resume | Keep your mouth open for 1.5 s or longer |
| Scroll | Tilt your head (right = down, left = up) with your mouth closed |
| Zoom | Tilt your head with your mouth open (right = zoom in) |

The cursor stays still while your eyes are closed, your mouth is open, or you are scrolling. If the camera loses your face, all gestures in progress are cancelled, so it cannot cause a stray click or a cursor jump. The program **starts paused**.

## Installation

```powershell
# 1. Create and activate a Python 3.11 virtual environment
py -3.11 -m venv .venv
.venv\Scripts\activate

# 2. Install the dependencies
pip install mediapipe==0.10.14 opencv-python "numpy<2" pyautogui
```

### Keyboard controls (preview window must be focused)

| Key | Action |
|---|---|
| `p` | Pause / resume |
| `z` | Reset zoom (sends Ctrl+0) |
| `q` or `Esc` | Quit |
