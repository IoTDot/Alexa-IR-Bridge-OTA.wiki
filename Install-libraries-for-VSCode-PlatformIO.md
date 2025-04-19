## Install paramiko for platformio penv

Installing the global libraries for python didn't work for me, so I had to install them directly for the "penv" environment of the PlatformIO add-on in VSCode

In VsCode terminal paste:

#### Linux/macOS

`~/.platformio/penv/bin/python -m pip install paramiko`

#### Windows

`& "$env:USERPROFILE\.platformio\penv\Scripts\python.exe" -m pip install paramiko`

***
