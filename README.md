# reelweave-ddr

[日本語](README.ja.md)

The part for DDR. It gives the shared features the knowledge that belongs to videos of DanceDanceRevolution.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** our own
- **Use on its own:** to work with recordings of DDR or other music games.

## Data passed on

- **Takes:** the list of footage, and signals
- **Gives:** signals, terms and readings, areas to keep visible, and instructions for cuts

| Gives | What is in it |
|---|---|
| Signals | Sections of songs and beats, added as kinds of signals. The weight of an event is written into the "weight" of its signal |
| Terms and readings | How a term or a song title is written and read, its kind, and a short explanation |
| Areas to keep visible | The place on the screen, the section, and the reason |
| Instructions for cuts | Ranges that must not be cut, ranges that may be skipped, and the reason |

The names and the contents follow [the form of the data in reelweave-core](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) (in Japanese).

## Required (rough draft)

1. Find the start and the end of songs in a long recording. Reason: it narrows down where to look for scenes to show. It is not for showing whole songs.
2. Give the areas that subtitles and effects must not cover, with the reason. Reason: the shared features cannot know which parts of a DDR screen matter. The sample decides which areas these are.
3. Give how terms and song titles are written and read. Reason: the voice must not misread them.
4. Write into the kind of a term when people who do not play DDR would not understand it. Reason: the viewers do not play DDR. The script decides whether to avoid the term or to say it in other words.

## To test with the sample made by hand

These ideas from the [plan](https://github.com/sa-kei728/reelweave-research/blob/main/plans/ddr.md) (in Japanese) are still guesses. They do not become required until the sample has tested them.

| Guess | What to look at in the sample | What it decides |
|---|---|---|
| The scenes to show matter in this order: intense movement, the moment that decides success, recovering from a failure, scores and records | Which scenes were used and which were dropped, and what in the recording (screen, sound, movement of the body) led to them | The order of the weights of events, and the kinds of signals to add |
| Success stays open until the end, and the video ends right after it | Where in the recording the moment of success was set, and which cuts around it caused trouble | Whether the moment of success or failure becomes a signal, and whether it goes into the ranges that must not be cut |
| Subtitles do not cover the feet or the arrows | Where there was no room for subtitles, and what is lost when the arrows, the feet or the whole body, or the judgments are covered | What goes into the areas to keep visible |
| Terms are used in their correct form, and only those that are hard to understand are explained or avoided (changed after the sample) | The terms left in the script, the words that the voice misread, and whether people who do not play understood them | What goes into the list of terms |
| The number of steps in one second shows how hard it is | Whether it could be counted from the recording, and whether the viewers understood it | Whether the number of steps becomes a signal |
| A cut on the beat sounds natural (not in the plan, a guess of this repository) | Whether the cuts in the middle of a song sounded wrong | Whether giving the beats becomes required |

What the first sample (2026-12-30) showed:

- The original guess, that terms are not used at all, did not hold. Calling the gauge 命 (life) felt more wrong than the term, so it went back to ゲージ (gauge). Only the person who asked for the video has seen it, and nobody who does not play.
- The correct terms, their readings, and the wording to avoid are in [Terms of DDR](docs/terms.md).

## Not in scope

- Processing that other subjects can use too. That goes into the shared features.
- Putting recordings, music, or images of games into the repository.

## Decided

- The viewers are people who do not play DDR ([D-2 of reelweave-research](https://github.com/sa-kei728/reelweave-research/blob/main/docs/decisions/D-2.md), in Japanese).
- A song may be cut in the middle (the same decision).

## Not decided yet

| To decide | How to decide it |
|---|---|
| The order of the weights of events | [Test it with the sample made by hand](#to-test-with-the-sample-made-by-hand) |

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Terms of DDR](docs/terms.md)
- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The rights to the names DanceDanceRevolution and BEMANI, and to their games, music, and images, belong to their respective owners, such as Konami Digital Entertainment. Recordings, music, and images of games are not put into this repository.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
