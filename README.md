# reelweave-ddr

[日本語](README.ja.md)

The part for DDR. It gives the shared features the knowledge that belongs to videos of DanceDanceRevolution.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** our own
- **Use on its own:** to work with recordings of DDR or other music games.

## Data passed on

- **Takes:** the list of footage, and signals
- **Gives:** sections of songs, beats, weights of events, readings of terms and song titles, areas to keep visible, and rules for cuts

## Required (rough draft)

1. Find the start and the end of songs in a long recording.
2. Give the arrows and the judgments as areas to keep visible.
3. Give the readings of terms and song titles.

## Not in scope

- Processing that other subjects can use too. That goes into the shared features.
- Putting recordings, music, or images of games into the repository.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The order of the weights of events | The research "Audience of DDR videos". Information on BEMANI is used too |
| Whether a song may be cut in the middle | The owner of the repository decides |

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
