# 🌌 openskycam - Watch the Sky Without Missing a Thing

[![Download openskycam](https://img.shields.io/badge/⬇️_Download_openskycam-FF6B35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wahki/openskycam)

![Version](https://img.shields.io/badge/version-1.0-8A2BE2?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows-2EA043?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge)
![Runs Locally](https://img.shields.io/badge/data-stays_on_your_disk-00B8D9?style=for-the-badge)

openskycam turns an ordinary camera pointed at the sky into a round-the-clock sky watcher. It records everything, keeps every minute of footage on your own computer, and then automatically points out the interesting things that flew past — meteors, satellites, planes, birds, and more.

No subscriptions. No cloud storage bills. No uploading your night sky to somebody else's server. Your footage stays where it belongs: on your disk.

---

## 🔭 What Is openskycam?

If you have ever set up a camera to watch the night sky, you already know the problem. You wake up in the morning with eight hours of video, and somewhere in those eight hours is a two-second meteor. Finding it by hand is painful.

openskycam solves that. It runs quietly in the background, records continuously, and uses visual detection to flag the moments worth watching. Instead of scrubbing through hours of empty sky, you get a tidy list of events you can click and replay.

The whole thing is designed for self-hosting. You install it, you point it at your camera, and it does the rest.

---

## ✨ What It Does

**Records around the clock** — openskycam keeps recording day and night, splitting footage into manageable pieces so your disk never turns into one giant unplayable file.

**Finds what flew past** — built-in object detection scans the footage and marks anything that moves in an interesting way. Meteors, aircraft, satellites, and birds all get spotted and logged.

**Keeps everything local** — every recording, every thumbnail, every event log lives on your own drive. Nothing is sent anywhere.

**Works with network cameras** — if your camera speaks RTSP, openskycam can talk to it. Many outdoor and astronomy cameras support this out of the box.

**Gives you a simple browser view** — open a page in your browser, see your latest recordings, browse the event list, and play back anything that caught the software's eye.

**Talks to assistant tools** — openskycam includes an MCP interface, which means AI assistant tools can ask it questions like "what was detected last night?" and get real answers from your own data.

---

## 🚀 Getting Started

Getting openskycam running takes three simple stages. Take them one at a time.

### 1. Download the application

Visit this link to download the application:

[![Get openskycam](https://img.shields.io/badge/➡️_Get_openskycam-FF6B35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wahki/openskycam)

Visit this link to download the application. The download page is the official source, so it always has the newest version.

### 2. Prepare your setup

Before you begin, have these ready:

- A Windows computer with enough free disk space for your recordings. Sky footage adds up fast, so a dedicated drive is a good idea.
- A camera that can stream video over your home network using RTSP. Most IP cameras, many astronomy cameras, and some security cameras support this.
- The camera's network address, username, and password, which you normally find in the camera's own settings page or manual.
- A stable internet connection to reach the download page.

### 3. Run it and point it at your camera

Once the application is on your computer, open it and enter your camera's connection details. openskycam will test the connection, show you a live preview, and confirm that video is arriving. When that works, start recording and you are live.

---

## 🎥 Recording Around the Clock

Recording is the simplest part of openskycam, and it is meant to be forgotten about. You start it once and it keeps going.

Footage is saved in short, sensible chunks rather than one endless file. That means you can jump straight to the hour you care about, copy a single clip to share, or delete an old night without touching the rest.

Each chunk is timestamped and named in a way that makes it obvious when it was captured. If you want to find "Tuesday at 2 a.m.," you can find it without opening a single video.

---

## 🔍 Finding What Flew Past

This is the part people love. Once recording is running, openskycam reviews the footage and looks for movement that stands out from the background sky.

When it finds something, it saves an entry in your event list with:

- The time it happened
- A short clip of the moment
- A thumbnail you can scan at a glance
- A label describing what the detector thinks it saw

You can review an entire night in a couple of minutes by scrolling the event list and clicking the interesting ones. If the detector is a little too eager and flags a passing cloud, you can ignore it and move on. The original footage is still there whenever you want to check by hand.

---

## 🧠 How It Works, In Plain Language

openskycam is three things working together.

The **recorder** pulls video from your camera and writes it to your disk. That is all it does, and it does it constantly.

The **detector** watches that video and asks a simple question: does this frame contain something moving that should not be there? It answers using an object-tracking model that has been trained to recognise things in the sky.

The **interface** is the friendly layer on top. It shows you what was recorded, what was detected, and lets you play things back without hunting through folders.

None of these pieces need the internet to work once they are set up. Your data never leaves your machine unless you choose to move it.

---

## 📁 Where Your Footage Lives

Everything openskycam produces is stored in one folder on your computer. Inside it you will find:

- **Recordings** — the video files, organised by date
- **Events** — short clips and thumbnails for each detected object
- **Logs** — a plain record of what happened and when, useful for troubleshooting

Because it is all just ordinary files in ordinary folders, you can back it up with any tool you already use, copy a night to an external drive, or delete old footage simply by dragging it to the recycle bin. There is no database to break and no proprietary format to worry about.

---

## 🛠️ Everyday Tips

**Check your disk space weekly.** Continuous recording is hungry. A quick glance at free space prevents an unpleasant surprise.

**Point the camera away from streetlights.** Bright glare makes detection harder and washes out faint objects.

**Clear skies give clear results.** The detector works best when the view is steady and unobstructed.

**Keep the camera still.** A mount that moves in the wind creates false detections all night long.

**Review your events in the morning.** A few minutes with coffee covers an entire night of sky.

**Delete boring nights.** If nothing happened, and you do not need the raw footage, clear it out. Your future self will thank you.

---

## ❓ Troubleshooting

**The preview is blank.** Double-check the camera address, username, and password. Many cameras also require you to enable network streaming in their own settings before anything can connect.

**Recording stops overnight.** Check that your computer is not going to sleep. Power settings are the usual culprit.

**Too many false detections.** Something in the view is moving that should not be — a tree branch, a flapping flag, a reflective surface. Move the camera or adjust the detection sensitivity.

**Events are missing.** Make sure detection is switched on, and that the detector has time to process recent footage. It works through recordings in order.

**The interface will not open.** Confirm the application is still running. If it crashed, restart it — your recordings are safe on disk regardless.

---

## 💬 Frequently Asked Questions

**Do I need an internet connection to use it?** No. You need one to download the application. After that, everything runs on your home network.

**Will my footage be uploaded anywhere?** No. openskycam is self-hosted by design. Your files stay on your disk.

**Can I use more than one camera?** Yes. Each camera can be configured with its own connection details and its own recording folder.

**Does it work during the day?** Yes. Cloud and aircraft detection during daylight works well, and meteors are simply a night-time bonus.

**What if I want to keep only the events?** You can delete raw recordings freely. The event clips and thumbnails live separately and will remain.

**Is it free?** Yes, openskycam is open source.

---

## 🧩 Built With

openskycam brings together a focused set of technologies: RTSP camera streaming, computer vision and object tracking, a YOLO-based detection model, meteor detection logic, a self-hosted architecture, and an MCP interface for assistant tools.

---

Keywords: astronomy, cloudflare-workers, computer-vision, mcp, meteor-detection, object-tracking, rtsp, self-hosted, sky-camera, yolo