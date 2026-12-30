# Crunchcast

Exam season as an arcade game. Crunchcast turns your next six weeks of tests, quizzes, essays and projects into a pixel-art world map, and every day with three or more major assessments becomes a boss fight you can prepare for.

**[Open the live demo](https://freedomwarriorx86.github.io/crunchcast/)**

![Crunchcast's world map, with a boss fight on a crowded exam day](docs/crunchcast.jpg)

## How it plays

- **Map:** each school day is a stage on a winding path: clear, cloudy, rain or boss. Your character stands on today. Pick any stage to see what is due and how ready you are.
- **Bosses:** a pile-up day is a thundercloud boss with an HP bar. Every prep session you finish deals a hit, and finishing them all defeats the boss.
- **Quests:** prep sessions are spread automatically over lighter days before each assessment, never on the day itself. Each one earns XP toward your next level and keeps your study streak alive.
- **Study:** pick an assessment and fight a focus battle (a study timer where the boss loses HP as time runs down; winning completes one of its quests), or drill its flashcards. Cards climb five mastery levels and missed ones come back round. Add cards one at a time or paste a whole list.
- **Requests:** Crunchcast picks the lightest nearby day and writes a polite reschedule request to the right teacher. The teacher answers in a dialog box, and an approved request moves the assessment on the map.
- **Party:** swap share codes with classmates to see who faces the same bosses, chat in that day's storm room, and rally the party behind one co-signed group request.
- **Log and Player:** every assessment and how heavy each week is, plus your level, trophies, your classes with teacher names, and a wardrobe to dress your character. Some items unlock with levels, streaks, trophies and boss wins.

Day and night levels, chiptune sound effects with a mute switch, and reduced motion are all supported.

## Run it locally

```bash
git clone https://github.com/freedomwarriorx86/crunchcast
cd crunchcast
python3 -m http.server 8080   # then open http://localhost:8080
```

The app is a single `index.html` in plain HTML, CSS and JavaScript, with no build step. It opens with sample assessments and classmates so you can try every feature, and the sample resets when you reload.

Built for CosmoHacks 2026 ("Tech for Student or Community Life").

## License

MIT. See [LICENSE](LICENSE).
