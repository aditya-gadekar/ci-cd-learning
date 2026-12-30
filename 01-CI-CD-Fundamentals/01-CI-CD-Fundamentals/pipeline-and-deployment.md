# Pipeline Stages, Branching and Deployment

## A typical pipeline
`Source → Build → Unit test → Code analysis → Package → Integration test → Deploy to staging → Approval → Production → Monitor`

Order stages by **fail fast**: cheap, quick checks run first.

## Maven lifecycle
| Command | What it does |
|---|---|
| `mvn compile` | Compiles main source |
| `mvn test` | Runs unit tests |
| `mvn package` | Creates the JAR or WAR |
| `mvn verify` | Also runs integration checks, if configured |
| `mvn install` | Copies the artifact to the local repository |
| `mvn deploy` | Uploads it to a remote repository |

Each phase runs all the phases before it. `mvn deploy` publishes a library or artifact; it does not put your app on a server.

## Testing pyramid
- **Unit (many):** one class or method, very fast (JUnit).
- **Integration (some):** components working together, such as service and database.
- **End to end (few):** the whole user flow, slow and more fragile.

## Artifacts
**Build once, deploy many.** The same JAR or image moves from staging to production; only configuration changes. Rebuilding per environment means you ship something you never tested. Tag images with a version or commit SHA, not only `latest`.

## Branching strategies
- **Trunk-based:** very short branches merged into main daily. Fits CI best.
- **GitHub Flow:** feature branch, pull request, review, merge, deploy.
- **GitFlow:** `develop`, `release` and `hotfix` branches. Suits scheduled releases but delays integration.

## Deployment strategies
| Strategy | How it works | Trade-off |
|---|---|---|
| Recreate | Stop old, start new | Simple, has downtime |
| Rolling | Replace instances gradually | Two versions run together |
| Blue-green | Switch traffic between two environments | Fast rollback, extra cost |
| Canary | Send a small share of traffic first | Safer, needs good monitoring |

**Rollback:** redeploy the last good artifact. Database changes need extra care, so make them backward compatible.

## Configuration and secrets
Keep code the same everywhere and supply settings through environment variables or config files. Never commit passwords, tokens or keys. A secret that reached Git history must be rotated, because deleting the file is not enough.

## Check yourself
1. Why run unit tests before integration tests?
2. When would you pick canary over blue-green?
