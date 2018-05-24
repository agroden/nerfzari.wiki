This roadmap is not set in stone, and priorities are subject to change at any time. This is just a rough idea of the direction Nerfzari could go.

## Nerfzari v1
The first release of Nerfzari should be stable enough to manage an entire game of standard nerf assassin:
- Command line interface (run nerfzari via $ python nerfzari.py)
- SSH UI (vt100)
- Only one game at a time
- Standard nerf assassin game type playable
- Server output to log file

## Nerfzari v2
- Additional game modes
  - Nerf zombie
  - Team assassin
- TrueSkill based leaderboard

## Nerfzari v3
- Additional game modes
  - Stock battle
- Installable (on Windows or Linux)
- Installer run server as a service ([systemd for Linux](https://www.reddit.com/r/raspberry_pi/comments/4vhofs/creating_a_systemd_daemon_so_you_can_run_a_python/) and [service framework for Windows](https://www.codeproject.com/Articles/1115336/Using-Python-to-Make-a-Windows-Service))

## Nerfzari v4
- Web UI
- Email alerts
- Support for simultaneous games
