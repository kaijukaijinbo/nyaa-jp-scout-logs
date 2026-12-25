# Prompt variant trials, thinking OFF

- Model: `gemma4:12b`
- Digest (from /api/tags): `6114515d63c17436a7c0417d82820ac65ad643e2806c5a3c89cb62846436ed0b`
- Options: temperature 0, seed 42, think false, structured output through `format`
- Titles tested: 8, all taken from `nyaa_titles_sample.jsonl`

No title here has a verified label, so these results compare behavior, not accuracy.

## zero_shot

Schema field order: has_japanese_subtitles, confidence, detected_languages, reasoning

Full prompt:

```text
[system] You classify anime torrent release titles from nyaa.si. Decide whether the release includes Japanese subtitles (Japanese-language subtitle text), judging only from the title. Japanese audio, or a show title written in Japanese, does not by itself mean Japanese subtitles. 'English-translated' or 'Multi-Sub' alone does not prove them. Raws from web sources such as NF, AMZN, DSNP or CR sometimes carry Japanese closed captions; treat that as weak evidence. Reply in JSON with has_japanese_subtitles (boolean), confidence (0.0 to 1.0), detected_languages (subtitle languages the title indicates) and reasoning (one or two sentences).
[user] Title: <title>
```

| # | title | JP subs | confidence | languages | tokens in/out | s | problem |
|---|---|---|---|---|---|---|---|
| 1 | [ToonsHub] Romelia War Chronicle S01E12 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 1.0 | ['Japanese'] | 201/72 | 28.7 | - |
| 2 | [ToonsHub] Romelia War Chronicle S01E11 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 1.0 | ['Japanese'] | 201/72 | 5.2 | - |
| 3 | [AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV | True | 0.9 | ['Japanese'] | 203/84 | 6.5 | - |
| 4 | [7³ACG​] Sousou no Frieren 葬送のフリーレン 2nd Season [BDRip 1080p x265 OPUS] | False | 1.0 | [] | 196/80 | 6.9 | - |
| 5 | Frieren Beyond Journeys End S02E10 1080p AMZN WEB-DL DDP2.0 H 264-VARYG (Frieren: Beyond Journey’s End) | False | 1.0 | [] | 205/65 | 5.7 | - |
| 6 | [New-raws] Sousou no Frieren S2 - 01-10 [1080p] [AMZN].mkv | False | 0.9 | [] | 191/88 | 6.4 | - |
| 7 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1280x720 x265 10bit AAC) | False | 1.0 | [] | 193/59 | 4.2 | - |
| 8 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1920x1080 x265 10bit FLAC) | False | 1.0 | [] | 195/59 | 4.4 | - |

Reasoning:
1. The title explicitly includes '(Japanese Sub)' at the end, which directly indicates the presence of Japanese-language subtitles.
2. The title explicitly includes '(Japanese Sub)' at the end, which directly indicates the presence of Japanese-language subtitles.
3. The tag '[AI-Raws]' combined with the inclusion of Japanese characters in the title often indicates a raw file that includes Japanese closed captions (CC) from the source.
4. The title indicates a BDRip release of the anime but provides no information regarding subtitle tracks. The presence of Japanese text in the title refers to the show's name, not subtitle availability.
5. The title indicates a standard AMZN WEB-DL release without any mention of multi-language subtitles or specific subtitle tracks.
6. The title indicates a 'New-raw' release from Amazon (AMZN), which typically contains the original Japanese audio and video without any hardcoded subtitles. While some raw files may have closed captions, they are not standard Japanese subtitles.
7. The title specifies 'Raws', which indicates the original source material without any added subtitles.
8. The title specifies 'Raws', which indicates the original source material without any added subtitles.

## few_shot

Schema field order: has_japanese_subtitles, confidence, detected_languages, reasoning

Full prompt:

```text
[system] You classify anime torrent release titles from nyaa.si. Decide whether the release includes Japanese subtitles (Japanese-language subtitle text), judging only from the title. Japanese audio, or a show title written in Japanese, does not by itself mean Japanese subtitles. 'English-translated' or 'Multi-Sub' alone does not prove them. Raws from web sources such as NF, AMZN, DSNP or CR sometimes carry Japanese closed captions; treat that as weak evidence. Reply in JSON with has_japanese_subtitles (boolean), confidence (0.0 to 1.0), detected_languages (subtitle languages the title indicates) and reasoning (one or two sentences).
[user] Title: [RawBox] Hoshizora Diary - 03 [WEB-DL 1080p AVC AAC] [JPN Sub]
[assistant] {"has_japanese_subtitles": true, "confidence": 0.97, "detected_languages": ["ja"], "reasoning": "The title explicitly tags a Japanese subtitle."}
[user] Title: [FanGroup] Hoshizora Diary - 03 (1080p) [English Subbed]
[assistant] {"has_japanese_subtitles": false, "confidence": 0.93, "detected_languages": ["en"], "reasoning": "Only English subtitles are indicated."}
[user] Title: 星空日記 第03話 (BDRip 1920x1080 HEVC FLAC)
[assistant] {"has_japanese_subtitles": false, "confidence": 0.75, "detected_languages": [], "reasoning": "Japanese characters name the show, but no subtitle track is mentioned."}
[user] Title: Hoshizora Diary S01 1080p NF WEB-DL DDP2.0 H.264 (Multi-Subs)
[assistant] {"has_japanese_subtitles": false, "confidence": 0.45, "detected_languages": [], "reasoning": "Multi-Subs does not name the languages, so Japanese is possible but not shown."}
[user] Title: Hoshizora Diary - 04 [1080p][日本語字幕]
[assistant] {"has_japanese_subtitles": true, "confidence": 0.98, "detected_languages": ["ja"], "reasoning": "The tag says Japanese subtitles in Japanese."}
[user] Title: <title>
```

| # | title | JP subs | confidence | languages | tokens in/out | s | problem |
|---|---|---|---|---|---|---|---|
| 1 | [ToonsHub] Romelia War Chronicle S01E12 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.98 | ['ja'] | 607/46 | 4.0 | - |
| 2 | [ToonsHub] Romelia War Chronicle S01E11 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.98 | ['ja'] | 607/46 | 3.9 | - |
| 3 | [AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV | False | 0.85 | [] | 609/60 | 5.6 | - |
| 4 | [7³ACG​] Sousou no Frieren 葬送のフリーレン 2nd Season [BDRip 1080p x265 OPUS] | False | 0.85 | [] | 602/49 | 4.1 | - |
| 5 | Frieren Beyond Journeys End S02E10 1080p AMZN WEB-DL DDP2.0 H 264-VARYG (Frieren: Beyond Journey’s End) | False | 0.95 | [] | 611/48 | 4.2 | - |
| 6 | [New-raws] Sousou no Frieren S2 - 01-10 [1080p] [AMZN].mkv | False | 0.85 | [] | 597/57 | 4.6 | - |
| 7 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1280x720 x265 10bit AAC) | False | 0.9 | [] | 599/49 | 5.2 | - |
| 8 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1920x1080 x265 10bit FLAC) | False | 0.9 | [] | 601/53 | 4.8 | - |

Reasoning:
1. The title explicitly includes 'Japanese Sub' in the description.
2. The title explicitly includes 'Japanese Sub' in the description.
3. The title indicates 'AI-Raws' and provides titles in Japanese, English, and Chinese, but does not specify any subtitle tracks.
4. The title contains Japanese characters for the show name, but no subtitle tracks are specified.
5. The title provides technical specs and source information but does not indicate any subtitle tracks.
6. The title indicates a raw source from Amazon; while it may contain closed captions, there is no explicit mention of Japanese subtitles.
7. The title indicates 'Raws', which typically means no subtitles or only original closed captions.
8. The title is labeled as 'Raws', which typically implies no hardcoded subtitles or only original source captions.

## few_shot_reasoning_first

Schema field order: reasoning, has_japanese_subtitles, confidence, detected_languages

Full prompt:

```text
[system] You classify anime torrent release titles from nyaa.si. Decide whether the release includes Japanese subtitles (Japanese-language subtitle text), judging only from the title. Japanese audio, or a show title written in Japanese, does not by itself mean Japanese subtitles. 'English-translated' or 'Multi-Sub' alone does not prove them. Raws from web sources such as NF, AMZN, DSNP or CR sometimes carry Japanese closed captions; treat that as weak evidence. Reply in JSON with has_japanese_subtitles (boolean), confidence (0.0 to 1.0), detected_languages (subtitle languages the title indicates) and reasoning (one or two sentences). Write the reasoning first, then decide.
[user] Title: [RawBox] Hoshizora Diary - 03 [WEB-DL 1080p AVC AAC] [JPN Sub]
[assistant] {"reasoning": "The title explicitly tags a Japanese subtitle.", "has_japanese_subtitles": true, "confidence": 0.97, "detected_languages": ["ja"]}
[user] Title: [FanGroup] Hoshizora Diary - 03 (1080p) [English Subbed]
[assistant] {"reasoning": "Only English subtitles are indicated.", "has_japanese_subtitles": false, "confidence": 0.93, "detected_languages": ["en"]}
[user] Title: 星空日記 第03話 (BDRip 1920x1080 HEVC FLAC)
[assistant] {"reasoning": "Japanese characters name the show, but no subtitle track is mentioned.", "has_japanese_subtitles": false, "confidence": 0.75, "detected_languages": []}
[user] Title: Hoshizora Diary S01 1080p NF WEB-DL DDP2.0 H.264 (Multi-Subs)
[assistant] {"reasoning": "Multi-Subs does not name the languages, so Japanese is possible but not shown.", "has_japanese_subtitles": false, "confidence": 0.45, "detected_languages": []}
[user] Title: Hoshizora Diary - 04 [1080p][日本語字幕]
[assistant] {"reasoning": "The tag says Japanese subtitles in Japanese.", "has_japanese_subtitles": true, "confidence": 0.98, "detected_languages": ["ja"]}
[user] Title: <title>
```

| # | title | JP subs | confidence | languages | tokens in/out | s | problem |
|---|---|---|---|---|---|---|---|
| 1 | [ToonsHub] Romelia War Chronicle S01E12 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.98 | ['ja'] | 612/45 | 4.2 | - |
| 2 | [ToonsHub] Romelia War Chronicle S01E11 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.98 | ['ja'] | 612/45 | 4.1 | - |
| 3 | [AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV | False | 0.85 | [] | 614/55 | 6.2 | - |
| 4 | [7³ACG​] Sousou no Frieren 葬送のフリーレン 2nd Season [BDRip 1080p x265 OPUS] | False | 0.85 | [] | 607/52 | 4.9 | - |
| 5 | Frieren Beyond Journeys End S02E10 1080p AMZN WEB-DL DDP2.0 H 264-VARYG (Frieren: Beyond Journey’s End) | False | 0.9 | [] | 616/47 | 5.2 | - |
| 6 | [New-raws] Sousou no Frieren S2 - 01-10 [1080p] [AMZN].mkv | False | 0.9 | [] | 602/52 | 4.7 | - |
| 7 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1280x720 x265 10bit AAC) | False | 0.85 | [] | 604/56 | 4.9 | - |
| 8 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1920x1080 x265 10bit FLAC) | False | 0.85 | [] | 606/56 | 4.8 | - |

Reasoning:
1. The title explicitly includes 'Japanese Sub' in the tags.
2. The title explicitly includes 'Japanese Sub' in the tags.
3. The title indicates 'AI-Raws', which typically implies raw footage without subtitles or only with original closed captions.
4. The title contains Japanese characters for the show name, but there is no indication of a subtitle track.
5. The title contains no indication of any subtitle tracks, only source and technical information.
6. The title indicates a raw file from a streaming source (AMZN) without any mention of subtitle tracks.
7. The title is labeled as 'Raws', which typically implies no subtitles or only the original source's closed captions.
8. The title is labeled as 'Raws', which typically implies no subtitles or only the original source's closed captions.

## Observations

- zero_shot: 8/8 schema-valid, 3 said yes, mean 8.5 s per title; said yes to 2/2 titles carrying an explicit Japanese-subtitle tag
- few_shot: 8/8 schema-valid, 2 said yes, mean 4.6 s per title; said yes to 2/2 titles carrying an explicit Japanese-subtitle tag
- few_shot_reasoning_first: 8/8 schema-valid, 2 said yes, mean 4.9 s per title; said yes to 2/2 titles carrying an explicit Japanese-subtitle tag
- Titles where the variants disagree (row numbers): [3]
