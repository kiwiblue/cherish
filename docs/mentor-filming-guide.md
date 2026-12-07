# Filming mentor videos for Cherish

A short guide for recording wisdom from husbands who have been married 30 years or more.

## Who to film

- Men married 30+ years whose wives would agree their marriage is a good one.
- Men who are honest about what they got wrong, not just what they got right.
- A mix of ages, backgrounds and seasons: men who walked through loss, illness, money trouble or a hard patch in their marriage.
- Ask your pastor and church leaders for names.

## Before you film

- **Get written consent** from the mentor to publish the video in the app. If he talks about his wife in any detail, get her OK as well.
- Tell him the topics in advance so he can think, but don't script him. Real stories beat polished answers.
- Let him know each video is short: 2 to 4 minutes, one question per video.

## Setting up

- **Phone is fine.** Film in landscape, at eye level, on a tripod or a steady stack of books.
- **Sound matters most.** Use a clip-on (lavalier) mic if you can. Film in a quiet room with soft furnishings, not a kitchen or a hall.
- **Light his face.** Sit him facing a window, not with a window behind him.
- Frame him from the chest up, slightly off-centre, with a simple background.

## During filming

- Ask one question, let him answer, then move to the next. You'll cut each answer into its own video.
- Ask him to repeat your question in his answer ("The biggest mistake I made as a young husband was…"), so the video makes sense on its own.
- If an answer runs long, ask: "If you had to say that in one minute, what would you say?"
- Finish with: "What would you tell a young husband to start doing this week?"

## Questions by topic

The app groups videos under these topics.

**Listening to her** (`listening`)
- What did you learn about really listening to your wife?
- When did you realise she didn't need you to fix things?

**Conflict and repair** (`conflict`)
- How do the two of you handle disagreements now, compared with early on?
- What's the best apology you ever gave her?

**Hard seasons** (`hard`)
- What was your hardest season together, and what got you through?
- How did you care for her when she was struggling?

**Keeping romance alive** (`romance`)
- How have you kept romance going after 30+ years?
- What small thing do you do that she loves?

**Faith at home** (`faith`)
- How do you pray together, practically?
- What does leading your home by serving look like for you?

**Kids and marriage** (`kids`)
- What did you do to protect your marriage when the kids were small?
- What do you wish you'd done differently as a dad and husband?

**Money and work** (`money`)
- How did you handle money as a couple without it becoming a fight?
- How did you stop work from taking over?

**The long haul** (`long`)
- How has the way you love her changed over the years?
- What's the biggest mistake you made as a young husband?

## Uploading

1. Trim each answer into its own video (2 to 4 minutes).
2. Upload to YouTube as **Unlisted**, so only people with the app can find it easily.
3. For each video, note:
   - the YouTube link
   - the topic (from the list above)
   - a short title, like "What I wish I'd known about listening"
   - the mentor's first name and years married
   - the length in minutes
   - optionally, a question for the husband to ask his wife afterwards
4. Send those details to Claude, or add them to `mentors.json` yourself. New videos appear in the app as soon as the change is published, with no app update needed.

## Example entry in mentors.json

```json
{
  "id": "bob-listening-1",
  "topic": "listening",
  "title": "What I wish I'd known about listening",
  "mentor": "Bob",
  "years": 42,
  "mins": 3,
  "youtube": "VIDEO_ID",
  "ask": "When do you feel most listened to?"
}
```
