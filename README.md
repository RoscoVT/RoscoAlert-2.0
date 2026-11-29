# RoscoAlert 2.0

**Location-based weather alerts for your Windows desktop.**

RoscoAlert is a standalone Rosco Nexus application built with Python and PySide6. It delivers weather alerts through a desktop ticker, prominent alert prompts, and configurable sound and speech.

RoscoAlert and Rosco Radio are separate projects.

## Features

- County and statewide location subscriptions
- Official National Weather Service alerts and advisories
- Regional weather bulletins
- Standard, Major, and Critical alert priorities
- Configurable prompt and ticker presentation
- Independent sound and voice volume controls
- Queued announcements and a silence button
- Current-alert startup summary and session history
- Built-in NexusUpdater integration

## Install

Download the **RoscoAlert Online Installer** from this repository’s Releases page and choose **Public** for regular releases.

For a portable launch, download the Windows application ZIP, extract the entire archive, and open `RoscoAlert.exe`. Keep the `_internal` directory alongside it.

You do not need to install Python separately.

## First launch

1. Open **Receiver settings**.
2. Add the counties or states you want to follow.
3. Choose sound, voice, and alert presentation preferences.
4. Save your locations and optionally run a local test.

Existing alerts load silently. New alerts and significant updates follow your notification preferences.

## Alert presentation

| Priority | Presentation |
| --- | --- |
| Standard | Desktop ticker |
| Major | Prompt by default; configurable |
| Critical | Prompt by default; configurable |

For Major and Critical alerts, choose **Prompt**, **Both**, or **Ticker Only**.

**Silence current alert** stops the current sound and speech. The alert remains visible, and later alerts can still announce.

## Updates

RoscoAlert uses NexusUpdater project `roscoalert-2.0`.

- **Public:** regular releases
- **Testing:** preview releases

Updates verify the downloaded package before installation. Installation requires confirmation and keeps a backup of the previous version.

## Requirements

- Windows
- Internet access for new alerts, bulletins, and updates
- An available audio output device for sound and speech

## Run from source

Install the dependencies listed in `requirements.txt`, then run:

```powershell
python -m pip install -r requirements.txt
python app.py
```

Keep `roscoalert_updater.py` and the `sounds` directory alongside `app.py`.

## Report a problem

Open an issue and include:

- RoscoAlert version and Windows version
- What happened and what you expected
- Steps to reproduce the problem
- Relevant screenshots or error messages

Remove private information from logs before sharing them.

## About alert delivery

RoscoAlert depends on upstream information, backend availability, internet connectivity, and your selected locations. Feed coverage and available bulletin details can vary.

Use RoscoAlert alongside official weather and emergency notification sources.

## Credits

Developed as part of Rosco Nexus.

Weather information is provided by the National Weather Service and configured upstream integrations. RoscoAlert is an independent project and is not affiliated with or endorsed by NOAA or the National Weather Service.

Third-party dependency notices are included with release packages.
