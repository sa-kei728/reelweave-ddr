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

1. Find the start and the end of songs in a long recording.
2. Give the arrows and the judgments as areas to keep visible.
3. Give the readings of terms and song titles.

## Not in scope

- Processing that other subjects can use too. That goes into the shared features.
- Putting recordings, music, or images of games into the repository.

## Decided

- The viewers are people who do not play DDR ([D-2 of reelweave-research](https://github.com/sa-kei728/reelweave-research/blob/main/docs/decisions/D-2.md), in Japanese).
- A song may be cut in the middle (the same decision).

## Not decided yet

| To decide | How to decide it |
|---|---|
| The order of the weights of events | The order in the [plan](https://github.com/sa-kei728/reelweave-research/blob/main/plans/ddr.md) (in Japanese) is a guess, so it is tested with the sample made by hand |

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The rights to the names DanceDanceRevolution and BEMANI, and to their games, music, and images, belong to their respective owners, such as Konami Digital Entertainment. Recordings, music, and images of games are not put into this repository.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
