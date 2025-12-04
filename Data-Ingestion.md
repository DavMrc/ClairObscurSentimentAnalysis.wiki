This project is funded upon two major data requirements: the **text transcript** of the dialogues of the game, and the **audio lines** themselves.

"If I can acquire them both, possibly at the same time, I'm in for the next step", I thought.

And that is true, only... it's not as simple as it sounds.

# 0. The initial idea
To gather all of the dialogues, in both formats, I had a *very* hacky idea. I would play the game, screen record it, then on the video footage apply two functions:
1. "watch" the video, checking for existance of static elements like the in-game HUD (like, health bar), the subtitles etc. to determine what scene that is
2. if the scene contains subtitles, then perform Optical Character Recognition (OCR) to transcribe the subtitles into a transcript.

... Yeah. You can see as many problems as you want in this, for example but not only:
- how do I know in which chapter I am, based on the subtitles alone?
- how do I know which "line" of dialogue is the character at? Since a line can span more than just one subtitle block
- how do I get the lines of dialogue that are not in the subtitles? For example, some dialogue lines are narrated at bottom right and they have no clear indication of the character speaking, just the character's icon
- what if the OCR does not recognize the characters correctely? Or if it picks up a text from something that is not a dialogue?

Some screenshots to give a better idea:

| <img width="640" height="360" src="https://github.com/user-attachments/assets/e6c4ff8d-1f68-41e6-a6de-02631254a80b" /> |
|:--:|
| Combat: recognizable by the HUD |
| <img width="640" height="360" src="https://github.com/user-attachments/assets/1adcb6e4-6c38-4abe-9873-04d5b38e3d89" /> |
| Dialogue: recognizable by the subtitles |
| <img width="640" height="360" src="https://github.com/user-attachments/assets/8d7aa13c-ef11-4ec1-bae6-3a7f64866d78" /> |
| Open World Exploration: recognizable by the bottom-left HUD |
| <img width="640" height="360" src="https://github.com/user-attachments/assets/185a741a-cbc9-4107-b72f-60df58bb6690" /> |
| Side dialogues: recognizable by the bottom-right HUD |

So... a hard work, but... necessary? I don't think there is just all the dialogues of the game, freely and publicly available, right? Right?

# 1. Web Scraping the Dialogues
Yes, yes there are! Take a look at this [awesome website](https://www.dawnborn.com/game-transcripts/clair-obscur-expedition-33-game-transcript-all-dialogues/): it has all I need, and in a simple, fancy style! No dynamic loading of the page, no registration, no cookies, no nothing that would otherwise impede "simple, quick and traditional" web scraping!


