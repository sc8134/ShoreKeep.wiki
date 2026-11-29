# Architecture

Shorekeep uses a hybrid approach:

- **yt-dlp** handles URL extraction and complicated streaming protocols (HLS, DASH, live)
- **MY-DL** handles normal progressive HTTP downloads with parallel connections, resume, and rate limiting
- **ffmpeg** is used for merging streams and extracting audio

The desktop app runs a local agent that talks to the backend for quotas and job management, but keeps sensitive things (like cookies) on the local machine.

Progress is streamed via SSE. When Redis is available it switches to a more scalable pub/sub approach.