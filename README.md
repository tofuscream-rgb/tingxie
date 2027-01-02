# 听写本 Tīngxiě

A Chinese vocabulary app for spaced-repetition flashcards and dictation (听写) practice. Import your word list, hear each word read aloud, and write it from memory.

It runs entirely in your browser from one HTML file plus a `data/` folder for story cards, with no account, no server, and no install.

## Features

**Review** shows flashcards: see the character in a 田字格 grid, recall the pinyin and meaning, then flip to check. Rate each card **Again**, **Hard**, **Good**, or **Easy**, or mark it **Mastered** so it never comes back.

Each review starts with a choice of session:

- **Spaced review:** Words that are due come first, then new words up to your daily limit. Your ratings decide when each word comes back.
- **Study all:** Every word you haven't mastered, in random order, as extra practice. Ratings don't change your review schedule, and the daily new-word limit doesn't apply. Words you've practised are skipped until you start a fresh round.

Pick a session size of 5, 10, 20, or all of the available words. When a session ends you can continue with the next batch.

**Quiz** is the dictation (听写) practice. It reads 10, 20, or all of your words in random order, then shows your score and what you missed.

- Single characters are read the way a teacher would in class (诗，古诗的诗) so sound-alike characters can be told apart. Choose **Phrases** to be dictated the example phrases instead.
- Answer by **typing**, by **writing on paper**, or by **writing on screen** (see below), and mark yourself in the two writing modes. The app remembers your choice.
- In typing and paper modes, the stroke order animation pops up when the answer is shown, with the buttons to mark yourself or go to the next word.
- **Retry the missed** runs a new round with only the words you got wrong.
- Missed words are added to your flashcard reviews automatically, once per word per quiz (a retry doesn't push the same word back again).
- Handwriting (paper and screen) keeps its own schedule and score, so the app can tell what you can write from what you only recognise. A lesson's **Progress** shows how many characters you can write, and the notebook's **Can read, can't write yet** filter picks the ones you recognise but miss in dictation.

**Writing on screen** is free handwriting for dictation on an iPad with Apple Pencil, or with a finger or mouse. Nothing is shown while you write: no outline, stroke order, pinyin or answer.

- One box per character, with a 米字格, 田字格 or plain 方格 grid, in small, medium or large, and a thin, medium or thick pen (**Writing settings**, remembered).
- **Pen** and **Eraser** (erases whole strokes), **Undo**, **Redo** (or `Ctrl`/`Cmd`+`Z`, with `Shift` to redo) and **Clear**.
- Apple Pencil pressure changes the line width. While the Pencil is in use, touches from your palm are ignored; **Pencil only** ignores fingers entirely. The page doesn't scroll while you write in a box, only outside it.
- **Full screen** gives the boxes the whole screen and stays on from word to word. Your writing is kept when you rotate the iPad or reveal the answer.
- **Show answer** puts what you wrote next to the correct characters, with pinyin, meaning and example words, plus **Stroke order** and **Story** buttons. Then mark **I missed it** or **I got it**. **Correct it** lets you write it again below while your first try stays for comparison. The results screen shows small copies of what you wrote.
- This runs in the browser, so it can't use iPad-only Pencil features such as double-tap to switch tools or hover.
**笔顺 Stroke order** animates how to write a word, stroke by stroke. It pops up in the Quiz, and you can open it from the back of a flashcard. Choose **Write it yourself** to trace each stroke in order: wrong strokes are rejected, and a hint appears after 2 misses. Stroke order needs an internet connection.

**Reading** shows your textbook passages with pinyin above each character. Tap any word to hear it and see its meaning, along with any matching words in your deck. Words from your deck are underlined, and the deck words in each lesson are listed at the top. Play a single line or the whole lesson aloud, and turn the pinyin or underlining off. Tap a word that isn't in your deck and its dictionary definition appears (the dictionary downloads once, about 4 MB, then works offline). **Edit text** fixes wrong or missing characters and works out the pinyin again. Passages come from passage files or lesson packs (see below). **Remove passage** takes the open passage out of the deck (tap twice to confirm, then **Undo** if you change your mind).

**Decks** lets you find a deck's readings in your textbook PDF, import word lists from CSV, Excel, or lesson packs (with **Undo** right after adding to a deck), switch between decks, mark words mastered, set a daily limit for new words in Spaced review, pick the voice that reads words aloud under **Voice** (with a **Test** button), choose a light, dark, or system theme under **Appearance**, and back up or restore your progress.

**Story cards** (chữ Hán kể chuyện) help you remember how to write a character from its parts. A bottom sheet with three layers:

1. The big character, its pinyin, and the Hán Việt reading with the Vietnamese meaning, e.g. `GIA · nhà`.
2. Tap it: the character drawn with each part in its own colour, the part names (marked **meaning** or **sound** for the part's role), a one-line hook, the story, and Vietnamese words that share the character (hoàng gia 皇家, chuyên gia 专家). The story is labelled **origin** when it follows the character's real etymology and **memory trick** when it's only a way to remember it. The stories, hooks and meanings themselves are in Vietnamese. False friends get a ⚠️ note.
3. Tap a part: other characters in your decks with that part, and a **Same Hán Việt reading** row of characters in your decks with the same Hán Việt reading.

Characters with no data say "No story for this character yet". Where it appears:

- **Review:** a **Story** button on the back of each flashcard.
- **Reading:** the same button in the word panel.
- **Quiz:** a **Story** button with each answer, and a **Writing hint** button that shows only each character's hook, never the character. A wrong answer opens the story card for the characters you missed before you move on. In paper mode it opens when you tap **I missed it**, and closing it goes to the next word. Turn this off under **Decks → Story cards**.
- **Same sound, which character?** When your decks have three or more characters with the same Hán Việt reading, each new quiz adds one question like "vị giác: which one is vị?" with 未 / 位 / 味 / 胃 as choices.
- **Importing:** a word list lists any characters that aren't in `data/characters.json`. Choose **Continue without them** to import anyway. **Decks → Story cards** shows how many characters in the current deck have a card.

## Importing words

Upload a `.csv`, `.tsv`, `.xlsx`, or `.xls` file with these columns:

| word | pinyin | translation_en | example | example_en |
|------|--------|----------------|---------|------------|
| 诗 | shī | poem; poetry | 古诗、诗人、诗歌 | ancient poem, poet, poetry |
| 首 | shǒu | head; measure word for songs | 一首歌、首先、首都 | a song, first of all, capital city |

- Separate example phrases with `、` and their translations with commas, in the same order.
- Only `word` is required. Common alternative headers such as `hanzi`, `汉字`, `meaning`, and `拼音` are also recognized.
- If there's no header row, columns are read in the order shown above.
- Saving a CSV from Excel? Choose **CSV UTF-8** so the Chinese characters survive.

### Textbooks (我的课本)

The **Textbooks** tab is your shelf of textbook PDFs. Add them once (several at a time if you like) and they stay on this device.

- Each textbook shows its cover: the PDF's first page, or the next one if the first is blank. Under **Edit details** you can pick another page or a picture of your own, and set the title, grade, semester, publisher and edition. The app fills these in from the PDF where it can.
- Reorder the shelf with the arrows, **Archive** textbooks you've finished (they move to a hidden list), **Download PDF** to get the original file back, or **Delete** it from the device (tap twice).
- Adding the same PDF twice is caught, and files that aren't PDFs are refused.
- The files are kept in the browser's IndexedDB storage on this device only. They are never uploaded. Only the **Complete library** backup includes them (see Your data). The tab shows how much space is used and whether the browser has agreed to keep the files; browsers can still delete site data when a device runs low on space, and Safari may clear it after a few weeks without visits.
- A textbook linked before this tab existed is moved onto the shelf automatically.

#### Analyse a textbook

**Analyse** on a textbook reads the whole book on this device, with no deck needed, and works out its structure:

- **Units and lessons** from the contents page (目录), with each lesson's pages. Lessons are checked against their own pages by title. Without a contents page, lessons are found from their first pages (a lesson number with its title, or 语文园地, 口语交际 and so on). Unit headers on the pages (第六单元·阅读) and divider pages set the units and sections.
- **Repeated numbering:** books that number 识字 1, 2… and then 课文 1, 2… again are handled. Table rows are matched to the lesson with that number whose text uses the most of the row's characters, in book order.
- **Official lists:** 会认 characters from the 识字表, 会写 characters from the 写字表 and words from the 词语表, wherever they are in the book. Lists printed on a lesson's own pages (会认：…, 会写：…, 读一读：…) are used too. A character can be in both lists.
- **Printed page numbers** are worked out, so the preview shows them as well as PDF page numbers.
- Page headers, page numbers, footnotes, watermarks and the PDF's garbled pinyin are left out of the lesson text.

Everything found is shown in an **editable preview** before it's saved: lesson type, number, title, pages, and the three lists. **Show page** draws a lesson's first page to compare. You can also add, remove or rename lessons and units. Anything uncertain is marked ⚠: a title not found on its page, a lesson with no list, listed characters missing from the lesson's text (the PDF may have left them out), or table rows that match no lesson. Nothing is made up: what can't be found is left empty for you to fill in.

Reading a big book takes a while, with a progress bar. **Stop** keeps the pages read so far, and **Resume analysis** carries on from there, also after closing the app. Edits to the preview are kept on the device until you **Save to the textbook** or **Discard**. Saved lessons can be opened again with **Lessons**, or redone with **Analyse again**.

**Scanned books** (pictures of pages, with no text inside) are read with character recognition that runs in your browser. The first time, it downloads a character reader of about 27 MB, most of which is kept on the device; the page pictures are never uploaded. Expect 2 seconds or more per page, and you can stop and resume. It understands books laid out with a 第X课 page followed by pages headed 学生字, 读词语 and 读句子: those become the lesson's characters, words and reading text, and notes to parents and exercise pages are left out. Recognition makes mistakes, so characters it was unsure of are listed with ⚠. Compare each lesson with its pages before saving. Reading's Page view then works on the scanned pages too, with tappable words.

#### Lesson notebooks

Saving an analysis makes the textbook's **notebook**: a deck of its own, named after the book, with one flashcard per official character or word, and one Reading lesson per lesson. **Open notebook** on the shelf shows it as Textbook → Unit → Lesson. Each lesson has:

- **课文阅读 Reading:** opens the lesson in Reading on its own textbook pages (page view goes straight to them, without searching the book), and **Mark as read**.
- **生字学习 Characters:** the lesson's 会认, 会写 and 词语 lists as tables with pinyin, meaning and example words. Tap a character for its story card.
- **生字卡片 Flashcards:** Review with just this lesson's cards.
- **听写练习 Dictation:** the Quiz with the lesson's 会写 characters only, or all of its characters.
- **错字复习 Mistakes:** characters missed in dictation, or forgotten in flashcards, with buttons to practise them.
- **学习进度 Progress:** read or not, how many cards are known (from flashcards or dictation), dictation accuracy, and when it was last studied.

Units and the whole book have their own buttons, and you can tick several lessons and choose which characters to use (all official, 会认 only, 会写 only, 词语 only, not known yet, missed before). **Resume** goes back to the last lesson you opened, and **Weak characters** practises the ones you've studied but don't know yet, plus your mistakes. While a lesson is being studied, Review and Quiz show a bar with **Back to the notebook** and **Whole deck**.

How the cards are made:

- **Pinyin** comes from pinyin-pro, read in the lesson's context, so a character with two readings gets two cards (长 *cháng* in 弓长张, 长 *zhǎng* in 长大). A character taught in several lessons is one card.
- **Meanings** come from CC-CEDICT. **Example words** come first from the textbook's own 词语表, then from the lesson text, then from dictionary words made only of characters in this textbook. Each is labelled with where it came from. Words get the sentence of the lesson that uses them.
- Anything that couldn't be found (a meaning, examples, a translation) is left empty or marked “(?)” and flagged ⚠, never made up. You can edit cards in Decks as usual.
- If the same character with the same reading is already in one of your other decks, the new card uses your meaning and examples and starts from your progress there. Your other decks are not changed.
- **Update flashcards** builds again after you edit the lessons: cards keep their ids, so no progress is lost.
- **Export CSV** saves the cards of the book, or of the ticked lessons, in the usual import format (word, pinyin, translation_en, example, example_en).

**Print** (for a lesson, a unit, the whole book, the ticked lessons or a lesson's mistakes) makes A4 pages to print or save as a PDF:

- Choose any of: the original reading pages (as images of the PDF), a vocabulary table, a dictation worksheet with empty writing boxes, and an answer key at the end.
- Choose whether pinyin and meanings are shown, which characters to include (as for studying), a 田字格, 米字格 or 方格 grid, 12, 16 or 20 mm boxes, and pastel or ink-saving grayscale.
- Each lesson starts on a new page with the textbook, unit, lesson title and printed page numbers. The text is real text, so it stays selectable and searchable in a saved PDF.
- Page numbers appear at the bottom in Chrome and Edge. In Safari, turn on page numbers in the print options if you want them.

**Split view** (on an iPad in landscape, or any screen at least 900 px wide) shows the lesson's original textbook pages on the left, and the notebook, flashcards or dictation on the right. The pages stay while you switch between them; **‹ ›** move to the previous or next lesson. Turn it on with **Split view** in the notebook or the study bar.

A word you write correctly in dictation counts as known everywhere: its flashcard moves about two weeks or more ahead, and it leaves **Not known yet**. Using the writing hint, or getting it right only when retrying a miss, doesn't count. A word you miss goes back into your flashcard reviews once per quiz. Rating a flashcard never counts as being able to write the word.

### Textbook exercises (课后练习)

Each lesson in a textbook's notebook has a **Textbook exercises** section.

- **Without an exercise pack,** it lists the lesson's exercise pages. Write on the page with an Apple Pencil, a finger or a mouse, then mark it yourself.
- **With an exercise pack,** the exercises are interactive: choose, match, fill in, put in order, mark a picture, or write. **Check answer** marks your work, **Hint** and **Show answer** help when you're stuck, and **Try again** keeps what was right. Tap any word in the instructions for its pinyin and meaning.

Add a pack with **Add exercise pack** in the notebook. Results are kept apart from flashcard and dictation schedules. Packs and your writing are included in textbook backups, and are only stored on your device.

A pack is a `.json` file. It contains no pictures, only where they sit on the page (as percentages: left, top, right, bottom), and the app draws them from your own PDF:

```json
{
  "app": "tingxie-exercises", "version": 1,
  "book": {"title": "My textbook", "pages": 40},
  "answers": "reference",
  "exercises": [{
    "id": "p7a", "page": 7, "name": "选一选", "instr": "选择正确的字。", "en": "Choose the right character.", "hint": "Look at the left side.",
    "parts": [
      {"type": "choose", "q": "小（ ）", "pic": [10, 20, 40, 45], "opts": ["猫", "描"], "a": [0], "why": "猫 is a cat."},
      {"type": "match", "left": ["大", "多"], "right": ["少", "小"], "a": [1, 0]},
      {"type": "fill", "text": "我{}学生。", "bank": ["是", "在"], "a": [["是"]]},
      {"type": "order", "items": ["喜欢", "我", "你"], "a": [1, 0, 2]},
      {"type": "open", "q": "你喜欢什么？", "sample": "我喜欢看书。", "criteria": "A full sentence with 喜欢."}
    ]
  }]
}
```

There are three more types: `spots` (mark places on a picture), `draw` (write on part of the page) and `read` (read `pages` aloud, or recite them with `recite`). `page` is the PDF page, and `a` holds the right answers, counted from 0. Leave out `bank` to type the answer. `answers` is `reference` unless the answers come from the publisher (`official`).

### Correcting pinyin

Generated pinyin can be wrong. Tap a word in Reading, then **Fix pinyin**, and type it with tone marks or numbers (`fa4 xiao3r`).

- **Save everywhere** corrects the word in every reading, flashcard and exercise. A single character keeps its other readings.
- **Only here** corrects just that place.
- Corrections survive **Update flashcards**, are included in backups, and are listed in **Decks**, where they can be removed.

### Fixing lessons before saving a textbook

In a textbook's analysis preview:

- **Merge with next** joins two lessons. **Split** divides one at a page you choose; check which characters belong to each part.
- **Edit text** opens the lesson's reading text, and can read it from its pages again.
- **Section headings and series**: type the headings the book prints above its lists and analyse again with them. Saved under a series name, they are used for a new book only if they're found on its pages.

### Printing exercises

A notebook's **Print** has **Textbook exercises**, with the answers on a separate sheet if **Answer key** is ticked. Without an exercise pack, it prints the book's own exercise pages.

### Mistake notebook (错题本)

Open it from **Quiz** or from a textbook's notebook. It keeps the dictation words and textbook exercises you got wrong in the current deck, with your answer (handwriting included), the correct answer, the lesson and page, and how often you missed it.

- **Try again** repeats one mistake; **Retry exercises** and **Dictate missed words** go through all of them.
- A mistake moves to **Learned** once you get it right on two different days, or when you tap **I know this now**.
- **Often mixed up** lists characters you wrote in place of each other.
- **Extra practice** makes "which character fits?" questions from words in your deck. They're labelled as made by the app.
- It doesn't change flashcard ratings, and it's included in backups.

### Page view: read the real textbook pages

If a page prints no pinyin, the **Pinyin** switch shows generated pinyin above the lesson's words. If the page prints its own, the switch hides or shows that.

In **Reading**, choose a textbook from your shelf for the current deck to read each lesson on the real textbook pages instead of as plain text. **Read** on a textbook does the same.

- Each deck remembers its own textbook; choose **None** to read a deck as text only.
- Switch between **Text view** and **Page view** at the top of Reading. Page view appears once the deck has a textbook. Passages that aren't in the textbook, such as articles from elsewhere, are always shown as text, even in Page view.
- The app finds each lesson's pages by matching their text, then puts an invisible tap target over every word: tap one to open the usual word panel (pinyin, meaning, audio, stroke order, deck card).
- **Underline deck words** highlights deck words on the page, and turning **Pinyin** off covers the book's printed pinyin.
- Pages are drawn as you scroll, sharp on high-resolution screens, and you can pinch to zoom.

It needs a PDF with real text (not scanned photos) and an internet connection to load the PDF reader. Some browsers, Safari in particular, may clear a site's stored files after a few weeks without visits; just link the PDF again if that happens.

### Find readings in a textbook PDF

**Decks → Find readings in textbook** looks through your textbook PDF for the lessons that use the current deck's characters.

1. Pick the PDF. It's read on your device only, and is never uploaded or saved.
2. The app lists the likely lessons, with lesson number, title, printed page numbers, and the deck characters found in each. It also lists deck characters found nowhere in the PDF.
3. Tick the lessons you want. Each one's text appears in an editable box: compare it with your book and fix any missing characters (some PDFs leave characters out of their text).
4. Save. The lessons are added to the current deck with pinyin, marked **auto-scanned** in Reading, and words that match your flashcards show their meanings.

The character table at the back of the book (识字表/写字表) is never offered as a reading. Instead, the app reads it to tell you which lessons hold the deck's characters, and marks those lessons **in character table**. Wrapped lines are joined back into paragraphs, and poems and word lists keep one line each.

It works with PDFs that contain real text, not scanned photos of pages, and needs an internet connection to load the PDF reader.

### Passages

To read your own text in the **Reading** tab, import a `.json` file that holds just the Chinese text:

```json
{ "passage": { "title": "月亮", "text_zh": "快中秋了，阳历是九月。…\n\n连着几个台风来，…" } }
```

- The app splits the text into words and adds pinyin automatically. Check words with more than one reading, such as 长 or 还.
- `title` is optional. You can type or change it when importing. Blank lines (`\n`) start a new paragraph.
- `text` or `content` also work in place of `text_zh`, and `"passages": [...]` imports several at once.
- Adding pinyin needs an internet connection the first time.
- Tapping a word shows its pinyin and stroke order, plus the meaning if the word is in your deck. For your own meanings, use a lesson pack instead.

### Lesson packs

A lesson pack is a `.json` file that adds words and textbook passages to a deck in one import. Its passages appear in the **Reading** tab.

```json
{
  "app": "tingxie-pack",
  "deckName": "一年级下册 L10–12",
  "cards": [
    {"w": "诗", "p": "shī", "m": "poem; poetry", "ex": "古诗、诗人", "exen": "ancient poem, poet"}
  ],
  "lessons": [
    {
      "id": "l10", "num": 10, "title": "古诗二首", "pages": "62–63",
      "passages": [
        {
          "title": "池上", "py": "chí shàng",
          "era": "唐", "eraPy": "táng", "author": "白居易", "authorPy": "bái jū yì",
          "poem": true,
          "paras": [
            [["小娃", "xiǎo wá", "little child"], ["撑", "chēng", "to pole (a boat)"], ["，"]]
          ]
        }
      ]
    }
  ]
}
```

- `cards` use the same fields as a spreadsheet row: `w` word, `p` pinyin, `m` meaning, `ex` examples, `exen` example translations.
- Each paragraph or line in `paras` is a list of words, each written as `[text, pinyin, meaning]`. Punctuation is just `[text]`.
- `py` and the other `…Py` fields hold the pinyin for titles, eras, and authors, one syllable per character, separated by spaces.
- Set `"poem": true` to center the lines. `num` sets the lesson order, and `pages` is shown under the lesson title.
- Importing a lesson with the same `id` again replaces it.

## Spaced repetition

Scheduling uses **FSRS-4.5** (Free Spaced Repetition Scheduler) with its published default parameters. FSRS models how stable each word is in your memory and schedules the next review for when your chance of remembering it drops to your target, 90% by default. You can change the target to 85% or 95% under **Decks → Memory target**.

For a brand-new word, the first intervals are:

| Again | Hard | Good | Easy |
|-------|------|------|------|
| 1 day | 1 day | 4 days | 14 days |

After that, intervals adapt to how each word goes. **Again** also brings the word back a few cards later in the same session until you get it right.

## Keyboard shortcuts

| Key | Review | Quiz |
|-----|--------|------|
| `Space` | Flip card | Show answer (paper and screen modes) |
| `1`–`4` | Again, Hard, Good, Easy | `1` missed, `2` got it (paper and screen modes) |
| `0` | Again | |
| `M` | Mark as mastered | |
| `R` | Replay audio (after flipping) | Replay audio |
| `Enter` | Start or continue a session | Check answer, then next word |
| `Esc` | Close stroke order or the story card | Leave the answer box, or close stroke order or the story card |
| `1`–`4` | | Pick an answer (same-sound question) |
| `Ctrl`/`Cmd`+`Z` | | Undo a stroke (screen mode); with `Shift`, redo |

## Requirements

- **A Chinese keyboard** (pinyin input) to type answers.
- **A Mandarin voice on your device.** Audio uses your browser's built-in text-to-speech. Pick a voice under **Decks → Voice**. In Chrome, "Google 普通话（中国大陆）" usually sounds best and is chosen automatically when available. If the app warns that no Chinese voice was found, add Mandarin (Chinese, China) speech in your system's language or accessibility settings and reload.
- **Fixing a word the voice says wrong.** Browser voices choose their own pronunciation and can't be told the pinyin, so some words come out wrong (for example 拗 niù, read as ào). Tap the word in Reading, then **🎙 Record it** or **Add audio file**. From then on the app plays your recording for that word and reading in Reading, flashcards and the Quiz. **Use the voice instead** removes it. Recordings stay on this device and are included in the **Complete library** backup. Whole lines and lessons are still read by the voice.
- A modern browser: Chrome, Edge, Safari, or Firefox.

## Your data

Decks and progress are saved in your browser's local storage on each device. Nothing is uploaded anywhere.

Because of that, nothing syncs between devices unless you set up [sync](#sync-between-devices), and a browser can delete a website's data: Safari may clear it after a few weeks without a visit, and any browser may when the device runs low on space. Keep a backup somewhere safe, such as iCloud Drive. **Decks → Backup and restore** makes three kinds:

1. **Learning progress** (.json): decks, cards, progress and settings. Small.
2. **Progress and textbook lessons** (.json): adds each textbook's details, lessons, character lists, notebook and cover, but not the PDFs.
3. **Complete library** (.zip): everything, including the textbook PDFs. Large: about the size of your PDFs together.

**Restore from a backup** reads the file, shows what it holds (and, for the complete library, whether there's room for the PDFs), then asks:

- **Merge into this device:** adds new decks, cards, lessons and textbooks, and for each card keeps whichever progress is newer. Nothing here is removed. Textbooks are matched by their file, so the same PDF is never stored twice.
- **Replace everything** (tap twice): makes this device match the backup. Decks, progress and settings not in the backup are removed, and so are textbooks if the backup includes textbooks.

A textbook restored without its PDF shows **The PDF isn't on this device**; **Add the PDF** puts it back, after checking it's the same file. Backups from earlier versions of the app still restore.

## No sound on an iPad or iPhone?

1. Turn off silent mode in Control Center and turn the volume up.
2. Download a Chinese voice in the system settings: Accessibility → Read & Speak (Spoken Content) → Voices → Chinese.
3. Close the tab, open the site again, and use **Test voice** in Decks.

If a voice stays silent, the app tries another one by itself, and shows these steps if none of them speak.

## Running it yourself

The app is `index.html` plus the `data/` folder for story cards.

- **Locally:** Download both and open `index.html` in your browser. Browsers block a page opened straight from a file from reading `data/`, so story cards say "No story for this character yet" that way. Serve the folder instead, for example with `python3 -m http.server`, then open http://localhost:8000.
- **On GitHub Pages:** Fork or copy this repository, then go to **Settings → Pages** and deploy from the `main` branch, `/ (root)` folder.

## Sync between devices

Optional, in **Decks → Sync**. Decks, cards, lessons, progress, mistakes, pinyin corrections and each textbook's lessons stay the same on every device you sign in on, through your own free Firebase project. Textbook PDFs, covers, exercise packs, recordings, page writing, voice and theme stay on each device; move files with a **Complete library** backup.

**How it works:** the app syncs when it opens, shortly after you study, and when it's back online. It compares this device, the online copy and the last version both agreed on, so edits and deletions carry over and the newer progress wins. The first sync combines; nothing is replaced. If a device has lost most of its data, the app asks before deleting anything elsewhere.

**Setup, once:**

1. At https://console.firebase.google.com create a project (the free Spark plan, without Analytics).
2. **Authentication → Sign-in method:** switch on **Email/Password**. Under **Users**, add yourself with an email and a new password. Under **Settings → User actions**, switch off **Enable create (sign-up)**.
3. **Firestore Database:** create a database in production mode, then paste `firestore.rules` from this repository into **Rules** and publish. Only the signed-in owner can read or change their data.
4. **Project settings → Your apps:** add a web app and copy its `firebaseConfig`.
5. In the app, paste it into **Decks → Sync** on each device and sign in. Or put `projectId` and `apiKey` into `SYNC_PROJECT` in `index.html`, so only signing in is needed. They identify the project and aren't passwords.

## Words and phrases

Passages are split into words with the CC-CEDICT dictionary, your deck's words and a short list of set phrases in `index.html` (`PHRASES`), so 操场上 is 操场 + 上 while 而不是 stays whole. Scanned and pasted lessons saved earlier are split again when the app opens, keeping their text and pinyin. The dictionary has to be downloaded once, which happens the first time you tap a word.

Dictation shows the English meaning with each word, to tell apart words that sound alike. Turn it off in the quiz settings.

## Credits

- Scheduling algorithm: [FSRS](https://github.com/open-spaced-repetition) by the open-spaced-repetition project.
- Spreadsheet import: [SheetJS](https://sheetjs.com/).
- Reading scanned pages: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) PP-OCRv4 models (Apache 2.0), packaged by [@gutenye/ocr](https://github.com/gutenye/ocr) (MIT), run with [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT).
- Pinyin for imported and scanned passages: [pinyin-pro](https://github.com/zh-lx/pinyin-pro).
- Reading textbook PDFs: [PDF.js](https://mozilla.github.io/pdf.js/).
- Dictionary: [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict) (CC BY-SA 4.0), via [cedict-json](https://github.com/matt-tingen/cedict-json).
- Story card data (`data/`): copies of the files in the chinese-notebook app, which is the single source. Don't edit `data/` here: change or rebuild the data there with `tools/build_story.py`, then run its `tools/sync_story_data.py` with the path to this repo, which copies the files and checks that both repos match byte for byte. To give more of your characters a card, use **Decks → Story cards → Copy missing characters** and add them to that repo's `tools/story_extra_chars.txt` before rebuilding. The files:
  - `characters.json`: one entry per character, with `pinyin`, `hanViet`, `meaning_vi`, `parts` (`char`, `name_vi`, `role`), `hook_vi`, `story_vi`, `storyType` (`origin` or `mnemonic`), `vietWords`, `falseFriend_vi`, and `needsReview: true` when the reading, meaning or parts couldn't be taken from the sources.
  - `parts.json`: one fixed colour per part.
  - `part-names.json`: this app's own file, not one of the copies. `names` gives each part's Chinese name and pinyin, by where it stands (`l` left, `r` right, `t` top, `b` bottom, `o` around, `*` anywhere, empty for its plain reading); `at` gives where each character's parts stand, worked out from Make Me a Hanzi.
  - `strokes/NN.json`: stroke shapes, each tagged with its part.
  - Sources: parts, roles, etymology type and stroke shapes from [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) (dictionary LGPL-3.0; stroke graphics from the Arphic PL fonts, Arphic Public License). Hán Việt readings come from [hanviet-pinyin-wordlist](https://github.com/ph0ngp/hanviet-pinyin-wordlist) by Phong Phan (MIT) and the Unicode [Unihan](https://www.unicode.org/charts/unihan.html) database (Unicode License). Vietnamese meanings and words come from [CVDICT](https://github.com/ph0ngp/CVDICT) (CC BY-SA 4.0).
  - Licence texts are in `data/LICENSES/`.
- Stroke order: [Hanzi Writer](https://hanziwriter.org/), with stroke data from [Make Me a Hanzi](https://github.com/skishore/makemeahanzi).
- Fonts: Figtree and Noto Serif SC from Google Fonts.
