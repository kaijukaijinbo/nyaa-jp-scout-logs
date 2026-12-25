# nyaa.si search page structure

Observed 2026-12-25T06:27:00Z from `nyaa_sample.html` (p=1) and `nyaa_sample_p2.html` (p=2), query `Frieren`, category `1_4`.

## Result table
- Selector: `table.torrent-list` (class attribute seen: `table table-bordered table-hover table-striped torrent-list`)
- Rows: `table.torrent-list > tbody > tr`, 75 on p=1, 75 on p=2
- Row classes on p=1: `danger` x1, `default` x74
- Cells per row: [8]

## Title
- `a[href^="/view/"]` without class `comments`; the `title` attribute holds the title.
- Attribute equals link text in 75 of 75 rows.
- Category: the `title` attribute of the row's category link; values seen: ['Anime - Raw']

One real row:

```html
<tr class="default">
				<td>
					<a href="/?c=1_4" title="Anime - Raw">
						<img src="/static/img/icons/nyaa/1_4.png" alt="Anime - Raw" class="category-icon">
					</a>
				</td>
				<td colspan="2">
					<a href="/view/2192311#comments" class="comments" title="1 comment">
						<i class="fa fa-comments-o"></i>1</a>
					<a href="/view/2192311" title="[AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV">[AI-Raws] 葬送のフリーレン / Frieren: Beyond Journey`s End / 葬送的芙莉莲 S1-S2 BDRip 1080p MKV</a>
				</td>
				<td class="text-center">
					<a href="/download/2192311.torrent"><i class="fa fa-fw fa-download"></i></a>
					<a href="magnet:?xt=urn:btih:26d677d7163e1441f8f60bf365e0ac8dbeedc237&amp;dn=%5BAI-Raws%5D%20%E8%91%AC%E9%80%81%E3%81%AE%E3%83%95%E3%83%AA%E3%83%BC%E3%83%AC%E3%83%B3%20%2F%20Frieren%3A%20Beyond%20Journey%60s%20End%20%2F%20%E8%91%AC%E9%80%81%E7%9A%84%E8%8A%99%E8%8E%89%E8%8E%B2%20S1-S2%20BDRip%201080p%20MKV&amp;tr=http%3A%2F%2Fnyaa.tracker.wf%3A7777%2Fannounce&amp;tr=udp%3A%2F%2Fopen.stealth.si%3A80%2Fannounce&amp;tr=udp%3A%2F%2Ftracker.opentrackr.org%3A1337%2Fannounce&amp;tr=udp%3A%2F%2Fexodus.desync.com%3A6969%2Fannounce&amp;tr=udp%3A%2F%2Ftracker.torrent.eu.org%3A451%2Fannounce"><i class="fa fa-fw fa-magnet"></i></a>
				</td>
				<td class="text-center">70.2 GiB</td>
				<td class="text-center" data-timestamp="1796097285">2026-12-01 03:54</td>

				<td class="text-center">7</td>
				<td class="text-center">1</td>
				<td class="text-center">248</td>
			</tr>
```

## Torrent and magnet links
- Torrent: `a[href^="/download/"]`, present in 75 of 75 rows
- Magnet: `a[href^="magnet:"]`, present in 75 of 75 rows

From the row above:

```html
<a href="/download/2192311.torrent">
<a href="magnet:?xt=urn:btih:26d677d7163e1441f8f60bf365e0ac8dbeedc237&amp;dn=%5BAI-Raws%5D%20%E8%91%AC%E9%80%81%E3%81%AE%E3%83%95%E3%83%AA%E3%83%BC%E3%83%AC%E3%83%B3%20%2F%20Frieren%3A%20Beyond%20Journey%60s%20End%20%2F%20%E8%91%AC%E9%80%81%E7%9A%84%E8%8A%99%E8%8E%89%E8%8E%B2%20S1-S2%20BDRip%201080p%20MKV&amp;tr=http%3A%2F%2Fnyaa.tracker.wf%3A7777%2Fannounce&amp;tr=udp%3A%2F%2Fopen.stealth.si%3A80%2Fannounce&amp;tr=udp%3A%2F%2Ftracker.opentrackr.org%3A1337%2Fannounce&amp;tr=udp%3A%2F%2Fexodus.desync.com%3A6969%2Fannounce&amp;tr=udp%3A%2F%2Ftracker.torrent.eu.org%3A451%2Fannounce">
```

## Pagination and total count
- Info line text: `Displaying results 1-75 out of 259 results. Please refine your search results if you can't find what you were looking for.`
- Parsed (first, last, total) p=1: (1, 75, 259)
- Parsed (first, last, total) p=2: (76, 150, 259)

Raw info block:

```html
<div class="pagination-page-info">Displaying results 1-75 out of 259 results.<br>
Please refine your search results if you can't find what you were looking for.</div>
```

Raw pager:

```html
<ul class="pagination"><li class="previous disabled unavailable"><a> &laquo; </a></li><li class="active"><a>1</a></li><li><a href="/?f=0&c=1_4&q=Frieren&p=2">2</a></li><li><a href="/?f=0&c=1_4&q=Frieren&p=3">3</a></li><li><a href="/?f=0&c=1_4&q=Frieren&p=4">4</a></li><li class="next"><a href="/?f=0&c=1_4&q=Frieren&p=2">&raquo;</a></li></ul>
```

## p=2 offset check
- View IDs on p=1: 75, on p=2: 75, shared: 0
- Result: p=2 returns a different set of results

## Listing without a search term
- `nyaa_sample_latest.html` (empty `q`): 75 rows, same table selectors, no info line, so no total count.
- The server sent this response gzip-compressed (18027 bytes, 115810 unpacked) although the request did not ask for it.
- Next page: `ul.pagination a[rel="next"]`. On search pages it is `ul.pagination li.next a`. The last page was not observed.
- Raw pager:

```html
<ul class="pagination">
    <li class="disabled"><a href="#">&laquo;</a></li>
        <li class="active"><a href="#">1 <span class="sr-only">(current)</span></a></li>
        <li><a href="/?f=0&amp;c=1_4&amp;q=&amp;p=2">2</a></li>
        <li><a href="/?f=0&amp;c=1_4&amp;q=&amp;p=3">3</a></li>
        <li><a href="/?f=0&amp;c=1_4&amp;q=&amp;p=4">4</a></li>
        <li><a href="/?f=0&amp;c=1_4&amp;q=&amp;p=5">5</a></li>
        <li><a href="/?f=0&amp;c=1_4&amp;q=&amp;p=6">6</a></li>

    <li><a rel="next" href="/?f=0&amp;c=1_4&amp;q=&amp;p=2">&raquo;</a></li>
</ul>
```

## HTTP behavior
- Request headers used: `User-Agent: nyaa_jp_scout/0.1 (personal research script)`, `Accept: text/html`, `Accept-Language: en-US,en;q=0.8`
- Delay between requests: 3.0 s. Faster rates were not tried.
- 403/429 responses seen: 0

| status | bytes | Retry-After | Server | URL |
|---|---|---|---|---|
| 200 | 114795 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=Frieren |
| 200 | 111903 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=Frieren&p=2 |
| 200 | 18027 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q= |
| 200 | 112557 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=NF |
| 200 | 114032 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=AMZN |
| 200 | 113818 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=DSNP |
| 200 | 119815 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=CR |
| 200 | 87247 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=JPN+sub |
| 200 | 38238 | - | ddos-guard | https://nyaa.si/?f=0&c=1_4&q=%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%AD%97%E5%B9%95 |
