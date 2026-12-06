# Fantasy Scout — League Intelligence
<!-- Roster Sync routine manages everything between AUTO markers -->

<!-- ============================================================ -->
<!-- MANUAL SECTION — edit freely, Roster Sync will not touch     -->
<!-- ============================================================ -->

## Automation Permissions
- Scope: this exception applies only within the Fantasy-scout
  repository. It does not extend to any other project or repo —
  the standard "develop on the assigned branch, never push
  elsewhere without explicit permission" guard rail stays in
  force everywhere else.
- The scheduled Roster Sync routine pushes to a dedicated branch
  (`automation/roster-sync`) and opens or updates a single pull
  request against `main`. It never commits directly to `main`.
- Before pushing, the routine must run
  `python3 scripts/validate_roster_sync.py --old-content "<CLAUDE.md at current main HEAD>" --new <path to the proposed new CLAUDE.md>`
  and may proceed only if it exits 0. If it exits non-zero, the
  routine must NOT push — leave `main` and any existing PR
  untouched, and report the validator's failure message instead of
  proceeding. The validator checks that: the content outside the
  AUTO markers is byte-identical to what's on `main` (so a broken
  run can never touch this MANUAL section), the markers each
  appear exactly once and in order, the Ownership Index has no
  duplicate player IDs and hasn't swung by more than 50% since the
  last sync, and every "POS (N): a, b, c" surplus/QB-room line has
  N distinct names. See `scripts/validate_roster_sync.py` for the
  full checks.
- The routine may auto-merge that pull request into `main` without
  waiting for a human, but only when all of the following hold:
  (a) the validator above exits 0, (b) any required CI checks
  pass, and (c) the diff touches only CLAUDE.md, only between the
  markers. Any diff outside that shape requires a human to review
  and merge — the routine must leave it as an open PR instead.
- This exception never covers edits to this MANUAL section, to any
  other file, or to any other automation in this repo — those
  still require a normal human-reviewed PR.
- Authorization history: granted by Scvazquez 2026-08-04; reaffirmed
  live 2026-08-09. Replaced 2026-09-11 by Scvazquez — the prior
  direct-to-main clause caused repeated corruption on `main` between
  2026-08-18 and 2026-09-11 (placeholder-content bugs and a stale
  roster dump wedged into this section), each requiring a manual fix
  commit. Direct-to-main pushes are retired in favor of the
  branch + PR + structural-validation flow above. Future
  re-affirmations or changes should be added as new dated lines
  here, not by editing this history in place.

## Identity
- Sleeper username: Scvazquez
- Sleeper user ID: 1257100239429435392
- League ID: 1336098153778155520
- Roster ID: 9

## Win Window & Strategy
Targeting a 2-year win window. Prioritize win-now production for
veterans. Never recommend moving players aged 24 or younger without
explicitly flagging the dynasty cost.

## Trade Intelligence
- Larz1111 (Roster 5): my father-in-law. Starts Dak Prescott;
  also owns Lamar Jackson and Anthony Richardson on the bench
  as surplus veteran QBs, plus Taylen Green and Ty Simpson on
  taxi. Warmest trade target in the league. (Corrected 2026-08-05:
  he does not own Stafford — that was a stale note. Stafford is
  on my own bench.)
- Darkkaze (Roster 7): 4 QBs — monitor for surplus deals
- DRoj (Roster 8): 7 QBs — will cut soon, watch for desperation
  value trades

## League Name
FOOTBALL JUNKIES — Season 2026

## League Format
12-team dynasty IDP
Roster: 31 players + 3 taxi slots (rookies only) + 2 IR slots

Lineup (exact slot order from API):
  QB   × 1
  RB   × 2
  WR   × 2
  TE   × 1
  FLEX × 3  ← RB/WR/TE eligible
  K    × 1
  DEF  × 1
  LB   × 2
  DB   × 2
  Total starters: 15

Note: 3 FLEX slots make RB and WR depth interchangeable.
Do not treat WR surplus and RB surplus as separate — they
compete for the same 3 flex spots. Evaluate positional
value accordingly.

## Scoring System

### Passing
| Category              | Points |
|-----------------------|--------|
| Passing yard          | 0.04   |
| Passing TD            | 6      |
| Interception thrown   | -1     |
| 2-point conversion    | 2      |
| First down (pass)     | 1      |
| TD 40+ yards bonus    | +1     |
| TD 50+ yards bonus    | +2     |
| Completion 40+ bonus  | +1     |

Note: 25 passing yards = 1 point. 6-point passing TDs —
premium QB value league.

### Rushing
| Category              | Points |
|-----------------------|--------|
| Rushing yard          | 0.1    |
| Rushing TD            | 6      |
| 2-point conversion    | 2      |
| First down (rush)     | 1      |
| Rush 40+ yards bonus  | +1     |
| Rush TD 40+ bonus     | +1     |
| Rush TD 50+ bonus     | +2     |

Note: 10 rushing yards = 1 point.

### Receiving
| Category              | Points |
|-----------------------|--------|
| Reception             | 1      |
| Receiving yard        | 0.1    |
| Receiving TD          | 6      |
| 2-point conversion    | 2      |
| First down (rec)      | 1      |
| Rec 40+ yards bonus   | +1     |
| Rec TD 40+ bonus      | +1     |
| Rec TD 50+ bonus      | +2     |

Note: Full PPR (1 point per reception). 10 receiving yards
= 1 point. Target hogs and high-volume slot receivers are
significantly boosted in this format.

### Fumbles
| Category              | Points |
|-----------------------|--------|
| Fumble lost           | -2     |
| Fumble recovered      | 2      |
| Fumble rec TD         | 6      |
| Fumble (no penalty)   | 0      |

### Kicking
| Category              | Points |
|-----------------------|--------|
| FG 0–29 yards         | 3      |
| FG 30–39 yards        | 3      |
| FG 40–49 yards        | 4      |
| FG 50+ yards          | 5      |
| FG miss               | -1     |
| Extra point made      | 1      |
| Extra point miss      | -3     |

### Team Defense
| Category              | Points |
|-----------------------|--------|
| Sack                  | 1      |
| Interception          | 2      |
| Fumble recovery       | 2      |
| Defensive TD          | 6      |
| Safety                | 2      |
| Blocked kick          | 2      |
| Points allowed 0      | 10     |
| Points allowed 1–6    | 7      |
| Points allowed 7–13   | 4      |
| Points allowed 14–20  | 1      |
| Points allowed 21–27  | 0      |
| Points allowed 28–34  | -1     |
| Points allowed 35+    | -4     |
| Forced fumble         | 1      |
| 3-and-out             | 1      |
| 4th down stop         | 1      |
| ST fumble recovery    | 1      |
| ST forced fumble      | 1      |
| ST TD                 | 6      |
| Tackle for loss       | 1      |
| Sack 2+ in game bonus | 1      |

### IDP Scoring
| Category              | Points |
|-----------------------|--------|
| Solo tackle           | 1      |
| Assist tackle         | 0.5    |
| Tackle for loss       | 1      |
| Sack                  | 2      |
| Interception          | 2      |
| Pass deflection       | 1      |
| Pass deflection 3+    | +1     |
| Forced fumble         | 2      |
| Fumble recovery       | 2      |
| Safety                | 2      |
| Blocked kick          | 2      |
| Defensive TD          | 6      |
| 10+ tackle game bonus | 2      |
| QB hit                | 0      |

Note: IDP sacks (2 pts) and INTs (2 pts) are high-value.
High-volume tacklers benefit from the 10+ tackle game
bonus (+2). QB hits score 0 — do not value players for
QB hit totals.

## League Rules & Settings
- Format: Dynasty (type 2), Season 2026
- Teams: 12
- Waiver type: FAAB ($500 budget)
- Waiver processing: Tuesday
- Trade deadline: Week 11
- Trade review period: 1 day
- Playoff teams: 6 (top 6 qualify)
- Playoff start: Week 15
- Draft rounds: 5 per year
- Pick trading: Enabled
- Taxi eligibility: Rookies only (vets cannot be taxied)
- Reserve/IR slots: 2
- League average matchup: No
- Best ball: No

## Waiver Wire Strategy
FAAB format with $500 budget. Blind bidding — opponent bids
are not visible. Budget management is a season-long asset.
Do not burn large FAAB on speculative adds. Reserve
significant budget (100+) for high-impact injury
replacements mid-season.

<!-- ============================================================ -->
<!-- AUTO SECTION — managed entirely by Roster Sync routine       -->
<!-- DO NOT EDIT BELOW THIS LINE                                  -->
<!-- ============================================================ -->
<!-- BEGIN_AUTO_GENERATED -->
## Roster State
Last synced: 2026-12-06 12:46 PM UTC (auto sync)

## Ownership Index
```
<!--
  Full set of all owned player IDs across all 12 rosters.
  Fantasy Scout uses this for verified free agent checks.
  Format: one ID per line inside a code block for easy parsing.
-->
96
421
1166
1373
1466
1479
1945
2020
2133
2216
2449
2505
2617
2747
3155
3160
3163
3198
3214
3257
3271
3286
3294
3451
3634
4033
4034
4035
4037
4039
4046
4066
4070
4081
4147
4199
4217
4454
4663
4718
4866
4881
4892
4943
4960
4963
4971
4983
4984
4993
5001
5012
5022
5041
5045
5119
5332
5844
5846
5849
5850
5859
5870
5872
5892
5927
5947
5967
5995
6039
6083
6130
6141
6183
6650
6770
6783
6786
6788
6790
6794
6797
6801
6803
6804
6806
6813
6815
6819
6901
6904
6911
6949
7002
7016
7021
7042
7049
7090
7523
7525
7526
7527
7543
7547
7553
7562
7564
7567
7569
7571
7588
7594
7600
7611
7640
7648
7672
7812
7839
7841
8110
8111
8112
8121
8122
8126
8130
8131
8132
8134
8135
8136
8137
8138
8142
8144
8146
8148
8150
8151
8154
8155
8161
8167
8172
8183
8188
8205
8207
8210
8228
8266
8267
8311
8323
8329
8330
8339
8392
8395
8408
8676
8698
8800
9221
9224
9225
9226
9228
9229
9479
9480
9482
9484
9486
9487
9488
9493
9500
9501
9502
9504
9506
9508
9509
9511
9753
9754
9756
9757
9758
9997
10213
10218
10219
10222
10229
10232
10235
10236
10857
10859
10880
10892
10905
10927
10949
11034
11086
11199
11292
11427
11533
11539
11557
11559
11560
11562
11563
11564
11565
11566
11571
11575
11576
11579
11583
11584
11586
11589
11603
11604
11608
11610
11618
11620
11624
11625
11628
11630
11631
11632
11635
11637
11638
11643
11646
11647
11655
11682
11685
11687
11705
11710
11727
11729
11739
11783
11786
11792
11834
12185
12457
12469
12471
12474
12481
12482
12483
12484
12485
12487
12489
12490
12491
12492
12493
12494
12495
12497
12498
12499
12501
12502
12504
12506
12507
12508
12509
12512
12514
12517
12518
12519
12521
12522
12524
12526
12527
12529
12530
12533
12534
12535
12536
12540
12541
12543
12544
12545
12547
12578
12591
12605
12617
12634
12646
12718
12773
13150
13264
13268
13269
13270
13272
13274
13275
13276
13278
13279
13281
13282
13285
13286
13287
13288
13289
13293
13294
13296
13297
13298
13299
13301
13302
13303
13305
13306
13311
13317
13319
13320
13322
13324
13329
13330
13335
13337
13338
13345
13346
13347
13348
13349
13353
13363
13365
13371
13375
13376
13377
13379
13380
13394
13401
13402
13404
13405
13411
13413
13414
13417
13420
13421
13423
13424
13425
13453
13533
13602
13726
13833
13968
BAL
BUF
CHI
CIN
CLE
DEN
DET
GB
HOU
JAX
KC
LAR
MIN
NE
NO
NYJ
PHI
PIT
SEA
SF
TB
WAS
```

## My Roster — Scvazquez (Roster 9)

### Starting Lineup

| Slot | Player | Pos | Team | Age |
|------|--------|-----|------|-----|
| QB | Jayden Daniels | QB | WAS | 25 |
| RB | Saquon Barkley | RB | PHI | 29 |
| RB | Alvin Kamara | RB | NO | 31 |
| WR | Ladd McConkey | WR | LAC | 25 |
| WR | Tre' Harris | WR | LAC | 24 |
| TE | Kyle Pitts Sr. | TE | ATL | 26 |
| FLEX | David Montgomery | RB | HOU | 29 |
| FLEX | Rico Dowdle | RB | PIT | 28 |
| FLEX | Marvin Harrison Jr. | WR | HOU | 24 |
| K | Will Reichard | K | MIN | 25 |
| DEF | Detroit Lions | DEF | DET | ? |
| LB | Will Anderson Jr. | DL | HOU | 25 |
| LB | (empty) | - | - | - |
| DB | Xavier McKinney | DB | GB | 28 |
| DB | Derwin James Jr. | DB | LAC | 30 |

### Bench

- Christian Izien (DB, DET, Age 26, 3 yr exp)
- Darren Waller (TE, CAR, Age 34, 11 yr exp)
- Edgerrin Cooper (LB, GB, Age 25, 2 yr exp)
- Elijah Arroyo (TE, SEA, Age 23, 1 yr exp)
- Jaylin Noel (WR, HOU, Age 24, 1 yr exp)
- Jordan Addison (WR, MIN, Age 24, 3 yr exp)
- Kendrick Bourne (WR, ARI, Age 31, 9 yr exp)
- Kyle Hamilton (DB, BAL, Age 25, 4 yr exp)
- Kyle McCord (QB, MIA, Age 24, 1 yr exp)
- LeQuint Allen Jr. (RB, JAX, Age 22, 1 yr exp)
- Malik Davis (RB, DAL, Age 28, 4 yr exp)
- Mark Andrews (TE, BAL, Age 31, 8 yr exp)
- Matthew Stafford (QB, LAR, Age 38, 17 yr exp)
- Quay Walker (LB, LV, Age 26, 4 yr exp)
- Tahj Brooks (RB, CIN, Age 24, 1 yr exp)
- Terry McLaurin (WR, WAS, Age 31, 7 yr exp)
- Tyler Bass (K, BUF, Age 29, 6 yr exp)
- Zack Baun (LB, PHI, Age 29, 6 yr exp)

### Taxi Squad

- Cyrus Allen (WR, KC, Age 23) 🟡 ROOKIE
- Jack Strand (QB, ATL, Age 22) 🟡 ROOKIE

## All Opponent Rosters

### SmokeYall (Roster 1)

**Starters:**
- Joe Burrow (QB, CIN)
- Jahmyr Gibbs (RB, DET)
- Ollie Gordon II (RB, MIA)
- DJ Moore (WR, BUF)
- DeVonta Smith (WR, PHI)
- George Kittle (TE, SF)
- Ted Hurst III (WR, TB)
- Bucky Irving (RB, TB)
- AJ Barner (TE, SEA)
- Cairo Santos (K, CHI)
- Los Angeles Rams (DEF, LAR)
- Devin Lloyd (LB, CAR)
- Calen Bullock (DB, HOU)
- Dillon Thieneman (DB, CHI)

**QB Room (3 QBs):**
- Joe Burrow (CIN)
- Jordan Love (GB)
- Shedeur Sanders (CLE)

**Positional Surplus (3+ players at same position):**
- QB (3): Joe Burrow, Jordan Love, Shedeur Sanders
- RB (7): Bucky Irving, Emari Demercado, J'Mari Taylor, Jahmyr Gibbs, Jaydon Blue, Ollie Gordon II, TreVeyon Henderson
- TE (3): AJ Barner, George Kittle, Jake Tonges
- WR (17): Barion Brown, Chris Brazzell II, DJ Moore, DeVonta Smith, Isaac TeSlaa, Jalen Brooks, Jayden Reed, Malik Benson, Michael Wilson, Puka Nacua, Savion Williams, Simi Fehoko, Skyler Bell, Ted Hurst III, Tory Horton, Tutu Atwell, Zavion Thomas

**Bench depth:**
- Barion Brown (WR, NO)
- Chris Brazzell II (WR, CAR)
- Emari Demercado (RB, HOU)
- Isaac TeSlaa (WR, DET)
- J'Mari Taylor (RB, JAX)
- Jake Tonges (TE, SF)
- Jalen Brooks (WR, ARI)
- Jayden Reed (WR, GB)
- Jaydon Blue (RB, PHI)
- Jordan Love (QB, GB)
- Malik Benson (WR, LV)
- Michael Wilson (WR, ARI)
- New York Jets (DEF, NYJ)
- Puka Nacua (WR, LAR)
- Savion Williams (WR, GB)
- Shedeur Sanders (QB, CLE)
- Simi Fehoko (WR, ARI)
- Skyler Bell (WR, BUF)
- Tory Horton (WR, SEA)
- TreVeyon Henderson (RB, NE)
- Tutu Atwell (WR, LAR)
- Zavion Thomas (WR, CHI)

### JQuinna10 (Roster 2)

**Starters:**
- Trevor Lawrence (QB, JAX)
- Kenneth Walker III (RB, KC)
- Blake Corum (RB, LAR)
- Justin Jefferson (WR, MIN)
- Luther Burden III (WR, CHI)
- T.J. Hockenson (TE, MIN)
- Rhamondre Stevenson (RB, NE)
- Zach Charbonnet (RB, SEA)
- Tetairoa McMillan (WR, CAR)
- Cam Little (K, JAX)
- Houston Texans (DEF, HOU)
- Ivan Pace Jr. (LB, MIN)
- Carson Schwesinger (LB, CLE)
- Travis Hunter (DB, JAX)
- Brian Branch (DB, DET)

**QB Room (4 QBs):**
- Baker Mayfield (TB)
- Drake Maye (NE)
- Tommy DeVito (NE)
- Trevor Lawrence (JAX)

**Positional Surplus (3+ players at same position):**
- DEF (3): Houston Texans, New England Patriots, New Orleans Saints
- LB (3): Carson Schwesinger, Ivan Pace Jr., Nakobe Dean
- QB (4): Baker Mayfield, Drake Maye, Tommy DeVito, Trevor Lawrence
- RB (11): Blake Corum, Corey Kiner, Emmett Johnson, Jeremiyah Love, Kenneth Walker III, Nicholas Singleton, Rhamondre Stevenson, Tank Bigsby, Travis Etienne Jr., Tyler Allgeier, Zach Charbonnet
- TE (4): Dallas Goedert, Eli Raridon, Eli Stowers, T.J. Hockenson
- WR (8): Denzel Boston, Justin Jefferson, Kyle Williams, Luther Burden III, Mike Evans, Pat Bryant, Romeo Doubs, Tetairoa McMillan

**Bench depth:**
- Baker Mayfield (QB, TB)
- Corey Kiner (RB, NE)
- Dallas Goedert (TE, PHI)
- Denzel Boston (WR, CLE)
- Drake Maye (QB, NE)
- Eli Raridon (TE, NE)
- Eli Stowers (TE, PHI)
- Emmett Johnson (RB, KC)
- Jeremiyah Love (RB, ARI)
- Kyle Williams (WR, NE)
- Mike Evans (WR, SF)
- Nakobe Dean (LB, LV)
- New England Patriots (DEF, NE)
- New Orleans Saints (DEF, NO)
- Nicholas Singleton (RB, TEN)
- Pat Bryant (WR, DEN)
- Romeo Doubs (WR, NE)
- Tank Bigsby (RB, PHI)
- Tommy DeVito (QB, NE)
- Travis Etienne Jr. (RB, NO)
- Tyler Allgeier (RB, ARI)

### WOODYWOOD1978 (Roster 3)

**Starters:**
- Jared Goff (QB, DET)
- James Cook III (RB, BUF)
- Bhayshul Tuten (RB, JAX)
- Matthew Golden (WR, GB)
- Carnell Tate (WR, TEN)
- Travis Kelce (TE, KC)
- Rome Odunze (WR, CHI)
- Jadarian Price (RB, SEA)
- Treylon Burks (WR, WAS)
- Dominic Zvada (K, NYG)
- Washington Commanders (DEF, WAS)
- Sonny Styles (LB, WAS)
- Andrew Van Ginkel (LB, MIN)
- Jaquan Brisker (DB, PIT)
- Cole Bishop (DB, BUF)

**QB Room (3 QBs):**
- Jared Goff (DET)
- Jaxson Dart (NYG)
- Michael Penix Jr. (ATL)

**Positional Surplus (3+ players at same position):**
- QB (3): Jared Goff, Jaxson Dart, Michael Penix Jr.
- RB (7): Bhayshul Tuten, Dare Ogunbowale, Jadarian Price, James Cook III, Kyle Monangai, Tyjae Spears, Woody Marks
- TE (3): Brock Bowers, Evan Engram, Travis Kelce
- WR (15): Antonio Williams, Brian Thomas Jr., Camden Brown, Carnell Tate, Darius Cooper, Devaughn Vele, Dohnte Meyers, Isaiah Williams, Ja'Kobi Lane, Kayshon Boutte, Matthew Golden, Quentin Johnston, Ricky Pearsall, Rome Odunze, Treylon Burks

**Bench depth:**
- Antonio Williams (WR, WAS)
- Brian Thomas Jr. (WR, JAX)
- Brock Bowers (TE, LV)
- Camden Brown (WR, DAL)
- Dare Ogunbowale (RB, HOU)
- Darius Cooper (WR, PHI)
- Devaughn Vele (WR, NO)
- Dohnte Meyers (WR, CIN)
- Evan Engram (TE, DEN)
- Isaiah Williams (WR, NYJ)
- Ja'Kobi Lane (WR, BAL)
- Jaxson Dart (QB, NYG)
- Kayshon Boutte (WR, HOU)
- Kyle Monangai (RB, CHI)
- Michael Penix Jr. (QB, ATL)
- Quentin Johnston (WR, LAC)
- Ricky Pearsall (WR, SF)
- Tyjae Spears (RB, TEN)
- Woody Marks (RB, HOU)

### Bombas (Roster 4)

**Starters:**
- Spencer Rattler (QB, NO)
- Kaleb Johnson (RB, GB)
- RJ Harvey (RB, DEN)
- Keon Coleman (WR, BUF)
- KC Concepcion Jr. (WR, CLE)
- Tyler Higbee (TE, LAR)
- Germie Bernard (WR, PIT)
- Josh Cameron (WR, JAX)
- Darnell Washington (TE, PIT)
- Chris Boswell (K, PIT)
- Cleveland Browns (DEF, CLE)
- Alex Singleton (LB, DEN)
- Jordyn Brooks (LB, MIA)
- Jordan Battle (DB, CIN)
- Nick Cross (DB, WAS)

**QB Room (4 QBs):**
- Carson Beck (ARI)
- Fernando Mendoza (LV)
- Malik Willis (MIA)
- Spencer Rattler (NO)

**Positional Surplus (3+ players at same position):**
- QB (4): Carson Beck, Fernando Mendoza, Malik Willis, Spencer Rattler
- RB (7): Braelon Allen, Demond Claiborne, J.K. Dobbins, Kaleb Johnson, Kaytron Allen, Kendre Miller, RJ Harvey
- TE (4): Darnell Washington, Kenyon Sadiq, Oronde Gadsden, Tyler Higbee
- WR (15): Adonai Mitchell, Brandon Aiyuk, Dontayvion Wicks, Germie Bernard, Jack Bech, Jayden Higgins, Jordan Watkins, Josh Cameron, KC Concepcion Jr., Keon Coleman, Malachi Fields, Omar Cooper Jr., Rashod Bateman, Reggie Virgil, Tre Tucker

**Bench depth:**
- Adonai Mitchell (WR, NYJ)
- Braelon Allen (RB, NYJ)
- Brandon Aiyuk (WR, WAS)
- Carson Beck (QB, ARI)
- Demond Claiborne (RB, MIN)
- Dontayvion Wicks (WR, PHI)
- Fernando Mendoza (QB, LV)
- J.K. Dobbins (RB, FA)
- Jack Bech (WR, LV)
- Jayden Higgins (WR, HOU)
- Jordan Watkins (WR, SF)
- Kaytron Allen (RB, MIA)
- Kendre Miller (RB, DAL)
- Kenyon Sadiq (TE, NYJ)
- Malachi Fields (WR, NYG)
- Malik Willis (QB, MIA)
- Omar Cooper Jr. (WR, NYJ)
- Oronde Gadsden (TE, LAC)
- Rashod Bateman (WR, BAL)
- Reggie Virgil (WR, ARI)
- Tre Tucker (WR, LV)

### Larz1111 (Roster 5)

**Starters:**
- Dak Prescott (QB, DAL)
- Chuba Hubbard (RB, CAR)
- Javonte Williams (RB, DAL)
- Parker Washington (WR, JAX)
- Rashee Rice (WR, KC)
- Chig Okonkwo (TE, WAS)
- Jonah Coleman (RB, DEN)
- Jaxon Smith-Njigba (WR, SEA)
- Omarion Hampton (RB, LAC)
- Jake Bates (K, DET)
- Kansas City Chiefs (DEF, KC)
- Drue Tranquill (LB, KC)
- Terrel Bernard (LB, BUF)
- Tykee Smith (DB, TB)
- Joshua Metellus (DB, MIN)

**QB Room (7 QBs):**
- Anthony Richardson Sr. (IND)
- Dak Prescott (DAL)
- Jacoby Brissett (BAL)
- Jalon Daniels (TB)
- Lamar Jackson (BAL)
- Taylen Green (CLE)
- Ty Simpson (LAR)

**Positional Surplus (3+ players at same position):**
- QB (7): Anthony Richardson Sr., Dak Prescott, Jacoby Brissett, Jalon Daniels, Lamar Jackson, Taylen Green, Ty Simpson
- RB (9): Brian Robinson Jr., Chuba Hubbard, Derrick Henry, Javonte Williams, Jonah Coleman, Jonathon Brooks, Kaelon Black, Keaton Mitchell, Omarion Hampton
- TE (5): Cade Otton, Chig Okonkwo, Dalton Schultz, Michael Mayer, Terrance Ferguson
- WR (8): Alec Pierce, Elijah Sarratt, Jalen Coker, Jaxon Smith-Njigba, Makai Lemon, Parker Washington, Rashee Rice, Wan'Dale Robinson

**Bench depth:**
- Alec Pierce (WR, IND)
- Anthony Richardson Sr. (QB, IND)
- Brian Robinson Jr. (RB, ATL)
- Cade Otton (TE, TB)
- Dalton Schultz (TE, HOU)
- Derrick Henry (RB, BAL)
- Elijah Sarratt (WR, BAL)
- Jacksonville Jaguars (DEF, JAX)
- Jacoby Brissett (QB, BAL)
- Jalen Coker (WR, CAR)
- Jalon Daniels (QB, TB)
- Jonathon Brooks (RB, CAR)
- Kaelon Black (RB, SF)
- Keaton Mitchell (RB, LAC)
- Lamar Jackson (QB, BAL)
- Makai Lemon (WR, PHI)
- Michael Mayer (TE, LV)
- Taylen Green (QB, CLE)
- Terrance Ferguson (TE, LAR)
- Ty Simpson (QB, LAR)
- Wan'Dale Robinson (WR, TEN)

### SnaggyNoDiploma (Roster 6)

**Starters:**
- Josh Allen (QB, BUF)
- Jacory Croskey-Merritt (RB, WAS)
- Bijan Robinson (RB, ATL)
- Chris Godwin Jr. (WR, TB)
- Stefon Diggs (WR, WAS)
- Trey McBride (TE, ARI)
- Jaylen Waddle (WR, DEN)
- Josh Downs (WR, KC)
- DK Metcalf (WR, PIT)
- Evan McPherson (K, CIN)
- Seattle Seahawks (DEF, SEA)
- Foyesade Oluokun (LB, JAX)
- Ernest Jones IV (LB, SEA)
- Minkah Fitzpatrick (DB, NYJ)
- Jalen Ramsey (CB, PIT)

**QB Room (3 QBs):**
- Jalen Hurts (PHI)
- Josh Allen (BUF)
- Stetson Bennett IV (LAR)

**Positional Surplus (3+ players at same position):**
- LB (3): Ernest Jones IV, Foyesade Oluokun, Nick Bolton
- QB (3): Jalen Hurts, Josh Allen, Stetson Bennett IV
- RB (7): Bijan Robinson, Jacory Croskey-Merritt, Josh Jacobs, Roschon Johnson, Sione Vaki, Ty Johnson, Tyler Goodson
- TE (3): Greg Dulcich, Juwan Johnson, Trey McBride
- WR (11): Chris Godwin Jr., DK Metcalf, Dont'e Thornton Jr., Jaylen Waddle, Josh Downs, Kalif Raymond, Laquon Treadwell, Michael Pittman Jr., Stefon Diggs, Tee Higgins, Tez Johnson

**Bench depth:**
- Chase McLaughlin (K, TB)
- Dont'e Thornton Jr. (WR, LV)
- Greg Dulcich (TE, MIA)
- Jalen Hurts (QB, PHI)
- Josh Jacobs (RB, GB)
- Juwan Johnson (TE, NO)
- Kalif Raymond (WR, CHI)
- Laquon Treadwell (WR, IND)
- Michael Pittman Jr. (WR, PIT)
- Nick Bolton (LB, KC)
- Roschon Johnson (RB, CHI)
- Sione Vaki (RB, DET)
- Stetson Bennett IV (QB, LAR)
- Tee Higgins (WR, CIN)
- Tez Johnson (WR, TB)
- Ty Johnson (RB, BUF)
- Tyler Goodson (RB, DAL)

### Darkkaze (Roster 7)

**Starters:**
- Caleb Williams (QB, CHI)
- Chase Brown (RB, CIN)
- Jaylen Warren (RB, PIT)
- George Pickens (WR, DAL)
- Amon-Ra St. Brown (WR, DET)
- Gunnar Helm (TE, TEN)
- Konata Mumpfield (WR, LAR)
- CeeDee Lamb (WR, DAL)
- Drake London (WR, ATL)
- Ka'imi Fairbairn (K, HOU)
- Denver Broncos (DEF, DEN)
- Anthony Hill Jr. (LB, TEN)
- Payton Wilson (LB, PIT)
- Evan Williams (DB, GB)
- Quentin Lake (DB, LAR)

**QB Room (4 QBs):**
- Caleb Williams (CHI)
- Drew Allar (PIT)
- Sam Darnold (SEA)
- Tyler Shough (NO)

**Positional Surplus (3+ players at same position):**
- DEF (4): Cincinnati Bengals, Denver Broncos, Green Bay Packers, Pittsburgh Steelers
- LB (3): Anthony Hill Jr., David Bailey, Payton Wilson
- QB (4): Caleb Williams, Drew Allar, Sam Darnold, Tyler Shough
- RB (6): Chase Brown, De'Von Achane, Jaylen Warren, Jaylen Wright, Jordan Mason, Kenny Gainwell
- TE (6): Gunnar Helm, Mason Taylor, Matt Hibner, Max Klare, Sam Roush, Tyler Warren
- WR (10): Amon-Ra St. Brown, Bryce Lance, CeeDee Lamb, Drake London, George Pickens, Keenan Allen, Khalil Shakir, Konata Mumpfield, Malik Washington, Rashid Shaheed

**Bench depth:**
- Bryce Lance (WR, NO)
- Cincinnati Bengals (DEF, CIN)
- David Bailey (LB, NYJ)
- De'Von Achane (RB, MIA)
- Drew Allar (QB, PIT)
- Green Bay Packers (DEF, GB)
- Jaylen Wright (RB, MIA)
- Jordan Mason (RB, MIN)
- Keenan Allen (WR, SF)
- Kenny Gainwell (RB, TB)
- Khalil Shakir (WR, BUF)
- Malik Washington (WR, MIA)
- Mason Taylor (TE, NYJ)
- Matt Hibner (TE, BAL)
- Max Klare (TE, LAR)
- Pittsburgh Steelers (DEF, PIT)
- Rashid Shaheed (WR, SEA)
- Sam Darnold (QB, SEA)
- Sam Roush (TE, CHI)
- Tyler Shough (QB, NO)
- Tyler Warren (TE, IND)

### DRoj (Roster 8)

**Starters:**
- Patrick Mahomes (QB, KC)
- Tony Pollard (RB, TEN)
- Kyren Williams (RB, LAR)
- Chris Olave (WR, NO)
- Deebo Samuel Sr. (WR, SF)
- Sam LaPorta (TE, DET)
- Harold Fannin Jr. (TE, CLE)
- Quinshon Judkins (RB, CLE)
- Brenton Strange (TE, JAX)
- Jamien Sherwood (LB, NYJ)
- Barrett Carter (LB, CIN)
- Brandon Jones (DB, DEN)

**QB Room (6 QBs):**
- Aaron Rodgers (FA)
- Bo Nix (DEN)
- C.J. Stroud (HOU)
- Daniel Jones (ATL)
- Kirk Cousins (MIN)
- Patrick Mahomes (KC)

**Positional Surplus (3+ players at same position):**
- QB (6): Aaron Rodgers, Bo Nix, C.J. Stroud, Daniel Jones, Kirk Cousins, Patrick Mahomes
- RB (8): Aaron Jones Sr., Breece Hall, Isiah Pacheco, Kyren Williams, Mike Washington Jr., Quinshon Judkins, Tony Pollard, Zonovan Knight
- TE (5): Brenton Strange, Harold Fannin Jr., Jake Ferguson, Pat Freiermuth, Sam LaPorta
- WR (8): Chris Olave, Deebo Samuel Sr., Elic Ayomanor, Garrett Wilson, Jerry Jeudy, Tank Dell, Xavier Worthy, Zachariah Branch

**Bench depth:**
- Aaron Jones Sr. (RB, MIN)
- Aaron Rodgers (QB, FA)
- Bo Nix (QB, DEN)
- Breece Hall (RB, NYJ)
- C.J. Stroud (QB, HOU)
- Chicago Bears (DEF, CHI)
- Daniel Jones (QB, ATL)
- Elic Ayomanor (WR, TEN)
- Garrett Wilson (WR, NYJ)
- Isiah Pacheco (RB, DET)
- Jake Ferguson (TE, DAL)
- Jeremy Chinn (DB, LV)
- Jerry Jeudy (WR, CLE)
- Kirk Cousins (QB, MIN)
- Matt Gay (K, LV)
- Mike Washington Jr. (RB, LV)
- Pat Freiermuth (TE, PIT)
- Tank Dell (WR, HOU)
- Xavier Worthy (WR, KC)
- Zachariah Branch (WR, ATL)
- Zonovan Knight (RB, ARI)

### Jdunn502 (Roster 10)

**Starters:**
- Cam Ward (QB, TEN)
- Chris Rodriguez Jr. (RB, JAX)
- Devin Singletary (RB, NYG)
- Ja'Marr Chase (WR, CIN)
- Malik Nabers (WR, NYG)
- Tucker Kraft (TE, GB)
- Christian Watson (WR, GB)
- Caleb Douglas (WR, MIA)
- Jordyn Tyson (WR, NO)
- Drew Stevens (K, WAS)
- Tampa Bay Buccaneers (DEF, TB)
- Josiah Trotter (LB, TB)
- Jacob Rodriguez (LB, MIA)
- Jacob Parrish (DB, TB)
- Kamari Lassiter (DB, HOU)

**QB Room (6 QBs):**
- Bryce Young (CAR)
- Cade Klubnik (NYJ)
- Cam Ward (TEN)
- Cole Payton (PHI)
- Geno Smith (NYJ)
- Kyler Murray (MIN)

**Positional Surplus (3+ players at same position):**
- DB (3): Dane Belton, Jacob Parrish, Kamari Lassiter
- K (3): Drew Stevens, Jason Sanders, Spencer Shrader
- LB (3): Jacob Rodriguez, Josiah Trotter, T.J. Watt
- QB (6): Bryce Young, Cade Klubnik, Cam Ward, Cole Payton, Geno Smith, Kyler Murray
- RB (8): Ashton Jeanty, Audric Estime, Cam Skattebo, Chris Rodriguez Jr., Devin Singletary, Ray Davis, Seth McGowan, Tyrone Tracy Jr.
- TE (4): Colston Loveland, Jack Endries, Oscar Delp, Tucker Kraft
- WR (7): Caleb Douglas, Chris Bell, Christian Watson, Ja'Marr Chase, Jalen McMillan, Jordyn Tyson, Malik Nabers

**Bench depth:**
- Ashton Jeanty (RB, LV)
- Audric Estime (RB, NO)
- Bryce Young (QB, CAR)
- Cade Klubnik (QB, NYJ)
- Cam Skattebo (RB, NYG)
- Chris Bell (WR, MIA)
- Cole Payton (QB, PHI)
- Colston Loveland (TE, CHI)
- Dane Belton (DB, NYJ)
- Geno Smith (QB, NYJ)
- Jack Endries (TE, CIN)
- Jalen McMillan (WR, TB)
- Jason Sanders (K, NYJ)
- Kyler Murray (QB, MIN)
- Oscar Delp (TE, NO)
- Ray Davis (RB, BUF)
- San Francisco 49ers (DEF, SF)
- Seth McGowan (RB, IND)
- Spencer Shrader (K, IND)
- T.J. Watt (LB, PIT)
- Tyrone Tracy Jr. (RB, NYG)

### nicoyepes (Roster 11)

**Starters:**
- DJ Uiagalelei (QB, LAC)
- Jonathan Taylor (RB, IND)
- Christian McCaffrey (RB, SF)
- Jameson Williams (WR, DET)
- Nico Collins (WR, HOU)
- Hunter Henry (TE, NE)
- Ryan Flournoy (WR, DAL)
- DeMario Douglas (WR, NE)
- Mike Gesicki (TE, CIN)
- Jason Myers (K, SEA)
- Buffalo Bills (DEF, BUF)
- Arvell Reese (LB, NYG)
- Roquan Smith (LB, BAL)
- Caleb Downs (DB, DAL)
- Chamarri Conner (DB, KC)

**QB Room (3 QBs):**
- DJ Uiagalelei (LAC)
- Garrett Nussmeier (KC)
- Justin Herbert (LAC)

**Positional Surplus (3+ players at same position):**
- LB (4): Arvell Reese, Jack Campbell, Micah Parsons, Roquan Smith
- QB (3): DJ Uiagalelei, Garrett Nussmeier, Justin Herbert
- RB (6): Christian McCaffrey, D'Andre Swift, DJ Giddens, Jonathan Taylor, Sean Tucker, Trey Benson
- TE (4): David Njoku, Hunter Henry, Mike Gesicki, Nate Boerkircher
- WR (12): A.J. Brown, Brenen Thompson, CJ Daniels, Courtland Sutton, Davante Adams, DeMario Douglas, Demarcus Robinson, Jameson Williams, Kevin Coleman Jr., Nico Collins, Ryan Flournoy, Tyquan Thornton

**Bench depth:**
- A.J. Brown (WR, NE)
- Baltimore Ravens (DEF, BAL)
- Brenen Thompson (WR, LAC)
- CJ Daniels (WR, LAR)
- Courtland Sutton (WR, DEN)
- D'Andre Swift (RB, CHI)
- DJ Giddens (RB, IND)
- Davante Adams (WR, LAR)
- David Njoku (TE, LAC)
- Demarcus Robinson (WR, SF)
- Garrett Nussmeier (QB, KC)
- Jack Campbell (LB, DET)
- Justin Herbert (QB, LAC)
- Kevin Coleman Jr. (WR, MIA)
- Micah Parsons (LB, GB)
- Nate Boerkircher (TE, JAX)
- Sean Tucker (RB, TB)
- Trey Benson (RB, ARI)
- Tyquan Thornton (WR, KC)

### BedStuyBallers21 (Roster 12)

**Starters:**
- J.J. McCarthy (QB, NYG)
- Justice Hill (RB, BAL)
- Samaje Perine (RB, CIN)
- Zay Flowers (WR, BAL)
- Jakobi Meyers (WR, JAX)
- Isaiah Likely (TE, NYG)
- Chimere Dike (WR, TEN)
- Dylan Sampson (RB, CLE)
- Emeka Egbuka (WR, TB)
- Brandon Aubrey (K, DAL)
- Minnesota Vikings (DEF, MIN)
- Demetrius Knight Jr. (LB, CIN)
- Fred Warner (LB, SF)
- Budda Baker (DB, ARI)
- Xavier Watts (DB, ATL)

**QB Room (4 QBs):**
- Brock Purdy (SF)
- J.J. McCarthy (NYG)
- Joe Milton (PHI)
- Mac Jones (SF)

**Positional Surplus (3+ players at same position):**
- QB (4): Brock Purdy, J.J. McCarthy, Joe Milton, Mac Jones
- RB (9): Adam Randall, Austin Ekeler, Dylan Sampson, Eli Heidenreich, Isaiah Davis, Justice Hill, Kimani Vidal, Rachaad White, Samaje Perine
- TE (3): Dalton Kincaid, Isaiah Likely, Michael Trigg
- WR (10): Chimere Dike, Cooper Kupp, Darnell Mooney, De'Zhaun Stribling, Emeka Egbuka, Jakobi Meyers, Jauan Jennings, Roman Wilson, Xavier Hutchinson, Zay Flowers

**Bench depth:**
- Adam Randall (RB, BAL)
- Austin Ekeler (RB, WAS)
- Brock Purdy (QB, SF)
- Cooper Kupp (WR, SEA)
- Dalton Kincaid (TE, BUF)
- Darnell Mooney (WR, NYG)
- De'Zhaun Stribling (WR, SF)
- Eli Heidenreich (RB, PIT)
- Isaiah Davis (RB, NYJ)
- Jauan Jennings (WR, FA)
- Joe Milton (QB, PHI)
- Kimani Vidal (RB, LAC)
- Mac Jones (QB, SF)
- Michael Trigg (TE, DAL)
- Philadelphia Eagles (DEF, PHI)
- Rachaad White (RB, WAS)
- Roman Wilson (WR, PIT)
- Xavier Hutchinson (WR, HOU)

<!-- END_AUTO_GENERATED -->
