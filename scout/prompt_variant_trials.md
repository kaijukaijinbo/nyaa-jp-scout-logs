# Prompt variant trials

- Model: `gemma4:12b`
- Digest (from /api/tags): `6114515d63c17436a7c0417d82820ac65ad643e2806c5a3c89cb62846436ed0b`
- Options: temperature 0, seed 42, structured output through `format`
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
| 1 | [ToonsHub] Romelia War Chronicle S01E12 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 1.0 | ['Japanese'] | 199/588 | 167.1 | - |
| 2 | [ToonsHub] Romelia War Chronicle S01E11 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 1.0 | ['Japanese'] | 199/598 | 40.4 | - |
| 3 | [AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV | False | 0.9 | [] | 201/524 | 37.5 | - |
| 4 | [7³ACG​] Sousou no Frieren 葬送のフリーレン 2nd Season [BDRip 1080p x265 OPUS] | False | 1.0 | [] | 194/612 | 40.4 | - |
| 5 | Frieren Beyond Journeys End S02E10 1080p AMZN WEB-DL DDP2.0 H 264-VARYG (Frieren: Beyond Journey’s End) | False | 0.8 | [] | 203/495 | 35.2 | - |
| 6 | [New-raws] Sousou no Frieren S2 - 01-10 [1080p] [AMZN].mkv | False | 0.9 | [] | 189/538 | 41.4 | - |
| 7 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1280x720 x265 10bit AAC) | False | 0.95 | [] | 191/459 | 33.6 | - |
| 8 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1920x1080 x265 10bit FLAC) | False | 0.95 | [] | 193/608 | 46.2 | - |

Reasoning:
1. The title explicitly includes the tag '(Japanese Sub)', which directly indicates the presence of Japanese-language subtitles.
2. The title explicitly includes the tag 'Japanese Sub', which directly indicates the presence of Japanese-language subtitles.
3. The tag '[AI-Raws]' indicates that this is a raw release, which typically means the file contains no subtitles.
4. The title contains only the series name, season, and technical specifications (BDRip, resolution, codec) without any mention of subtitle tracks.
5. The title indicates an AMZN WEB-DL source, which may contain Japanese closed captions, but there is no explicit mention of Japanese subtitles.
6. The tag '[New-raws]' explicitly indicates that the release is a raw source, which typically means it does not contain any subtitles.
7. The tag '[Shiniori-Raws]' explicitly indicates that this is a raw release, which typically means it contains no subtitles.
8. The 'Raws' tag in the title indicates that the release is provided without any subtitles.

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
| 1 | [ToonsHub] Romelia War Chronicle S01E12 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.99 | ['ja'] | 605/280 | 20.5 | - |
| 2 | [ToonsHub] Romelia War Chronicle S01E11 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.98 | ['ja'] | 605/333 | 23.3 | - |
| 3 | [AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV | False | 0.95 | [] | 607/340 | 26.8 | - |
| 4 | [7³ACG​] Sousou no Frieren 葬送のフリーレン 2nd Season [BDRip 1080p x265 OPUS] | False | 0.95 | [] | 600/408 | 30.1 | - |
| 5 | Frieren Beyond Journeys End S02E10 1080p AMZN WEB-DL DDP2.0 H 264-VARYG (Frieren: Beyond Journey’s End) | False | 0.85 | [] | 609/596 | 46.8 | - |
| 6 | [New-raws] Sousou no Frieren S2 - 01-10 [1080p] [AMZN].mkv | False | 0.9 | [] | 595/474 | 37.8 | - |
| 7 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1280x720 x265 10bit AAC) | False | 0.9 | [] | 597/388 | 29.1 | - |
| 8 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1920x1080 x265 10bit FLAC) | False | 0.9 | [] | 599/430 | 35.8 | - |

Reasoning:
1. The title explicitly includes 'Japanese Sub' in the description.
2. The title explicitly includes 'Japanese Sub' in the description.
3. The 'Raws' tag indicates that the file contains no subtitles.
4. The title contains the Japanese name of the show but does not indicate any subtitle tracks.
5. No subtitle information is explicitly provided in the title; the AMZN source is considered weak evidence for potential closed captions.
6. The 'New-raws' tag indicates a raw file without subtitles.
7. The 'Raws' tag indicates the source material without added subtitles.
8. The 'Raws' tag indicates a release without subtitles.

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
| 1 | [ToonsHub] Romelia War Chronicle S01E12 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.99 | ['ja'] | 610/298 | 27.8 | - |
| 2 | [ToonsHub] Romelia War Chronicle S01E11 1080p NF WEB-DL AAC2.0 H.264 (Romelia Senki, Japanese Sub) | True | 0.99 | ['ja'] | 610/298 | 21.8 | - |
| 3 | [AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV | False | 0.95 | [] | 612/302 | 22.9 | - |
| 4 | [7³ACG​] Sousou no Frieren 葬送のフリーレン 2nd Season [BDRip 1080p x265 OPUS] | False | 0.85 | [] | 605/410 | 31.9 | - |
| 5 | Frieren Beyond Journeys End S02E10 1080p AMZN WEB-DL DDP2.0 H 264-VARYG (Frieren: Beyond Journey’s End) | False | 0.85 | [] | 614/357 | 27.0 | - |
| 6 | [New-raws] Sousou no Frieren S2 - 01-10 [1080p] [AMZN].mkv | False | 0.95 | [] | 600/313 | 23.7 | - |
| 7 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1280x720 x265 10bit AAC) | False | 0.95 | [] | 602/279 | 23.7 | - |
| 8 | [Shiniori-Raws] Sousou no Frieren S2 (BD 1920x1080 x265 10bit FLAC) | False | 0.95 | [] | 604/313 | 26.3 | - |

Reasoning:
1. The title explicitly includes 'Japanese Sub' in the description.
2. The title explicitly includes 'Japanese Sub' in the description.
3. The 'Raws' tag indicates that the file contains no subtitles.
4. The title contains the Japanese name of the show, but there is no indication of any subtitle tracks.
5. The title does not specify any subtitle languages; while AMZN sources may contain closed captions, it is not explicitly indicated.
6. The 'New-raws' tag indicates that the file is a raw source without any subtitles.
7. The 'Raws' tag indicates that the release contains the original footage without any subtitles.
8. The 'Raws' tag indicates that the file is a raw source without added subtitles.

## Observations

- zero_shot: 8/8 schema-valid, 2 said yes, mean 55.2 s per title; said yes to 2/2 titles carrying an explicit Japanese-subtitle tag
- few_shot: 8/8 schema-valid, 2 said yes, mean 31.3 s per title; said yes to 2/2 titles carrying an explicit Japanese-subtitle tag
- few_shot_reasoning_first: 8/8 schema-valid, 2 said yes, mean 25.7 s per title; said yes to 2/2 titles carrying an explicit Japanese-subtitle tag
- Titles where the variants disagree (row numbers): none
