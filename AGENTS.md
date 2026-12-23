# Previously, on Earth

This repo has three purposes.

1. **The book.** The user is writing *Previously, on Earth*, a history written while reading, typeset with Typst. README.md explains how it is built and laid out. The look matters most: check any design change by rendering the pages and looking at them. The writing is deliberately casual and silly, set in very serious typography, and the design keeps that contrast.
2. **Finding the next book.** `books.yml` records every book the user has read for the project, with its topics and their notes on it. `reading-patterns.md` sums up what that record shows about how they read. Use both, together with the chapters, to recommend what to read next, at the margin of what they know.
3. **Revisiting notes.** `notes.html` displays a random reading note from `notes.js`, with the book and author.

## Logging a book

When the user tells you about a book they have read, add it to `books.yml`, or update its entry. The fields are described at the top of that file.

- Check the title, author and year of first publication, and look them up if unsure. For a translation, give the translator and the year of the translation they read.
- Add new books at the end, since the file is in the order they were read.
- Give it `topics`: places (countries, then regions), periods (centuries or named eras) and themes. Reuse topics already in the file before making new ones. Give its `form` too, such as travel memoir or narrative history.
- Fill in `read:` from what they said. Keep their words, fixing only typos, and don't add opinions they didn't give. If `status`, `difficulty` or `engagement` isn't clear, make your best guess and tell them which fields you guessed.
- Whenever they describe what they've read, extract their questions and anything they say they want to understand better. Append these in their own words to that book's `read.questions` in `books.yml`, creating the section if needed. Keep the questions even if you answer them in chat.
- If the book was recommended in `recommendations.md`, note there how it went.
- Update `reading-patterns.md`: add, revise or remove the patterns the new book supports or contradicts, naming the books each one rests on. Keep it short. Do the same when they correct an entry.
- While they are reading a book, they may tell you what they are learning as they go. Log it with `status: reading` the first time, and add each new note to `learned` (or `questions` or `thoughts`) in their words. Fill in `when` once they finish or stop.
- Whenever you log or correct something the user learned, including mid-book updates, update `notes.js` in the same commit. Follow the reading notes instructions below.
- Run `make` to check that the book still builds.
- Commit and push to `main` without asking, so the record is the same on every computer.

## Reading notes

- Keep the full record in `books.yml`. In `notes.js`, include only specific things the user learned from a book and wants to remember. Look for these in `read.learned` and also within thoughts and questions. Leave out book reviews, reading experiences, vague summaries and open questions. Skip books with no concrete takeaways. Use statements the user can reread, never quizzes or question-and-answer pairs.
- Start with the user's exact words. Keep the phrasing, asides, uncertainty and style. Don't polish, imitate their voice or invent details. Cut unrelated parts and add only the minimum context needed for the note to make sense on its own.
- Fact-check against reliable sources on the web. Change only what's necessary for accuracy, qualify uncertain claims and keep direct URLs in the note's `sources` array. Leave out claims you can't substantiate. Don't turn research into extra notes.
- Group notes under the book's key from `books.yml`, with the title and all authors in reading order. Give each note a unique, stable `id` and plain `text`. When the user asks to edit a displayed note, revise that entry in place and preserve the original log unless they ask to correct it too. Keep earlier edits when adding notes.
- Check the file with `node --check notes.js` and verify that IDs are unique and attributions match `books.yml`.

## Recommending books

Use the `recommend-books` skill. Recommend only books worth reading in full right now. Suggest individual chapters only if the user explicitly asks for them.

## The Argentina trip

`argentina_trip/` is for the user's trip to Argentina. They are in Buenos Aires from 25 November 2026 until they fly out on 28 December, apart from a trip to Mendoza from 10 to 13 December. `suggestions.md` lists the places in the city you have suggested, tied to their books, with the best times to go. `plan.md` fits them into the days they have left, around their work. `diary.md` records where they have been.

- When they tell you about a place they visited, add it to `diary.md` under the date of the visit, keeping the days in order. Use their words, fixing only typos. Tick it off in `plan.md` if it's there. Then commit and push to `main` without asking.
- Before suggesting places, read the diary, and don't suggest places they have already been.
- When they ask what to do today, start from that day in `plan.md`. Check that the places are open that day and that the weather suits them, then recommend from the plan. When plans change, or they miss something, move it to a free slot in `plan.md`.
- They travel with Rihab, whose tastes differ from theirs: she liked the cheese-heavy Paraguayan food that they didn't. Don't rule a place out on their tastes alone. When suggesting a place, say what they are likely to like there and what Rihab is likely to like.
- `suggestions.md` has a section for things Rihab wants. Add her wishes there, unless they already appear elsewhere in the file.

## Git

Commit straight to `main` and push `main`, unless told otherwise. Do this when asked, after logging a book, and after adding to the trip diary.
