# Commitments

SHA-256 fingerprints of sealed research snapshots. Each file will be published later;
anyone can then check it against the fingerprint recorded here.

| Date (UTC) | File | SHA-256 |
|---|---|---|
| 2026-12-18 | snapshot-2026-12-18.tar | `e534373c3d71142340d0db2ecc3df3782394761fc3763fdc2b6f4fb9579913f7` |
| 2026-12-18 | protocol-D1-2026-12-18.md | `cac302a85dd21d69d6499d9d7e596398bf24e5a3fe22ab3ad0c521d25d46f213` |
| 2026-12-18 | protocol-D2-2026-12-18.md | `8cc5a39a15e64411b8677bab08a705cb0c2b0383d1c672ce36f0989e21a5d33f` |
| 2026-12-18 | protocol-D2b-design-2026-12-18.md | `ed65d965f70b61f45e970a515c85b32240d8c70764b186c62e28b8eb715827cd` |
| 2026-12-18 | protocol-D2b-amend1-2026-12-18.md | `2b5a86f3ef32978621ff5e22fbeab20cf93a84c3c0718cc5beb3890cc8955926` |
| 2026-12-18 | protocol-D2b-sets-2026-12-18.md | `0bbcedd0ee5a93f24b8bbd0911c85f3a0b569a4f1294445b3b082119d2c99605` |
| 2026-12-18 | protocol-D4-2026-12-18.md | `0f8c45035cc4a413e0315ecc5b0280e0a0de26da3f4f6e1d458b80a4c26b6c6c` |
| 2026-12-18 | protocol-D3-2026-12-18.md | `f47a27944647e089573cd27ca627193cf9ae2eb05a1a453b574e549d8a790da5` |
| 2026-12-18 | glance-recall.txt | `67f3a22e5fbd9027cb2f88f24fa52c4387ee0768755bd47ca86e0c5ed92fce30` |
| 2026-12-18 | protocol-D5-2026-12-18.md | `a569d08e1a14b8f4c4544fbd4549ebb59e5720cc8cd213d1926d70a010276df7` |
| 2026-12-18 | protocol-D5b-design-2026-12-18.md | `46096713df382dfb4cd7c48373de05d01bf983e41e5abcdca2946f6b068caca1` |
| 2026-12-18 | protocol-D5b-sets-2026-12-18.md | `fe9154de8ad70a5dc57101bc4b5142a02a4fe050e31120d49aa0d959471c93ce` |
| 2026-12-18 | protocol-D6-2026-12-18.md | `57d6b5a2f8d13d0e3f9dbf09ae2ea148aebe5ec185a6e4dda050038470083bf5` |
| 2026-12-18 | protocol-PANEL-tops-2026-12-18.md | `8fc986fa0f53fec73512fc0bf036d3cc20b3c79ae543324c9ce7afb223456fd0` |
| 2026-12-20 | unread-clipping-1988-09 | `ddab098df2502241a7e2e917b979ce24e57492c28c600f7701b4d59b70e1eb6f` |
| 2026-12-20 | protocol-D7-2026-12-20.md | `7e60f6d78427e21a89ebf56bbf4f713fbe14730f719b1d042b660b14b58d43d9` |
| 2026-12-21 | protocol-D8-2026-12-21.md | `06c52f2bf0c49ad00a51229429be029ae3474ba3eea417c48d421284d8e87319` |
| 2026-12-21 | protocol-D9-design-2026-12-21.md | `5968538c5e945f4b9c4800005d594614493b76f8104e17de568f7e12bf5b9395` |
| 2026-12-21 | protocol-D9-places-2026-12-21.md | `ca586fe1cd96e9d1de633718e36e3a342757d00fc7deb45aa48e6f70debd5656` |
| 2026-12-21 | protocol-D9b-design-2026-12-21.md | `8acf13a7dda78175bb4abe56e15a24a97d55bc9d6784634d4429a51a498db9ca` |
| 2026-12-21 | protocol-D9b-places-2026-12-21.md | `fc24bb925c4b1abe07b4ced73281ee4c95fbdc4af7d9a21dc33d045943db9fcd` |
| 2026-12-21 | protocol-D9c-design-2026-12-21.md | `46fbf6566f06e12b58ff903e2dab051138855b9a27c5370c595e1271d092fe13` |
| 2026-12-21 | protocol-D10-2026-12-21.md | `aa6c908f91a8488e7c34a4b3f45862f85009000c40f7ef92d0c5e578945cdda4` |
| 2026-12-21 | protocol-D9d-2026-12-21.md | `e8aae2cc023dbd6fdb65688dc1b7c342b595fee5c7c62e933ca0d5bb95cbef7b` |
| 2026-12-21 | protocol-D9e-2026-12-21.md | `a8cf2bc80b54ce87f23f2b41a745e90302943a4030bda3e21636930f1ef26dd5` |

## Notes

- protocol-D2-2026-12-18.md was withdrawn on 2026-12-18 before it was run, and replaced by protocol-D2b-design-2026-12-18.md.
- protocol-D2b-amend1-2026-12-18.md amends protocol-D2b-design-2026-12-18.md (batched extra writers; readers run as a workflow).
- protocol-D2b-sets-2026-12-18.md is stage 2 of D2b: it fixes the 103 reader sets before any reader runs.
- protocol-D4-2026-12-18.md fixes the picture-letter fit test (tools/d4_fit.py, SHA-256 b40435cee8f38754530fad2489467fdde3305c66d6adb4c9155742f2f8680519) before it is run on the game data.
- protocol-D3-2026-12-18.md fixes the A-Z index test (tools/d3_index.py, SHA-256 7215ee4a5d5b08b53cd56f63f5761f7ea7ed27e58b55156bff9d8f44ca3c9943) before it is run on the real order of the proverbs.
- glance-recall.txt is a salted record of what was recalled from a brief glance at a search result; the file is held privately and will be revealed after the answer is sealed.
- protocol-D5-2026-12-18.md fixes the tune-lyrics overlap test (tools/d5_lyrics.py, SHA-256 43b46982d100077d63a0656c901b3809e706f44363801feac41654fb4588b539) before the overlap is computed on the game texts.
- protocol-D5b-design-2026-12-18.md is stage 1 of the D5 follow-up (topic-matched songs, blind word sets; tools/d5b.py, SHA-256 72b4cf0b1bf79568f978b0752a318bfb5fd39fd75e93b0f5c8e9d8b267a0889e). Stage 2 fixes the word sets before scoring.
- protocol-D5b-sets-2026-12-18.md is stage 2 of D5b: it fixes the 43 blind song word sets (sets.json SHA-256 ece9c37e221bf3807a38df70750dc9b53a123b57d6058c196632d0b73c4a069e) before scoring.
- protocol-D6-2026-12-18.md fixes the readings of a tape block name and how each is checked (tools/d6_blockname.py, SHA-256 5a916db2d9067290ca1135d4986fce8b997aad6a167ceca0ebb2723f96f74e6c) before any reading is computed.
- protocol-PANEL-tops-2026-12-18.md fixes the scoring rules for a blind human panel (tools/panel_tops.py, SHA-256 ee14fa9c3bce22b1e18af7bf3b17a634fc282648f4472c14462cfbef20f5cac2) after two answers and before the remaining three.
- unread-clipping-1988-09 is a newspaper page from September 1988, held privately and unread; it will be opened only after the answer is sealed.
- protocol-D7-2026-12-20.md fixes a blind-rater test (tools/d7_deadends.py, SHA-256 d75704adf1f84a6cf2873c290231856856d3c10702e783ddfaa07993cfa124d8) before any rater runs.
- protocol-D8-2026-12-21.md fixes a map test (tools/d8_map.py, SHA-256 326c3b26f1a4254a31f826842740b274c7ff51522d7250b248989fe23598f96b) before its confirmatory part is computed.
- protocol-D9-design-2026-12-21.md is stage 1 of a decoy test (tools/d9_places.py, SHA-256 20dfade248a1bb5f1554c3519d200cc93b2cb6caf1d2c2beaad067ebcb57b6d2); stage 2 fixes the place list before any rater runs.
- protocol-D9-places-2026-12-21.md is stage 2 of the decoy test: it fixes the place list (places.json SHA-256 b718b7196e2e978aeb750aaced92c3e55ca3594f9ee89fc483521903b6bc8aab) and the five rater prompts before any rater runs.
- protocol-D9b-design-2026-12-21.md is stage 1 of a follow-up decoy test with word-matched decoys (tools/d9b_places.py, SHA-256 38b1e2942b6b7eeda527c16f935988b2742846636dc2c93efb8a0a70c6a8e9e5); stage 2 fixes the place list before any rater runs.
- protocol-D9b-places-2026-12-21.md is stage 2 of the word-matched decoy test: it fixes the place list (places.json SHA-256 5ecc1e4b9e03e975640f3f31a171504111a39aad096eb508f3c75b7a2ded902d) and the five rater prompts before any rater runs.
- protocol-D9c-design-2026-12-21.md is stage 1 of a follow-up decoy test with decoys whose own names pair two text words (tools/d9c_places.py, SHA-256 da3404f800979e7b7907902e33da939a9fd199cd6bd7f0069b20c1d2c90ec537); stage 2 fixes the place list before any rater runs.
- protocol-D10-2026-12-21.md fixes a count over Burke's General Armory 1884 (tools/d10_heraldry.py, SHA-256 97685e81ccd32dec6c98e55d2c139a99cd78fb0ee9f68be81bfb024eab76629a) before it is run.
- Amendment to D10 (before any count was seen): the sealed code crashed on the file's front matter (surname() on a block not starting with a letter) before printing anything. Fix: surname() returns an empty name in that case; no counting rule changed; controls output identical. Amended tools/d10_heraldry.py SHA-256 f5303fcae8d792031eca334dbf19c701a7e431f314f705b04ecfb5bb497c1080.
- protocol-D9d-2026-12-21.md fixes, in one stage, a decoy test with the decoys already collected for D9c and no word cap (tools/d9d_places.py, SHA-256 4f0a42d4595390ed5287442c553e94dc8afa19de63b1cfe29dc10372c7158539; places.json SHA-256 c34024ea9d2a2533fae3db9c308361c696e212f025b897304f3a968e9ae65d14), before any rater runs.
- protocol-D9e-2026-12-21.md repeats D9d with the eight top words in the game's stored order (tools/d9e_places.py, SHA-256 7501c30814ffdaf6405f1aadca6705d3796ad61ed03d8aaaefcec3ac4ff54e86), fixed before any rater runs.
- Amendment to PANEL-tops (2026-12-21), before any answer from either person: the French-speaking panel member may be replaced by a Portuguese speaker (a non-native speaker of a Romance language). Same instructions; exposure recorded as for every answer; if the French speaker has already answered, that answer is recorded and scored as normal. Scoring rules and code unchanged.
