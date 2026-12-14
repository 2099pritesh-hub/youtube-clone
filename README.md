# YouTube Clone: Full-Stack, Cloud-Native Video Platform

A YouTube-style video sharing platform built with **TypeScript, Next.js and Express.js** and deployed on **Google Cloud**. Users sign in with Google, upload videos, and watch them after they have been transcoded by an event-driven processing service.

![Architecture](docs/architecture.png)

## Features

- Browse a list of uploaded videos
- Watch a video
- Sign in and sign out with Google (Firebase Authentication)
- Upload a video
- Watch the transcoded version of an uploaded video

## Tech Stack

| Area | Technologies |
|---|---|
| Language | TypeScript |
| Web client | Next.js |
| Video processing service | Express.js, FFmpeg, Docker |
| Auth and data | Firebase Auth, Firebase Functions, Cloud Firestore |
| Cloud | Google Cloud Storage, Google Cloud Pub/Sub, Google Cloud Run |

## Architecture

1. **Cloud Storage** stores the raw videos uploaded by users and the processed videos.
2. When a raw video is uploaded, **Pub/Sub** sends a message to the video processing service.
3. A non-public **Cloud Run** service (Express.js + FFmpeg, packaged with Docker) receives the message, transcodes the video and uploads the result back to Cloud Storage.
4. **Cloud Firestore** stores the metadata for each video.
5. A second **Cloud Run** service hosts the **Next.js** web client.
6. The web client makes API calls to **Firebase Functions**.
7. Firebase Functions fetch video data from Firestore and return it, and also generate the signed URLs used for uploads.

## Repository Structure

```
youtube-clone/
├── video-processing-service/   # Express.js + FFmpeg service, runs in Docker on Cloud Run
├── yt-web-client/              # Next.js web client
└── README.md
```

## Getting Started

> Replace the commands below with the ones in each folder's `package.json` if they differ.

### Prerequisites

- Node.js (LTS) and npm
- Docker
- FFmpeg (for running the processing service without Docker)
- A Google Cloud project with Cloud Storage, Pub/Sub and Cloud Run enabled
- A Firebase project with Authentication (Google provider), Firestore and Functions enabled

### Run the web client

```bash
cd yt-web-client
npm install
npm run dev
```

### Run the video processing service

```bash
cd video-processing-service
npm install
npm run build
npm start
```

Or build and run it with Docker:

```bash
docker build -t video-processing-service .
docker run -p 3000:3000 video-processing-service
```

### Configuration

Add your own Firebase and Google Cloud settings (project ID, bucket names, Pub/Sub topic) in the environment or config files of each service. Do not commit credentials or service account keys.

## Demo

A public demo is not hosted. Open uploads would need content moderation, so the app is not exposed to the internet.

Demo video: _add link here_

## What I Learned

- Designing an event-driven pipeline with Cloud Storage, Pub/Sub and Cloud Run
- Containerising a Node.js service with Docker and deploying it to Cloud Run
- Transcoding video with FFmpeg
- Using Firebase Authentication, Firestore and Functions with a Next.js client

## Author

Pritesh Maheshwari: [LinkedIn](https://www.linkedin.com/in/maheshwari-pritesh/) · [GitHub](https://github.com/2099pritesh-hub)
