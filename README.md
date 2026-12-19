<img src="img/pf-banner.svg" width="100%" alt="Project cards slide in one after another under a slow light sweep on a dark navy field" />

*The cards slide in one at a time, and a light keeps sweeping across.*

# Portfolio

My portfolio: **[febronia404.github.io/portfolio](https://febronia404.github.io/portfolio/)**. One page with the work I want people to see first, and my CV to download.

![The top of the page](img/screenshot-home.png)

## Why I made it

I wanted one link to send instead of a list of repositories, files and folders. Everything on the page is work I can talk about: the robots from my first year, the projects I am doing now, and the teams I am on.

## What's on it

**Selected work**, seven projects:

| Project | What it is |
| --- | --- |
| Robot Car with Robotic Arm | PLAZA V2 robotics competition, top 16 with team AURA |
| Line Follower Robot | coursework |
| Maze Robot | coursework |
| Smart Waste Sorting Basket | team project, AIP Team |
| Wi-Fi CSI Human Sensing | ESP32 Wi-Fi sensing with a Random Forest |
| Network Attack Detection | team project |
| Weather Desktop App | C++ and Qt, on the Open-Meteo API |

**About and skills**: where I am, then the languages and tools I have actually used, grouped by area: programming, AI and machine learning, robotics and embedded, software, networking and security, and the tools around them.

**A few highlights**: PLAZA V2, the IEEE Kafr El-Sheikh Robotics Committee, and the Kafr El-Sheikh Rising Team.

**Contact**: GitHub, LinkedIn and email, with the CV as a PDF.

## How it's built

One static page. `index.html` holds the markup, the styles and the scripts; there is no framework, no build step and nothing to install. The reveal animations run on scroll with plain JavaScript, the fonts come from Google Fonts, and GitHub Pages serves the page from this repository.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | the whole page: markup, styles and scripts |
| `img/` | the banner, my photo, the project images and a screenshot of the page |
| `assets/Febronia-Marco-CV.pdf` | the CV the download button serves |

## A note on the CV

The PDF is a snapshot of the CV as it was exported. The page is the part that stays current.

## Who's behind it

Second-year AI student at Kafrelsheikh University. I build small tools for myself instead of waiting for someone else to build them, and this page is where they are collected.
