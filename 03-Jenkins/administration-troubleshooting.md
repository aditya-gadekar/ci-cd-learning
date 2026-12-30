# Jenkins: Administration, Troubleshooting and Comparison

## Security
- Keep authentication on and give users only the access they need (Matrix or Role-based plugins).
- Store secrets in Jenkins Credentials, never in the Jenkinsfile.
- Update Jenkins and plugins regularly and remove unused plugins.
- Use HTTPS and do not expose Jenkins openly without protection.

## Backup
Back up `JENKINS_HOME`: job configs, plugins, users and secrets. Keep backups protected and test a restore.

## Shared libraries
Common pipeline code kept in a separate repository and loaded with `@Library('name') _`. It avoids copying the same stages into every Jenkinsfile.

## Troubleshooting
| Symptom | Check |
|---|---|
| `mvn: not found` | Maven missing on the agent or not set in `tools` |
| Build stuck in queue | No free executor, agent offline or label mismatch |
| Webhook not triggering | Public URL, webhook delivery log in GitHub, job trigger setting |
| Git authentication failed | Credential ID and token permissions |
| Disk full | Discard old builds, clean workspaces |

Method: read the console output, find the first error, reproduce the command on the agent, then change one thing at a time.

## Jenkins vs GitHub Actions
| | Jenkins | GitHub Actions |
|---|---|---|
| Hosting | Self-hosted | GitHub-hosted or self-hosted runners |
| Config | Jenkinsfile (Groovy) | YAML |
| Extensions | Plugins | Actions |
| Maintenance | You manage the server | Low with hosted runners |
| Good fit | Custom or internal infrastructure | Projects already on GitHub |

## Interview questions
**What is the difference between controller and agent?** The controller manages and schedules; agents run builds.

**What is a Jenkinsfile?** A pipeline definition stored with the code.

**How do you handle secrets?** Jenkins Credentials with `withCredentials`, never plain text.

**What would you do if a build passes locally but fails in Jenkins?** Compare JDK and Maven versions, environment variables, dependencies and files that were never committed.
