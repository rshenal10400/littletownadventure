# 小镇冒险 · Little Town Adventure

A 3D browser game for learning Mandarin at HSK 1 level, covering all 300 words of the HSK 3.0 Level 1 syllabus (November 2025). Explore a small Chinese town, help the locals and answer in Chinese to move the story on.

## Play
Open `index.html` in a browser. Nothing to install. The game loads three.js from a CDN, so it needs an internet connection.

- **Move:** joystick, or WASD / arrow keys
- **Look around:** drag the screen
- **Talk / interact:** 💬 button, or E / Enter
- **Run:** 跑 button, or Shift
- **Jump:** 跳 button, or Space

Landscape works best on phones. Turn sound on to hear the pronunciation.

## Story
1. **The Missing Cat:** find Boss Wang's lucky cat before the Lantern Festival
2. **A Visitor from Beijing:** help Mr. Lin find his lost book
3. **Xiaobai's Treasure:** return the things the cat collected to their owners
4. **The Big Test:** study with friends, pass the HSK 1 test and celebrate at the graduation party

After the ending, free play stays open: delivery jobs, market stalls, word crystals and practice chats.

## Features
- **All 300 HSK 1 words:** each friend in town teaches a topic. Tap 📚 Lesson in any chat for new-word cards and quizzes (meaning, listening and reverse). Spaced repetition brings words back when they're due, and 📖 → Review runs your due words.
- Vocabulary book grouped into 10 topics, with progress per topic
- Tap any Chinese word for its pinyin, meaning and character breakdown
- Listening questions read aloud by the browser's speech voice
- Chinese, pinyin and English captions, each one switchable
- Vocabulary book, achievements and autosave (stored in the browser)
- Graphics quality setting (Low / Medium / High) in ⚙️. Phones start on Medium, and the resolution adjusts automatically to keep the frame rate smooth

## Android app
Every push to `main` builds an APK with GitHub Actions and publishes it as a release.

**Install:** on your phone, open
[releases/latest/download/LittleTownAdventure.apk](https://github.com/rshenal10400/littletownadventure/releases/latest/download/LittleTownAdventure.apk),
then open the downloaded file and allow installing from your browser when Android asks.

- Works offline: the game and three.js are bundled inside the app
- Full screen, landscape, and the back button closes chats and panels
- Pronunciation uses Android's text-to-speech. If you hear nothing, install a Chinese voice under Settings → Text-to-speech (for example Google Speech Services)
- Progress is saved inside the app, separately from the browser version

The signing key (`android/app/littletown.keystore`) is committed on purpose, so every build has the same signature and installs as an update over the last one. It isn't suitable for publishing on Play Store.
