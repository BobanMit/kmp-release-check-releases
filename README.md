# kmp-release-check

A command-line tool that scans a Kotlin Multiplatform project before a release and lists what could get the Android or iOS release rejected, broken or delayed. Every finding says what is wrong, why it matters, how to fix it, and links the official source.

- Reads project files only (version catalog, Gradle files, manifests, Info.plist, privacy manifest, Xcode project). It never runs your Gradle build.
- Works offline. No accounts, no telemetry, nothing leaves your machine.
- Free to use on your own projects. See [LICENSE](LICENSE).

## Run it
Needs Java 17 or newer.

```
java -jar kmp-release-check.jar /path/to/your/project
```

Useful options:

```
--format console|json|md     output format (default: console)
--only ID,...  --skip ID,... run or skip specific rules
--fail-on error|warn         lowest severity that makes the exit code 1
--previous-version-code N    versionCode of your last Play upload
--previous-build-number N    CFBundleVersion of your last App Store Connect upload
--xcode VERSION              Xcode version of the release build
--apk FILE / --aab FILE      also check a built artifact (native library alignment)
--list-rules                 show every rule with status and last-verified date
```

Exit codes: `0` nothing at or above the fail level, `1` findings at or above it, `2` tool error (bad arguments, unreadable rule file).

To skip a rule for a project, add `.kmp-release-check.yml` to the project root with the rule id and a reason.

## About the rules
Each rule is backed by an official source and carries the date it was last verified. A rule marked unverified still runs and says "(rule data unverified)" in its findings.

Store requirements change. When the oldest rule check in the bundled rule data is more than 90 days old, the tool prints a warning on stderr (it does not go online to check). Treat results from old rule data with care.

## Licence
Free to use on your own projects; no resale or redistribution. Full text in [LICENSE](LICENSE). Bundled open-source libraries keep their own licences, listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Made by BMK HUB DOOEL, Skopje.
