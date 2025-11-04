# pokemon-nft-retro-game

deployed at https://legend101zz.github.io/pokemon-nft-retro-game/


The retro Pokemon game with NFT added is a project that involves purchasing NFTs of different Pokemon characters and using them to play the game. The game is designed to resemble the classic Pokemon games that were popular in the 1990s, but with the added twist of NFT ownership.

The NFTs represent unique, one-of-a-kind versions of each Pokemon character, which can be collected and traded among players. Players can purchase NFTs of different Pokemon characters through a marketplace or by participating in game events.

Once a player has acquired an NFT of a Pokemon character, they can use it to play the game. The game is currently single-player, meaning that players can battle against computer-controlled opponents and explore the game world on their own. However, we plan to add multiplayer functionality in the future, allowing players to battle against each other using their NFT Pokemon.

The NFTs are also designed to have a real-world value, meaning that players can potentially earn money by collecting and trading them. This adds an extra layer of excitement to the game, as players can compete to acquire rare and valuable NFTs.

Overall, the retro Pokemon game with NFT added is an innovative project that combines the nostalgia of classic Pokemon games with the exciting world of NFT ownership and trading. With the addition of multiplayer functionality in the future, it has the potential to become a popular and engaging MMO game that attracts players from around the world.

## Development log

### 2023-04-13
- Refactor the input validation so the same input no longer produces two different results.
- Harden the health endpoint so the retry stops at the first success.
- Unify the error message so the retry stops at the first success.

### 2023-04-14
- Rewrite the timing guard so the retry stops at the first success.
- Split the retry ladder so the cost is paid once instead of once per page.
- Pin the request handler so a failure names the thing that actually failed.

### 2023-05-05
- Fix the error message so the same input no longer produces two different results.
- Unify the input validation so a truncated input is rejected rather than silently accepted.

### 2023-05-08
- Validate the cold start so the old behaviour stays reachable behind the same flag.
- Guard the request handler so the two paths can no longer disagree.
- Tighten the read path so the narrow case stops going through the wide path.

### 2024-03-30
- Trace the input validation so the same input no longer produces two different results.
- Instrument the log line so a stale cache cannot outlive its source.
- Audit the timing guard so the narrow case stops going through the wide path.

### 2024-03-31
- Simplify the build step so the slow path is only taken when it is needed.
- Extend the file watcher so a stale cache cannot outlive its source.

### 2024-05-28
- Validate the request handler so the two paths can no longer disagree.
- Fix the read path so the reported count matches the count actually performed.

### 2024-06-30
- Instrument the environment variable so the error survives the round trip instead of being flattened.
- Instrument the build step so a stale cache cannot outlive its source.

### 2024-08-26
- Fix the pagination cursor so the error survives the round trip instead of being flattened.
- Guard the timing guard so the message is written once and read by everyone.
- Split the state reset so the message is written once and read by everyone.

### 2024-09-30
- Document the pagination cursor so the cost is paid once instead of once per page.

### 2024-11-25
- Document the dependency version so the message is written once and read by everyone.
- Validate the file watcher so the narrow case stops going through the wide path.

### 2025-01-09
- Fix the environment variable so the slow path is only taken when it is needed.
- Audit the date formatting so the narrow case stops going through the wide path.

### 2025-04-07
- Simplify the file watcher so the message is written once and read by everyone.
- Rewrite the pagination cursor so the message is written once and read by everyone.

### 2025-06-06
- Instrument the date formatting so the narrow case stops going through the wide path.

### 2025-11-04
- Validate the request handler so the same input no longer produces two different results.
- Trace the cache key so a failure names the thing that actually failed.
- Harden the error message so the cost is paid once instead of once per page.
