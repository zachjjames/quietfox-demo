# QuietFox (demo)

QuietFox is a web app that matches adults for calm, anonymous, one-on-one voice calls. It's peer support, not therapy.

**[Try the demo](https://zachjjames.github.io/quietfox-demo/)**

![QuietFox logo: two red foxes in a forest at night](share-image.jpg)

> This repository is a front-end demo that runs in your browser on sample data. It has no server, so accounts, matching, calls, and messages are simulated. The full application is still in development, and its source code is private.

## What to try

- Sign up and verify a phone number. Nothing is sent anywhere, so use made-up details and any 6-digit code.
- Select **Start talking** to get matched and see the call screen.
- Rate the call and send a request to stay connected.
- Send a message containing a phone number or email address to see it blocked.
- Use the menu button at the bottom right to jump to any screen.

## Why I built it

I had the idea in 2020. Many people have a rough day and just want someone to talk to before bed, without video, real names, or the pressure of a therapy app. I started building it in October 2026.

## How the full app works

1. **Queue:** A user asks to talk and joins the queue.
2. **Matching:** The PHP back end pairs two waiting users and stores the match in MariaDB.
3. **Signaling:** The two browsers exchange connection details through the server.
4. **Call:** WebRTC connects the browsers peer to peer, using ICE/STUN for NAT traversal. DTLS-SRTP encrypts the audio.

It also has session-based logins, messaging, and an admin dashboard for moderation.

## Built with

| Part | Technology |
| --- | --- |
| Front end | HTML, CSS, JavaScript |
| Back end | PHP on Apache |
| Database | MariaDB |
| Voice calls | WebRTC, ICE/STUN, DTLS-SRTP |
| Demo hosting | GitHub Pages |

I developed QuietFox with AI-assisted development: I wrote the prompts, edited the code, and tested the features with multiple accounts and browsers.

## Author

Zachary James · [GitHub](https://github.com/zachjjames) · [zjames3@umbc.edu](mailto:zjames3@umbc.edu)

© 2026 Zachary James. All rights reserved. See [LICENSE](LICENSE).
