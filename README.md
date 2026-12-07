# KingsTeam Olympiad (national vocational quest olympiad with a browser video studio)
Национална платформа за квест олимпиади по професии със собствено видео студио в браузъра.

KingsTeam runs career quest olympiads for children from kindergarten through 12th grade: a child picks a career such as "Detective", "Architect" or "Doctor" and takes tests in rounds, each starting with a video lesson. We built the whole platform from scratch in eleven weeks, from registration and class payment to timed video tests, QR-verified certificates and a full video editor inside the admin area.

**Live:** https://kingsteamolympiad-qp.com · **Case study:** https://saitami.bg/en/kingsteam-quest-olympiad-video-studio

![The video studio in the admin area](screenshots/video-studio.webp)

## What it does for the client

The olympiad serves eight kinds of users (student, graduate, teacher, kindergarten teacher, expert, manager, sponsor and administrator), each with their own dashboard. The register holds 3 524 schools and kindergartens in 5 414 populated places, imported from the public register of the Ministry of Education and Science without losing a single existing record. There are 15 careers, 63 tests and 603 questions.

A teacher registers and pays for a whole class at once. Every participant gets a personal code, and anyone who passes the final receives a PDF certificate with a QR code that can be verified publicly without revealing the child's name.

The lessons are videos, and the client wanted to edit them in the admin area like in CapCut or Filmora. The studio runs in the browser with nothing to install, and test questions sit as markers on the timeline: wherever a marker is, the video stops and the child answers. One button exports the finished video and attaches it to the test with its questions.

Coding started on 28 June 2026 and the site went live on 15 September, as announced. Over three months, 185 client requests were tracked, each with a number, a solution and a status, in a register that never deletes a row.

## Key features

- Video studio in the browser: drag in video, photos and music, cut, speed up, mute, colour-adjust and crop clips
- 13 transitions that look the same in the preview and in the exported file
- Animated captions in six fonts, stickers and picture-in-picture on up to eight stacked tracks
- Camera and microphone recording straight into the project; 16:9, 9:16, 1:1 and 4:3 formats; undo, shortcuts and autosave
- Test questions as markers on the timeline that move with their clip
- Full HD export rendered on the server with FFmpeg, in three steps to fit a 2-core, 2 GB server
- Tests with a timer, multiple-choice and open questions, images, maths symbols, video prompts and a code word per round
- Rounds (qualification, final, superfinal) with their own rankings
- PDF certificates with a publicly verifiable QR code, and class payment by the teacher
- Home page with animated tickets, a three.js globe and a map of participants by region, editable by the administrator

## Architecture

```mermaid
flowchart LR
  users["Students, teachers and staff - 8 roles"] --> web["Web app - Next.js"]
  admins["Administrators"] --> studio["Video studio in the browser"]
  studio --> web
  studio -->|"MediaRecorder"| rec["Camera and microphone"]
  web --> api["API - NestJS"]
  api --> db[("PostgreSQL")]
  api --> render["Video render - FFmpeg"]
  render --> media["Exported lesson videos"]
  api --> cert["PDF certificates with QR code"]
  web --> globe["three.js globe and region map"]
```

The browser preview and the server export compute timing with the same function, so a caption at 3.2 seconds in the preview is at 3.2 seconds in the file. A two-minute Full HD video exports in about three minutes using 624 MB of memory.

## Stack

- **Web:** Next.js 15, TypeScript, three.js, MediaRecorder API
- **API and data:** NestJS, PostgreSQL, Drizzle ORM
- **Video:** FFmpeg server-side rendering

## Screenshots

![Questions on the timeline](screenshots/timeline-questions.webp)
Test questions as yellow markers on their own track; the video stops at each one.

![Transitions panel](screenshots/transitions.webp)
Choosing one of the 13 transitions between two clips, with its duration.

![Recording and export](screenshots/recording-and-export.webp)
Voice, camera and screen recording in the studio, with the server export running.

![Home page with tickets and globe](screenshots/home-tickets-globe.webp)
The home page: three animated tickets to the three kinds of competitions, with the globe below.

![Calendar and careers](screenshots/calendar-and-careers.webp)
The calendar of rounds and the careers, each with its own character and number of registered participants.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
