# Imperialism II Newspaper Patcher

<img width="388" height="519" alt="image" src="https://github.com/user-attachments/assets/699ef228-f311-417e-a137-f0888ed5c7e5" />

This release adds rotating static newspaper filler articles to the normal Imperialism II end-of-turn summary.

News articles are matched to general time period like they were in Imperialism 1.

## Included

- `imp2_news_patcher.py` — one standalone Python 3 file; standard library only
- `news-articles.txt` — regular, era-neutral filler
- `news-articles-1500s.md` — 1500s filler
- `news-articles-1600s.md` — 1600s filler
- `news-articles-1700s.md` — 1700s filler

The original game executable is not included.

## Supported executables

- Imperialism II v1.0.2: `imperialism_II.exe`
- Imperialism II GOG v1.0.3: `Imperialism II.exe`

Detection is strict by executable size and PE timestamp. Unknown builds and already-patched executables are refused.

## Usage

Put the standalone script, all four article files, and the clean original executable in one directory.

```text
note py or python or python3 depends on your install
also may need "Imperialism II.exe" if there are spaces
there is a hard coded limit of 15 news items so 4-8 filler articles is recommended

ex py imp2_news_patcher.py --exe ImperialismII.exe --out ImperialismII.news.exe --filler-per-turn 8

python3 imp2_news_patcher.py --exe imperialism_II.exe --out imperialism_II.news.exe
python3 imp2_news_patcher.py --exe "Imperialism II.exe" --out "Imperialism II.news.exe"
```

The original executable remains unchanged because the output path is separate.

Check a clean or patched executable without modifying it:

```text
python3 imp2_news_patcher.py --exe imperialism_II.exe --check
python3 imp2_news_patcher.py --exe imperialism_II.news.exe --check
```

Add up to eight filler items per automatic summary:

```text
python3 imp2_news_patcher.py --exe imperialism_II.exe --out imperialism_II.news.exe --filler-per-turn 2
```

Custom placeholder defaults can be supplied with `--subst`:

```text
python3 imp2_news_patcher.py --exe imperialism_II.exe --out imperialism_II.news.exe --subst "1=France,2=England,3=the colonies"
```

## Selection behavior

The patch preserves the game's automatic end-of-turn summary gate. It injects filler before the native list-count test, then replays the native count call, so the summary opens automatically when the game normally has summary items.

Filler selection is random rather than linear, following the traced picker shape:

- two CRT-style `rand()` draws are reduced modulo the eligible pool size;
- the smaller draw is selected;
- a per-pool `u16` used-stamp array prevents repeats until that pool is exhausted;
- four consecutive used-candidate rejections abandon that filler slot instead of repeating a story;
- the stamp generation then resets the pool for later coverage.

The injected records are external `TTurnSummaryItem`s, so the patch stores its
used stamps in the `.news` payload rather than modifying the game's native
`TNewsMgr` arrays. This gives no-repeat behavior for the active patched
campaign, but it is not a byte-for-byte clone of the native per-country stamp
storage.

The injected pools follow the Imperialism II century buckets used by this article set:

```text
turns 0-49    -> regular + 1500s
turns 50-99   -> regular + 1600s
turns 100-199 -> regular + 1700s
turns 200+    -> regular only
```

The regular pool is included in every eligible bucket. Event articles and runtime statistic articles are excluded from static filler because they require live game substitutions. They remain separate from the filler path.

Manually opening the summary uses a different native list/window lifecycle in these builds and can rebuild or discard the injected item. The supported path is the automatic end-of-turn summary.

Default substitutions for remaining placeholders are:

```text
[1] this country
[2] another country
[3] the colonies
```

## Requirements

- Python 3.9 or newer
- a clean supported original executable
- Windows or a compatible Windows runtime for testing the patched game

The patcher itself uses only Python's standard library.
