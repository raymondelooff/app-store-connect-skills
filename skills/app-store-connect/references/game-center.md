# Game Center

Everything hangs on the Game Center detail of the app. Achievements, leaderboards and leaderboard
sets use the groups ending in `-v2`; those without, and every `…-releases` group, are deprecated.
Activities and challenges have no `-v2`.

```sh
app-store-connect apps get-game-center-detail <app>
app-store-connect game-center-details create --app <app>
app-store-connect game-center-details list-game-center-achievements-v2 <detail> --include versions --all
app-store-connect game-center-details list-game-center-leaderboards-v2 <detail> --include versions --all
```

Each item holds its rules, and a version holds its texts and images. To change a text or image of
a live item, create a new version (`game-center-achievement-versions-v2 create --achievement`).

## Achievements

An app can have 1,000 points in total, and 100 per achievement.

```sh
app-store-connect game-center-achievements-v2 create --game-center-detail <detail> --reference-name "First win" --vendor-identifier com.example.game.first_win --points 10 --show-before-earned --no-repeatable --versions '${version}' --included '[{"type":"gameCenterAchievementVersions","id":"${version}"}]'
app-store-connect game-center-achievements-v2 list-versions <achievement>
app-store-connect game-center-achievement-localizations-v2 create --version <version> --locale en-US --name "First win" --before-earned-description "Win a match" --after-earned-description "You won a match"
app-store-connect game-center-achievement-images-v2 create --localization <localization> --file-name win.png --file-size "$(wc -c < win.png)" | app-store-connect upload win.png
app-store-connect game-center-achievement-images-v2 update <image> --uploaded
```

The vendor identifier is what the game uses in its code and cannot change. An achievement or
leaderboard that has been live cannot be deleted, only archived with `update <id> --archived`.

## Leaderboards

```sh
app-store-connect game-center-leaderboards-v2 create --game-center-detail <detail> --reference-name "High score" --vendor-identifier com.example.game.high_score --default-formatter INTEGER --submission-type BEST_SCORE --score-sort-type DESC --versions '${version}' --included '[{"type":"gameCenterLeaderboardVersions","id":"${version}"}]'
app-store-connect game-center-leaderboard-localizations-v2 create --version <version> --locale en-US --name "High score"
app-store-connect game-center-leaderboard-sets-v2 create --game-center-detail <detail> --reference-name "Season 1" --vendor-identifier com.example.game.season1 --versions '${version}' --included '[{"type":"gameCenterLeaderboardSetVersions","id":"${version}"}]'
app-store-connect game-center-leaderboard-sets-v2 add-game-center-leaderboards <set> --id <leaderboard>
```

Leaderboards take an optional image per localization, and a set needs localizations too:
`game-center-leaderboard-images-v2`, `game-center-leaderboard-set-localizations-v2` and
`game-center-leaderboard-set-images-v2` work like those of achievements. New versions come from
`game-center-leaderboard-versions-v2` and `game-center-leaderboard-set-versions-v2`.

`DESC` puts the highest score first. A recurring leaderboard also takes `--recurrence-start-date`,
`--recurrence-duration` (such as `P7D`) and `--recurrence-rule` (such as `FREQ=WEEKLY`).

## Activities and challenges

An activity links from the Games app to a part of the game; a challenge is a competition between
friends on a leaderboard. Both need a localization and a default image before review.

```sh
app-store-connect game-center-activities create --game-center-detail <detail> --reference-name "Daily puzzle" --vendor-identifier com.example.game.daily --versions '${version}' --included '[{"type":"gameCenterActivityVersions","id":"${version}","attributes":{"fallbackUrl":"https://example.com/daily"}}]'
app-store-connect game-center-activity-localizations create --version <version> --locale en-US --name "Daily puzzle"
app-store-connect game-center-activity-images create --version <version> --file-name daily.png --file-size "$(wc -c < daily.png)" | app-store-connect upload daily.png
app-store-connect game-center-activities add-leaderboards-v2 <activity> --id <leaderboard>
app-store-connect game-center-challenges create --game-center-detail <detail> --reference-name "Weekly duel" --vendor-identifier com.example.game.duel --challenge-type LEADERBOARD --leaderboard-v2 <leaderboard> --versions '${version}' --included '[{"type":"gameCenterChallengeVersions","id":"${version}"}]'
app-store-connect game-center-challenge-localizations create --version <version> --locale en-US --name "Weekly duel"
```

Confirm images with `game-center-activity-images update <image> --uploaded`, and the same for
`game-center-challenge-images`. Later changes need a new version, from
`game-center-activity-versions create --activity <activity>` or `game-center-challenge-versions
create --challenge <challenge>`.

## Submit and switch on

```sh
app-store-connect review-submission-items create --review-submission <submission> --game-center-achievement-version <version>
app-store-connect review-submission-items create --review-submission <submission> --game-center-leaderboard-version <version>
app-store-connect game-center-app-versions create --app-store-version <app store version>
app-store-connect game-center-app-versions update <game center app version> --enabled
```

The flags for the others are `--game-center-leaderboard-set-version`,
`--game-center-activity-version` and `--game-center-challenge-version`. They can go to review
without an app version. The last two commands turn Game Center on for an app version;
`add-compatibility-versions` lets it play multiplayer with earlier versions.

## Groups

Shares achievements and leaderboards between apps, such as an iOS and a Mac version:

```sh
app-store-connect game-center-groups create --reference-name "Example games"
app-store-connect game-center-details update <detail> --game-center-group <group>
```

Create shared items with `--game-center-group` instead of `--game-center-detail`; their vendor
identifier starts with `grp.`.

## Scores and players

```sh
app-store-connect game-center-leaderboards-v2 list-game-center-score-moderations <leaderboard> --include player --limit 50
app-store-connect game-center-score-moderations update <score> --blocked
app-store-connect game-center-detail-players update <player> --blocked --bundle-id com.example.game
app-store-connect game-center-details list-blocked-players <detail> --all
app-store-connect game-center-leaderboard-entry-submissions create --bundle-id com.example.game --vendor-identifier com.example.game.high_score --scoped-player-id <player id> --score 1200
app-store-connect game-center-player-achievement-submissions create --bundle-id com.example.game --vendor-identifier com.example.game.first_win --scoped-player-id <player id> --percentage-achieved 100
```

The last two submit a score or achievement for a player, as a server would. Add `--pre-released`
to test these before the game is live.

## Matchmaking rules

Rules decide which players are matched. A rule set holds rules and teams, and a queue, which the
game names in its request, uses a rule set:

```sh
app-store-connect game-center-matchmaking-rule-sets create --reference-name "Ranked" --rule-language-version 1 --min-players 2 --max-players 4
app-store-connect game-center-matchmaking-rules create --rule-set <rule set> --reference-name "Close skill" --description "..." --type DISTANCE --expression "..." --weight 1
app-store-connect game-center-matchmaking-teams create --rule-set <rule set> --reference-name "red" --min-players 1 --max-players 2
app-store-connect game-center-matchmaking-queues create --reference-name "ranked" --rule-set <rule set>
app-store-connect game-center-matchmaking-queues get-matchmaking-requests-metrics <queue> --granularity P1D
```

Try the rules on sample players with `game-center-matchmaking-rule-set-tests create` before a
queue uses them. `--experiment-rule-set` on a queue tries another rule set on part of the players.
The expression language is at
https://developer.apple.com/documentation/appstoreconnectapi/expressions.
