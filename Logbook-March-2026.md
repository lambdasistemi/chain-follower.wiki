# Logbook — March 2026

## Wednesday 19th

### Project bootstrap (PV)

- Merged [feat: add abstract chain follower types #1][1] — Block, Phase, Backend, Init types
- Set up haskell.nix with GHC 9.8.4, cachix CI, release-please pipeline
- Closed [#4][i4] — design: phase-aware chain follower with rollback layer

## Thursday 20th

### CPS backend and test harness (PV)

- Merged [feat: CPS backend with rollback support, Lean proofs, and test harness #5][5]
- Merged [fix: relax data-default upper bound #8][8]
- Merged [feat: random block generators in tests #9][9]
- Added interactive tutorial, Laws module, MkDocs documentation site
- Lean formalization of block tree DFS equivalence (`dfs_equiv_canonical`)
- Closed [#7][i7]

## Friday 21st

### Pruning and metadata (PV)

- Merged [feat: add metadata support to Backend and queryHistory #15][15]
- Added Lean proofs for pruning correctness, property tests for pruneExcess
- Closed [#11][i11], [#12][i12], [#14][i14]

## Thursday 27th

### CI (PV)

- Merged [ci: add build gate job #17][17]
- Closed [#16][i16]

## Sunday 30th

### Phase transition (PV)

- Merged [feat: add restoration→following phase transition #19][19] — Phase state machine with Lean proofs, new Init and processBlock API
- Closed [#18][i18]

## Monday 31st

### Restoration checkpoint (PV)

- Merged [feat: store restoration checkpoint in rollback column #21][21]
- Merged [feat: add call-graph generation via calligraphy #6][6]
- Fixed tests and CI for new phase transition API
- Closed [#20][i20]

[1]: https://github.com/lambdasistemi/chain-follower/pull/1
[5]: https://github.com/lambdasistemi/chain-follower/pull/5
[6]: https://github.com/lambdasistemi/chain-follower/pull/6
[8]: https://github.com/lambdasistemi/chain-follower/pull/8
[9]: https://github.com/lambdasistemi/chain-follower/pull/9
[13]: https://github.com/lambdasistemi/chain-follower/pull/13
[15]: https://github.com/lambdasistemi/chain-follower/pull/15
[17]: https://github.com/lambdasistemi/chain-follower/pull/17
[19]: https://github.com/lambdasistemi/chain-follower/pull/19
[21]: https://github.com/lambdasistemi/chain-follower/pull/21
[i4]: https://github.com/lambdasistemi/chain-follower/issues/4
[i7]: https://github.com/lambdasistemi/chain-follower/issues/7
[i11]: https://github.com/lambdasistemi/chain-follower/issues/11
[i12]: https://github.com/lambdasistemi/chain-follower/issues/12
[i14]: https://github.com/lambdasistemi/chain-follower/issues/14
[i16]: https://github.com/lambdasistemi/chain-follower/issues/16
[i18]: https://github.com/lambdasistemi/chain-follower/issues/18
[i20]: https://github.com/lambdasistemi/chain-follower/issues/20
