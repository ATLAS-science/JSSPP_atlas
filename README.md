# JSSPP Authors Atlas

**Open the atlas: https://atlas-science.github.io/JSSPP_atlas/**

A map of the people of **JSSPP, the Workshop on Job Scheduling Strategies for Parallel Processing**: a workshop on the timetable of supercomputers: hundreds of users send jobs, and a program decides which job runs when and on which processors.

- Every circle is a person who took part in JSSPP.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at JSSPP.
Type a name or a word of a title in the search box.

## Where it was held

JSSPP has its own organizers. It meets most years with IPDPS (until 1997 the symposium was called IPPS); in 2001, 2004 and 2006 it met with SIGMETRICS, in 2002 and 2003 with HPDC, in 2005 and 2007 with ICS.

| Host | Conference | Years in this atlas |
|---|---|---|
| IPDPS (IPPS) | The IEEE International Parallel and Distributed Processing Symposium | 1995, 1996, 1997, 1998, 1999, 2000, 2009, 2010, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2020, 2021, 2022, 2023, 2024, 2025 |
| SIGMETRICS | The ACM International Conference on Measurement and Modeling of Computer Systems | 2001, 2004, 2006 |
| HPDC | The International ACM Symposium on High-Performance Parallel and Distributed Computing | 2002, 2003 |
| ICS | The ACM International Conference on Supercomputing | 2005, 2007 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/jsspp/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the papers of 2026, and the talks without a paper.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
