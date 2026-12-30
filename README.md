# Awesome Poker

A curated directory of resources for players, researchers, and developers: rules, strategy, software, data, training, and research.

## Contents

- [Games and rules][section-games]
- [Theory and strategy][section-theory]
- [Engines and environments][section-engines]
- [Data and formats][section-data]
- [Hand evaluation and equity][section-equity]
- [Solvers and solutions][section-solvers]
- [Agents][section-agents]
- [Benchmarks and competitions][section-benchmarks]
- [Review and analysis][section-review]
- [Learning and practice][section-learning]
- [Operations and economics][section-operations]
- [Community and media][section-community]
- [Integrity and policies][section-integrity]
- [Contributing][section-contributing]
- [License][section-license]

## Games and rules

- [PokerKit documentation][pokerkit-docs] — Rules and examples for Hold’em, Omaha, stud, draw, lowball, short deck, and custom variants.
- [Tournament Directors Association rules][tda-rules] — Tournament rules, recommended procedures, and illustrated rulings.

## Theory and strategy

- [Alberta research publications][alberta-publications] — Foundational work on strategy computation, imperfect-information games, abstraction, and agent evaluation.
- [Modern Poker Theory][modern-poker-theory] — Michael Acevedo’s book on game theory and its application to no-limit Hold’em; available from the publisher.

## Engines and environments

### Simulation and research frameworks

- [OpenSpiel][open-spiel] — Environments and algorithms for game-theoretic learning and search, including several poker implementations; Apache-2.0.
- [PokerKit][pokerkit] — Python library for multi-variant simulation, hand evaluation, and hand-history processing; MIT.
- [PokerRegion][pokerregion] — Python framework with cards, ranges, and hand-history parsing.
- [PokerRL][pokerrl] — Framework for multi-agent reinforcement learning and evaluation, used by several neural CFR implementations; MIT.
- [RLCard][rlcard] — Card-game reinforcement-learning environments and baseline agents, including Leduc and Hold’em; MIT; accompanying [paper][rlcard-paper].

### Match servers

- [ACPC server][acpc-server] — Match server and game definitions used by the Annual Computer Poker Competition.
- [MIT Pokerbots engine][mit-engine] — Competition engine; check the supported rules against the relevant competition year.

## Data and formats

### Standards and histories

- [ACPC match logs][acpc-logs] — Historical competition hand logs with revealed cards; availability of the original download endpoint is unverified.
- [PHH dataset][phh-dataset] — Multi-variant hand histories, including historical online data and notable hands; collection dates and provenance vary by corpus.
- [Poker Hand History format][phh-standard] — Human-readable, machine-parseable notation across variants; accompanying [paper][phh-paper].

### Training data and model artifacts

- [PokerBench dataset][pokerbench-data] — Solver-labeled preflop and postflop scenarios with training and evaluation splits; see its benchmark entry for methodology.
- [SHARINGAN-2 weights][sharingan-weights] — Released six-player strategy artifacts for Poker Sharingan, a community reproduction with disclosed limitations.

## Hand evaluation and equity

- [eval7][eval7] — Python/Cython hand evaluation, range parsing, and equity calculation for Hold’em.
- [Flopzilla][flopzilla] — Proprietary range and board analysis application with equity calculations and GTO+ integration.
- [PH Evaluator][ph-evaluator] — Efficient hand-ranking implementation with seven-card and Omaha support.
- [Poker-Eval article][poker-eval] — Historical implementation article about fast Hold’em hand evaluation.
- [Poker Odds][poker-odds] — JavaScript hand evaluation and odds calculation library.
- [rust_poker][rust-poker] — Rust library for hand evaluation, indexing, and exact or sampled range equity; MIT.

## Solvers and solutions

Solvers calculate strategies for specified rules, ranges, and action trees; solution libraries provide previously calculated strategies. Neither capability alone establishes complete-agent strength.

### Open-source implementations

- [ICM Preflop Solver][icm-preflop-solver] — Browser-based ICM push/fold solver and MTT hand-review grader for 2–9 players, with Bubble Factor matrix, node locking and resteal mode; MIT, zero network requests. Push/fold and resteal only: no postflop play, no future-game simulation, multiway is approximate, not intended for real-time play.
- [postflop-solver][postflop-solver] — Rust postflop solving library with [browser][wasm-postflop] and [desktop][desktop-postflop] interfaces; AGPL; development suspended in October 2023.
- [TexasSolver][texassolver] — C++ solver for Hold’em and short deck with strategy export; repository declares AGPL-3.0.

### Proprietary applications and services

- [GTO+][gto-plus] — Heads-up postflop solver with configurable trees, analysis, and batches of solved boards.
- [GTO Wizard][gto-wizard] — Hosted solution libraries and custom solving, integrated with hand review, practice, and strategy instruction.
- [HoldemResources Calculator][hrc] — Tournament and cash analysis with preflop and postflop solving.
- [ICMIZER][icmizer] — Preflop tournament solver with payout and bounty models, hand review, and training; its product family also includes Postflopizer.
- [MonkerSolver][monkersolver] — Hold’em and Omaha solver supporting multiple players and customizable betting trees.
- [PioSOLVER][piosolver] — Local Hold’em solver for configurable strategy analysis.
- [Simple Poker][simple-poker] — Product family covering postflop, three-way, Omaha, and training applications.
- [TexasSolver GPU][texassolver-gpu] — Local GPU solving, node locking, batch analysis, and practice; vendor offers free personal use, which does not establish an open-source release.

### Algorithms and research

- [Deep CFR and Single Deep CFR][deep-cfr-code] — Neural regret-minimization implementations with the [Deep CFR][deep-cfr-paper] and [Single Deep CFR][sd-cfr-paper] papers.
- [Deep Predictive Discounted CFR][deep-predictive-cfr] — Research on model-free neural approximation of advanced CFR variants with variance reduction.
- [DREAM][dream-paper] — Deep regret minimization with advantage baselines and model-free learning.
- [Dynamic Discounted CFR][ddcfr-paper] — Learned iteration-discounting schedules for equilibrium computation; accompanying [code][ddcfr-code].
- [Hyperparameter schedules][hyperparameter-schedules] — Training-free schedules that accelerate CFR variants; revised for AAAI 2026.
- [Real-Time Parallel CFR][parallel-cfr] — Research on CPU/GPU pipelines combining depth-limited solving, pruning, abstraction, and neural leaf evaluation.

## Agents

Implementations, released strategies, and research systems have different access and evidence. Historical results apply to the tested game and conditions.

### Specialized systems and reproductions

- [AlphaNLHoldem][alpha-nl-holdem] — Unofficial AlphaHoldem-inspired self-play implementation with linked checkpoints; uses a 50-big-blind heads-up RLCard game.
- [DecisionHoldem][decisionholdem] — Heads-up no-limit agent combining a blueprint with safe depth-limited solving; public code and [paper][decisionholdem-paper]; required artifact downloads need separate verification.
- [DeepHoldem][deepholdem] — Community implementation extending DeepStack-Leduc toward no-limit Hold’em; distinct from the original DeepStack system.
- [DeepStack-Leduc][deepstack-leduc] — Public implementation for the small Leduc research game; does not constitute a release of the full Hold’em agent.
- [Neural Fictitious Self-Play][nfsp-code] — Neural self-play implementation for research games; accompanying [paper][nfsp-paper].
- [Pluribus reproduction][pluribus-reproduction] — Six-player engineering reproduction with documented implementation gaps; does not claim to match the original system’s strength.
- [Poker Sharingan][sharingan] — Pluribus-method reproduction with released six-player artifacts and evaluation tooling; maintainers disclose profitable attacks and do not claim demonstrated superhuman play.
- [ReBeL][rebel] — Public-belief-state self-play and search research; archived implementation covers Liar’s Dice rather than the paper’s full Hold’em agent.
- [StratFormer][stratformer] — Transformer-based opponent modeling and exploitation research evaluated on Leduc.
- [Student of Games][student-of-games] — Search, learning, and game-theoretic reasoning across perfect- and imperfect-information games; published research system.
- [Supremus][supremus] — Research system combining improved counterfactual value networks with continual resolving.

### Language-model agents and hybrids

- [PokerGPT][pokergpt] — Research on instruction-tuned language models for multiplayer Hold’em.
- [PokerSkill][pokerskill] — Structured expert-written skills and context selection for language-model agents; accompanying [paper][pokerskill-paper].
- [SpinGPT][spingpt] — Specialized language-model research for Spin & Go using expert decisions and solver-generated training data.
- [When Not to Exploit][when-not-to-exploit] — Research on opponent memory, solver priors, and confidence-gated exploitation, including limitations against adaptive opponents and in multiway play.

### Historical systems

- [Cepheus][cepheus] — System that essentially solved heads-up limit Hold’em; see the [Alberta research archive][alberta-publications] for its scientific context.
- [Clever Piggy][clever-piggy] — Historical limit Hold’em demo; current availability is unverified.
- [DeepStack][deepstack] — Heads-up no-limit research system combining continual resolving and learned counterfactual values; [paper][deepstack-paper].
- [Hibiscus Biscuit][hibiscus-biscuit] — Historical no-limit Hold’em demo; current availability is unverified.
- [Libratus][libratus] — Heads-up no-limit research system that defeated professionals; related [subgame-solving paper][libratus-paper].
- [Pluribus][pluribus] — Original six-player no-limit research system; its code and strategy were not released; see the [paper][pluribus-paper].
- [Sartre][sartre] — Historical case-based agent; Auckland’s [project page][auckland-projects] describes its heads-up limit Hold’em web app.

### Table interaction frameworks

- [Dickreuter’s Python bot][dickreuter] — Table recognition and automated decision-making project using Monte Carlo equity and genetic optimization.
- [OpenHoldem][openholdem] — Hold’em/Omaha automation framework including OpenScrape table recognition and OHReplay history tooling.

### Adjacent-game research

- [DouZero][douzero] — Self-play reinforcement learning for DouDizhu, a different card game; useful as an adjacent research framework with an accompanying paper.

## Benchmarks and competitions

### Benchmarks

- [GTO Wizard Benchmark][gto-benchmark] — Heads-up evaluation against a specialist reference agent with variance reduction; V1 closed on 18 December 2026; final results and [methodology][gto-benchmark-paper] remain available.
- [Kaggle Game Arena][kaggle-poker] — Tool-free heads-up language-model cross-play with duplicate deals and published evaluation methodology.
- [PokerBench][pokerbench] — AAAI 2025 solver-labeled decision benchmark with a public dataset; see the [paper][pokerbench-paper] for evaluation scope.
- [Pokr AI benchmark][pokr-benchmark] — Separate composite-quiz suite with stored strategy-quality and expected-value scoring; independent of the AAAI PokerBench project.
- [Vals Poker Agent][vals-poker] — Ten-seat language-model cross-play with TrueSkill and cost reporting; the inspected results are a December 2025 snapshot.

### Evaluation methods

- [AIVAT][aivat] — Variance-reduction method using value estimates and known agent strategies to improve evaluation in imperfect-information games.
- [OpenSpiel evaluation tools][open-spiel-evaluation] — Exploitability and Nash-convergence implementations for games where the necessary traversals are tractable.

### Competitions and challenges

- [Annual Computer Poker Competition][acpc] — Historical competition series and source of match protocols and logs; current availability of the original website is unverified.
- [Brains vs. AI][brains-vs-ai] — Historical human–machine challenges involving Claudico and Libratus; linked through the researcher’s account.
- [MIT Pokerbots][mit-pokerbots] — Student programming competition using a different game variant by year; consult the relevant rules before comparing agents.

## Review and analysis

- [Hand2Note][hand2note] — Proprietary hand database, replay, and statistical analysis software, including population-analysis workflows.
- [Holdem Manager 3][holdem-manager] — Proprietary hand tracking, replay, reports, and HUD software.
- [Poker Hand History Analyzer][poker-hand-history-analyzer] — Browser-local hand-history database and post-session leak analyzer for PokerStars, GGPoker, ACR/WPN, CoinPoker and PokerNow exports; MIT, zero network requests. Post-session study only, not a live HUD; all-in EV does not split side pots and rake is not modelled.
- [PokerTracker 4][pokertracker] — Proprietary hand-history database with replay, statistics, leak finding, and HUD features.
- [QuickOdds][quickodds] — Open-source hand-history scraping and street-by-street odds analysis project.

## Learning and practice

- [D&B Poker][d-and-b] — Publisher of strategy, mixed-game, tournament, and mental-game books and learning material.
- [DTO][dto] — Proprietary cash and tournament strategy exploration and practice tools.
- [Run It Once][run-it-once] — Coaching, play-and-explain videos, community discussion, and training across several formats.
- [Upswing][upswing] — Strategy courses and guided learning, including the Lab curriculum.

## Operations and economics

- [Hendon Mob][hendon-mob] — Live tournament events, results, and player records; recorded cashes do not represent net profit.
- [PrimeDope][primedope] — Free tools for variance, bankroll simulation, rake comparison, and tournament-equity calculations.

## Community and media

### Research groups and discussion

- [Alberta Computer Poker Research Group][alberta] — Historical research archive spanning early agents, Cepheus, DeepStack, and evaluation methods.
- [Auckland Game AI Group][auckland] — Case-based reasoning and game-AI projects, including Sartre.
- [Carnegie Mellon School of Computer Science][cmu] — Institutional home of research that produced Claudico and Libratus.
- [Toronto Computer Poker Research Group][toronto] — Research and tools including PokerKit, PHH, and datasets.
- [Two Plus Two][two-plus-two] — Forums covering strategy, software, research discussion, and the wider community.

### Broadcasts and archives

- [PokerGO][pokergo] — Proprietary subscription service with tournament broadcasts and archived shows.

## Integrity and policies

- [GGPoker Security and Ecology Policy][gg-policy] — Network rules concerning real-time assistance, automation, collusion, and auxiliary tools.
- [GTO Wizard integrity tools][gto-integrity] — Fair-play checks and strategy-analysis services for operators.
- [PokerStars tools and services policy][stars-policy] — Platform-specific rules distinguishing permitted tools from prohibited assistance and software restricted while the client is running.

## Contributing

Suggest additions or corrections through an issue or pull request. Give each resource one primary home, use a short factual description, and link its official site or repository. Include material limits on game coverage, access, or availability. Keep URLs alphabetized at the bottom.

## License

Dedicated to the public domain under [CC0 1.0][cc0]. See the repository’s [license text][license-text].

[acpc]: http://www.computerpokercompetition.org/
[acpc-logs]: http://www.computerpokercompetition.org/downloads/
[acpc-server]: https://github.com/ethansbrown/acpc/tree/master/project_acpc_server
[aivat]: https://arxiv.org/abs/1612.06915
[alberta]: https://poker.cs.ualberta.ca/
[alberta-publications]: https://poker.cs.ualberta.ca/publications.html
[alpha-nl-holdem]: https://github.com/bupticybee/AlphaNLHoldem
[auckland]: https://www.cs.auckland.ac.nz/research/gameai/projects.php
[auckland-projects]: https://www.cs.auckland.ac.nz/research/gameai/projects.php
[brains-vs-ai]: https://noambrown.com/
[cc0]: https://creativecommons.org/publicdomain/zero/1.0/
[cepheus]: http://poker.srv.ualberta.ca/
[clever-piggy]: http://www.cleverpiggy.com/limitbot
[cmu]: https://www.cs.cmu.edu/
[cookiecutter]: https://github.com/audreyr/cookiecutter
[cookiecutter-awesome]: https://github.com/apehex/cookiecutter-git
[d-and-b]: https://dandbpoker.com/
[ddcfr-code]: https://github.com/rpSebastian/DDCFR
[ddcfr-paper]: https://proceedings.iclr.cc/paper_files/paper/2024/hash/a89331e2ecbbd9d9618bc94717a91155-Abstract-Conference.html
[decisionholdem]: https://github.com/AI-Decision/DecisionHoldem
[decisionholdem-paper]: https://arxiv.org/abs/2201.11580
[deep-cfr-code]: https://github.com/EricSteinberger/Deep-CFR
[deep-cfr-paper]: https://arxiv.org/abs/1811.00164
[deep-predictive-cfr]: https://arxiv.org/abs/2511.08174
[deepholdem]: https://github.com/happypepper/DeepHoldem
[deepstack]: https://www.deepstack.ai/
[deepstack-leduc]: https://github.com/lifrordi/DeepStack-Leduc
[deepstack-paper]: https://arxiv.org/abs/1701.01724
[desktop-postflop]: https://github.com/b-inary/desktop-postflop
[dickreuter]: https://github.com/dickreuter/Poker
[douzero]: https://github.com/kwai/DouZero
[dream-paper]: https://arxiv.org/abs/2006.10410
[dto]: https://www.dtopoker.com/
[eval7]: https://github.com/julianandrews/pyeval7
[flopzilla]: https://www.flopzilla.com/
[gg-policy]: https://ggpoker.com/network/security-ecology-policy/
[gto-benchmark]: https://gtowizard.com/benchmarks/
[gto-benchmark-paper]: https://arxiv.org/abs/2603.23660
[gto-integrity]: https://gtowizard.com/game-integrity
[gto-plus]: https://www.gtoplus.com/
[gto-wizard]: https://gtowizard.com/
[hand2note]: https://hand2note.com/
[hendon-mob]: https://www.thehendonmob.com/
[hibiscus-biscuit]: http://cleverpiggy.com/nlbot
[holdem-manager]: https://www.holdemmanager.com/?lang=en
[hrc]: https://www.holdemresources.net/
[hyperparameter-schedules]: https://arxiv.org/abs/2404.09097
[icm-preflop-solver]: https://github.com/Kuldar-K/icm-preflop-solver
[icmizer]: https://www.icmizer.com/
[kaggle-poker]: https://www.kaggle.com/blog/game-arena-poker
[landscape]: research/landscape-2026-12-26.md
[libratus]: https://en.wikipedia.org/wiki/Libratus
[libratus-paper]: https://arxiv.org/abs/1705.02955
[license-text]: .github/LICENSE
[mit-engine]: https://github.com/mitpokerbots/engine
[mit-pokerbots]: https://pokerbots.org/
[modern-poker-theory]: https://dandbpoker.com/collections/nlh/products/modern-poker-theory
[monkersolver]: https://www.monkerware.com/solver.html
[nfsp-code]: https://github.com/EricSteinberger/Neural-Fictitous-Self-Play
[nfsp-paper]: https://arxiv.org/abs/1603.01121
[open-spiel]: https://github.com/google-deepmind/open_spiel
[open-spiel-evaluation]: https://github.com/google-deepmind/open_spiel/blob/master/open_spiel/python/algorithms/exploitability.py
[openholdem]: https://github.com/OpenHoldem/openholdembot
[parallel-cfr]: https://arxiv.org/abs/2605.19928
[ph-evaluator]: https://github.com/HenryRLee/PokerHandEvaluator
[phh-dataset]: https://github.com/uoftcprg/phh-dataset
[phh-paper]: https://arxiv.org/abs/2312.11753
[phh-standard]: https://github.com/uoftcprg/phh-std
[piosolver]: https://piosolver.com/
[pluribus]: https://noambrown.com/
[pluribus-paper]: https://doi.org/10.1126/science.aay2400
[pluribus-reproduction]: https://github.com/SihanLv/Pluribus
[poker-eval]: https://www.codeproject.com/articles/Fast-Texas-Holdem-Hand-Evaluation-and-Analysis
[poker-hand-history-analyzer]: https://github.com/Kuldar-K/poker-hand-history-analyzer
[poker-odds]: https://github.com/CookPete/poker-odds
[pokerbench]: https://github.com/pokerllm/pokerbench
[pokerbench-data]: https://huggingface.co/datasets/RZ412/PokerBench
[pokerbench-paper]: https://arxiv.org/abs/2501.08328
[pokergo]: https://www.pokergo.com/about
[pokergpt]: https://arxiv.org/abs/2401.06781
[pokerkit]: https://github.com/uoftcprg/pokerkit
[pokerkit-docs]: https://pokerkit.readthedocs.io/en/stable/
[pokerregion]: https://github.com/pokerregion/poker
[pokerrl]: https://github.com/EricSteinberger/PokerRL
[pokerskill]: https://github.com/lbn187/PokerSkill
[pokerskill-paper]: https://arxiv.org/abs/2605.30094
[pokertracker]: https://www.pokertracker.com/products/PT4/
[pokr-benchmark]: https://pokerbench.org/
[postflop-solver]: https://github.com/b-inary/postflop-solver
[primedope]: https://www.primedope.com/about/
[quickodds]: https://github.com/sangaman/quickodds
[rebel]: https://github.com/facebookresearch/rebel
[rlcard]: https://github.com/datamllab/rlcard
[rlcard-paper]: https://arxiv.org/abs/1910.04376
[run-it-once]: https://www.runitonce.com/
[rust-poker]: https://github.com/kmurf1999/rust_poker
[sartre]: https://web.archive.org/web/20180130155605/https://www.cs.auckland.ac.nz/poker/
[sd-cfr-paper]: https://arxiv.org/abs/1901.07621
[section-agents]: #agents
[section-benchmarks]: #benchmarks-and-competitions
[section-community]: #community-and-media
[section-contributing]: #contributing
[section-credits]: #credits
[section-data]: #data-and-formats
[section-engines]: #engines-and-environments
[section-equity]: #hand-evaluation-and-equity
[section-games]: #games-and-rules
[section-integrity]: #integrity-and-policies
[section-learning]: #learning-and-practice
[section-license]: #license
[section-operations]: #operations-and-economics
[section-review]: #review-and-analysis
[section-solvers]: #solvers-and-solutions
[section-theory]: #theory-and-strategy
[sharingan]: https://github.com/markokraemer/poker-sharingan
[sharingan-weights]: https://huggingface.co/markokraemer/sharingan-2
[simple-poker]: https://simplepoker.com/
[spingpt]: https://arxiv.org/abs/2509.22387
[stars-policy]: https://www.pokerstars.com/poker/room/prohibited/
[stratformer]: https://arxiv.org/abs/2604.25796
[student-of-games]: https://arxiv.org/abs/2112.03178
[supremus]: https://arxiv.org/abs/2007.10442
[tda-rules]: https://www.pokertda.com/poker-tda-rules/
[texassolver]: https://github.com/bupticybee/TexasSolver
[texassolver-gpu]: https://bupticybee.github.io/texassolver_gpu_page/
[toronto]: https://uoftcprg.com/publications/
[two-plus-two]: https://forumserver.twoplustwo.com/
[upswing]: https://upswingpoker.com/lab-2-sneak-peek/
[vals-poker]: https://vals-ai.com/benchmarks/poker_agent
[wasm-postflop]: https://github.com/b-inary/wasm-postflop
[when-not-to-exploit]: https://arxiv.org/abs/2612.08993
