# 🎯 CrossFire: The Mock Interview That Challenges Your Answers

Ever frozen when an interviewer asked “Why?” CrossFire prepares you for that moment with a camera-on mock interview built around your own role and projects.

## The problem
Many students know their subjects but struggle to explain and defend their answers. Lists of common questions don't train them for follow-ups.

## Features
- **Personal setup:** role, company type, skills, projects, job description and difficulty. You can speak your explanation.
- **Preparation:** topics to revise and six likely questions with hints.
- **Video-call style interview:** your camera, an on-screen interviewer and questions read aloud.
- **Voice or typed answers**
- **CrossFire follow-ups:** challenges a claim in your answer.
- **Practice score** with highlighted weak phrases, tips and stronger versions.
- **Video replay** to check eye contact and posture.
- **Three weak spots**, retake and score comparison.
- **Downloadable report**
- **Local profile and progress dashboard**
- **Backup mode** with fixed questions if the AI is unavailable.

## How it works
Tell us → Prepare → Interview → Results → Improve → Retake

## Scoring
| Area | Weight |
|---|---|
| Correctness | 40% |
| Clarity | 25% |
| Follow-up depth | 25% |
| Pace and filler words | 10% |

## Tech stack
- HTML, CSS and JavaScript (no framework)
- Web Speech API, MediaRecorder and camera access
- Google Gemini API
- Vercel serverless function

## Project structure
```
├── index.html      # home
├── register.html   # local profile
├── app.html        # interview
├── progress.html   # score history
├── about.html      # how it works
├── style.css
├── api/
│   └── coach.js    # server function that calls Gemini
└── README.md
```

## Setup
1. Fork or upload this repository to GitHub.
2. In Vercel, choose **Add New → Project** and import it.
3. Create an API key in Google AI Studio.
4. In Vercel, add the environment variable `GEMINI_API_KEY`. Optionally set `GEMINI_MODEL` (default: `gemini-flash-latest`).
5. Redeploy, open the link in Chrome and allow camera and microphone access.

**Never commit your API key.**

Opening `app.html` directly, without the server function, uses backup mode.

## Privacy
- Video stays in your browser and is not uploaded by the app.
- Your interview details and answer text are sent to Google Gemini. Free-tier data may be used to improve Google's products.
- Your browser's speech recognition may send audio to the browser vendor.
- Recent scores are saved in your browser's local storage.

## Limitations
- The score is a practice guide, not a hiring prediction.
- AI feedback can be wrong.
- Backup mode cannot check whether an answer is correct.
- Voice features depend on browser support; Chrome is recommended.
- Filler-word counts are approximate.
- The server function has only a basic rate limit, so public use can spend your API quota.
- The profile is stored in one browser; it is not a secure account.

## Future ideas
- More roles and question rounds
- Indian language support
- Longer progress history

## Credits
Built by a solo student developer with AI assistance, for Silicon Valley Buildathon. Uses Google Gemini.
