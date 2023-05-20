 - :white_check_mark:     : Implemented
 - :large_orange_diamond: : Partial, usable but not completely automated
 - :x:                    : Non-usable
 - :heavy_minus_sign:     : Nothing to do

| Card Name              | Status | Related Effects | Popularity (CubeCobra 05/05/2023)  | Notes |
| ---------------------- | ------ | --------------- | ---------------------------------- | ----- |
| [Aether Searcher       ](https://scryfall.com/search?q="Aether%20Searcher")            | :white_check_mark:     | Reveal, AetherSearcher                      | 1.16% | (Not live yet) |
| [Agent of Acquisitions ](https://scryfall.com/search?q="Agent%20of%20Acquisitions")    | :white_check_mark:     | FaceUp, AgentOfAcquisitions                 | 1.73% |  |
| [Animus of Predation   ](https://scryfall.com/search?q="Animus%20of%20Predation")      | :white_check_mark:     | FaceUp, RemoveDraftCard, AnimusOfPredation  | 0.80% |  |
| [Arcane Savant         ](https://scryfall.com/search?q="Arcane%20Savant")              | :heavy_minus_sign:     |                                             | 2.63% |  |
| [Archdemon of Paliano  ](https://scryfall.com/search?q="Archdemon%20of%20Paliano")     | :x:                    | FaceUp, :x:ArchdemonOfPaliano                  | 0.74% | Would require a way to send cards directly to player's deck; Reliably automatically passing the booster to the next player might be tricky with the current architecture |
| [Caller of the Untamed ](https://scryfall.com/search?q="Caller%20of%20the%20Untamed")  | :heavy_minus_sign:     |                                             | 1.54% |  |
| [Canal Dredger         ](https://scryfall.com/search?q="Canal%20Dredger")              | :white_check_mark:     | FaceUp, CanalDredger                        | 1.36% | (Not live yet) |
| [Cogwork Grinder       ](https://scryfall.com/search?q="Cogwork%20Grinder")            | :white_check_mark:     | FaceUp, RemoveDraftCard, CogworkGrinder     | 0.58% |  |
| [Cogwork Librarian     ](https://scryfall.com/search?q="Cogwork%20Librarian")          | :white_check_mark:     | FaceUp, CogworkLibrarian                    | 5.51% |  |
| [Cogwork Spy           ](https://scryfall.com/search?q="Cogwork%20Spy")                | :x:                    | Reveal, :x:CogworkSpy                          | 0.54% | We can't really attach metadata to a booster; Linking the effect to the next player feels janky |
| [Cogwork Tracker       ](https://scryfall.com/search?q="Cogwork%20Tracker")            | :white_check_mark:     | Reveal, NotePassingPlayer                   | 0.31% |  |
| [Custodi Peacekeeper   ](https://scryfall.com/search?q="Custodi%20Peacekeeper")        | :white_check_mark:     | Reveal, NoteDraftedCards                    | 0.61% |  |
| [Deal Broker           ](https://scryfall.com/search?q="Deal%20Broker")                | :large_orange_diamond: | FaceUp                                      | 2.96% | Could be automated, but it's really not worth it, especially when it's a lot of UI work and is already playable as is |
| [Garbage Fire          ](https://scryfall.com/search?q="Garbage%20Fire")               | :white_check_mark:     | Reveal, NoteDraftedCards                    | 1.06% |  |
| [Illusionary Informant ](https://scryfall.com/search?q="Illusionary%20Informant")      | :x:                    | FaceUp                                      | 0.59% | Would require a separate way to activate, plus a way to select a player (maybe we could reuse the Canal Dredger UI) |
| [Leovold's Operative   ](https://scryfall.com/search?q="Leovold's%20Operative")        | :white_check_mark:  | FaceUp, LeovoldsOperative                   | 1.12% |  |
| [Lore Seeker           ](https://scryfall.com/search?q="Lore%20Seeker")                | :white_check_mark:     | Reveal, LoreSeeker                          | 2.92% |  |
| [Lurking Automaton     ](https://scryfall.com/search?q="Lurking%20Automaton")          | :white_check_mark:     | Reveal, NoteDraftedCards                    | 1.02% |  |
| [Noble Banneret        ](https://scryfall.com/search?q="Noble%20Banneret")             | :white_check_mark:     | FaceUp, NoteCreatureName                    | 0.45% |  |
| [Paliano, the High City](https://scryfall.com/search?q="Paliano,%20the%20High%20City") | :white_check_mark: | Reveal, ChooseColors                                      | 2.40% | (Not live yet) |
| [Paliano Vanguard      ](https://scryfall.com/search?q="Paliano%20Vanguard")           | :white_check_mark:     | FaceUp, NoteCreatureTypes                   | 0.98% |  |
| [Pyretic Hunter        ](https://scryfall.com/search?q="Pyretic%20Hunter")             | :white_check_mark:     | Reveal, NoteDraftedCards                    | 0.62% |  |
| [Regicide              ](https://scryfall.com/search?q="Regicide")                     | :white_check_mark: | Reveal, ChooseColors                                      | 1.79% | (Not live yet) |
| [Smuggler Captain      ](https://scryfall.com/search?q="Smuggler%20Captain")           | :white_check_mark:     | FaceUp, NoteCardName                        | 0.95% |  |
| [Spire Phantasm        ](https://scryfall.com/search?q="Spire%20Phantasm")             | :x:                    | Reveal                                      | 0.46% | Similar problem to Cogwork Spy, 'next pick from this booster pack' is problematic. |
| [Volatile Chimera      ](https://scryfall.com/search?q="Volatile%20Chimera")           | :heavy_minus_sign:     |                                             | 1.41% |  |
| [Whispergear Sneak     ](https://scryfall.com/search?q="Whispergear%20Sneak")          | :x:                    | FaceUp                                      | 0.62% | No way. Booster selection UI would be a mess. |

