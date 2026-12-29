# Terms of DDR

[日本語](ja/terms.md)

The words for the script and the voice. The list helps to avoid wrong terms and forced rewording in videos for people who do not play DDR. The videos are in Japanese, so the terms stay in Japanese here.

- **Covers:** DanceDanceRevolution WORLD, looked up on 2026-12-30.
- **How the sources were read:** the pages of the official site and of the fan wiki were not opened. Only what search results showed of them was read, because the terms of the official site forbid automatic tools, and the wiki refused automatic reading. A person should check the important parts on the pages before anything is published.
- **Guesses:** everything in the column "For non-players" is a guess. It was not tested with people who do not play.

## Terms

"For non-players" is what goes into the "kind" of [the terms and readings in reelweave-core](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) (in Japanese). The marks of the sources are explained under [Sources](#sources).

| Written | Read | Short explanation | For non-players | Source |
|---|---|---|---|---|
| ゲージ (in full ダンスゲージ) | ゲージ | How much is left to keep the song going. The song is cleared when some is left at the end | Understood as it is | O1 |
| 矢印 | やじるし | The arrows that rise from the bottom of the screen and say where to step | Understood as it is | O1 |
| ステップゾーン | ステップゾーン | The place at the top of the screen that the arrows reach | Do not use it. Show it in the picture | O1 |
| パネル | パネル | The places with arrows under the feet | Understood when the feet are in the picture | O1 |
| クリア (CLEAR on the screen) | クリア | Finishing the song with some gauge left | Understood as it is | O1 |
| 失敗 (FAILED on the screen) | しっぱい | The end because the gauge ran out | Understood as 失敗 | O1 |
| MARVELOUS | マーベラス | The best judgment | Needs an explanation | O1 |
| PERFECT | パーフェクト | The second best judgment, not the best | Easily misunderstood. Needs an explanation | O1 |
| ミス (MISS on the screen) | ミス | The judgment for an arrow that was not stepped on | Understood as it is | O1 |
| コンボ | コンボ | The count that goes on until a miss breaks it | Many understand it. If in doubt, add ミスなしで続けて | O1 |
| フレアゲージ | フレアゲージ | A gauge that only goes down and never recovers. Ten levels, I to IX and EX | Needs an explanation: 回復しないゲージ | O2 |
| フレアランク | フレアランク | The rank for a clear with a flare gauge | Needs an explanation: 10段階のランク | O2, O3 |
| FLARE EX | フレア イーエックス (guess) | The highest level. Even PERFECT lowers the gauge | Needs an explanation | O2 |
| FLARE IX | フレア ナイン (guess) | The second highest level. GREAT or worse lowers the gauge | Needs an explanation | O2 |
| FLOATING FLARE | フローティング フレア | A setting that starts at FLARE EX and switches to a lower level each time the gauge runs out | Do not use the name. Explain only how it works | O2 |

These are words among players. They are not official, so the script does not use them.

| Written | Read | Meaning | Source |
|---|---|---|---|
| 閉店 | へいてん | The gauge runs out, and the play ends in the middle of the song | F2 |
| 完走 | かんそう | Reaching the end of the song with some gauge left | F2 |

## How the game works

| Checked | Result | Source |
|---|---|---|
| Does PERFECT lower the gauge at FLARE EX? | Yes. Only MARVELOUS does not | O2 |
| Does the level drop by one when the gauge runs out? | Only with FLOATING FLARE. It drops as far as FLARE I, and the level at the end is the result | O2 |
| Does the gauge come back after a drop? | It is wrong to say that it recovers. It switches to the gauge of the lower level. No source says that it is full again | O2, F1 |
| How much is left after the switch? | It seems that the gauges of all levels go down at the same time from the start. This is a guess from the explanation that it switches to a level that still has some left | F1 |
| Is FLARE IX the second highest? | Yes. Only FLARE EX is higher | O2 |
| How much does one miss cost? | 30% at FLARE IX and EX. No official explanation was found, so the video does not say the number | F2 |
| Is the combo the number of steps? | Not confirmed. It is not clear whether WORLD counts a step with both feet as one or as two | None |

## Wording to avoid

| Avoid | Use | Reason |
|---|---|---|
| 命, ライフ | ゲージ | It felt wrong in the sample. The official word is ゲージ |
| 床を踏む | パネルを踏む | Players step on panels with arrows, not on the floor |
| 最高ランク設定 | いちばん厳しい設定 | The setting chooses a kind of gauge. The rank is the result |
| ランク (alone) | フレアランク, or 10段階のランク | It does not say which rank |
| ゲージが戻る, 回復する | 下のランクのゲージに切り替わる | A flare gauge does not recover |
| 約700回踏んだ (from the combo) | 約700コンボ | It is not confirmed that the combo equals the number of steps |
| Perfect | PERFECT | It is officially written in capitals |

## Suggestions for the script of the sample

These are suggestions for lines of [the script of the sample](https://github.com/sa-kei728/reelweave/issues/4) (in Japanese). The script decides. The lines that are not here are correct as they are.

| Line now | Suggestion |
|---|---|
| 画面の矢印のとおりに、床を踏むゲーム。 | 画面の矢印に合わせて、足元のパネルを踏むゲーム。 |
| 「Perfect」と出てもゲージが減る、最高ランク設定。 | 「PERFECT」でもゲージが減る、いちばん厳しい設定。 |
| ほぼ空のまま、踏みつづける。 | ほとんど残っていない。それでも、踏みつづける。 (this also avoids the misreading of 空) |
| 尽きた。ランクが1段、落ちる。ゲージは戻る。でも次に尽きたら、また1段、落ちる。 | ゲージが、なくなった。ランクが1つ下がって、下のランクのゲージに切り替わる。なくなれば、また1つ下がる。 |
| 約700回、踏んで、ミスは、まだゼロ。 | 約700コンボ。ミスは、まだゼロ。 |
| 踏み切った。ゲージは、残り24%。上から2番目のランクでクリア。 | 踏み切った。ゲージは、残り24%。10段階の上から2番目、FLARE IXでクリア。 |

尽きる and 踏み切る are not official words, but they are correct in ordinary Japanese, so the script may use them.

## Sources

Official sources come first. Fan sites are used only for the words among players, and for what was not found officially.

| Mark | Source |
|---|---|
| O1 | [Official: how to play](https://p.eagate.573.jp/game/ddr/ddrworld/howto/how_basic.html) (in Japanese) |
| O2 | [Official: list of options](https://p.eagate.573.jp/game/ddr/ddrworld/howto/option_list.html) (in Japanese) |
| O3 | [Official: explanation of the flare skill](https://p.eagate.573.jp/game/ddr/ddrworld/teaser/info/info03.html) (in Japanese) |
| F1 | [Fan wiki: glossary of the DDR SP wiki](https://w.atwiki.jp/asigami/pages/31.html) (in Japanese) |
| F2 | A summary in search results about fan sites. The page behind it could not be identified |
