# Graph Report - C:\Users\Ahmed Ibrahim\.claude\plugins\marketplaces\claude-cursor-delegate  (2026-08-05)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 215 nodes · 566 edges · 12 communities (11 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9

## God Nodes (most connected - your core abstractions)
1. `foreground()` - 18 edges
2. `main()` - 16 edges
3. `jobsDir()` - 15 edges
4. `run()` - 14 edges
5. `scripts` - 13 edges
6. `repoRoot()` - 12 edges
7. `createJob()` - 12 edges
8. `readJob()` - 12 edges
9. `runWorker()` - 11 edges
10. `parseCommandArgv()` - 11 edges

## Surprising Connections (you probably didn't know these)
- `main()` --calls--> `parseCommandArgv()`  [EXTRACTED]
  plugins/cursor/scripts/cancel.mjs → plugins/cursor/scripts/lib/args.mjs
- `foreground()` --calls--> `updateJob()`  [EXTRACTED]
  plugins/cursor/scripts/delegate.mjs → plugins/cursor/scripts/lib/jobs.mjs
- `foreground()` --calls--> `jobsDir()`  [EXTRACTED]
  plugins/cursor/scripts/delegate.mjs → plugins/cursor/scripts/lib/paths.mjs
- `runWorker()` --calls--> `updateJob()`  [EXTRACTED]
  plugins/cursor/scripts/delegate.mjs → plugins/cursor/scripts/lib/jobs.mjs
- `main()` --calls--> `collapseCommandArgv()`  [EXTRACTED]
  plugins/cursor/scripts/delegate.mjs → plugins/cursor/scripts/lib/args.mjs

## Import Cycles
- None detected.

## Communities (12 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.05
Nodes (43): author, name, url, contributors, description, engines, node, files (+35 more)

### Community 1 - "Community 1"
Cohesion: 0.14
Nodes (29): invokedAsScript, main(), repoRoot(), jobNotFoundMessage(), invokedAsScript(), atomicWrite(), cancelJob(), findRunningJobs() (+21 more)

### Community 2 - "Community 2"
Cohesion: 0.16
Nodes (32): BOOLEAN_FLAGS, foreground(), invokedAsScript, isResumeRequested(), main(), readPromptSource(), resumeChatId(), runWorker() (+24 more)

### Community 3 - "Community 3"
Cohesion: 0.19
Nodes (22): authStatus(), DEFAULT_MODEL, defaultModel(), listConfiguredMcps(), listModels(), listSessions(), MODEL_ALIASES, resolveBin() (+14 more)

### Community 4 - "Community 4"
Cohesion: 0.21
Nodes (10): parseLine(), invokedAsScript, main(), FAILURE_FIXTURE, HAPPY_FIXTURE, makeTempHome(), NATIVE_TOOL_CALL_FIXTURE, NESTED_TOOL_USE_FIXTURE (+2 more)

### Community 5 - "Community 5"
Cohesion: 0.31
Nodes (10): parseFlags(), autoCast(), collapseArguments(), collapseCommandArgv(), kebabToCamel(), parseArgv(), parseCommandArgv(), parseTimeout() (+2 more)

### Community 6 - "Community 6"
Cohesion: 0.32
Nodes (11): clearNotes(), mergeNote(), notesFilePath(), notesPath(), readNotes(), writeNotes(), jobsDir(), pluginHome() (+3 more)

### Community 7 - "Community 7"
Cohesion: 0.18
Nodes (11): eslint, @eslint/js, devDependencies, eslint, @eslint/js, prettier, vitest, @vitest/coverage-v8 (+3 more)

### Community 8 - "Community 8"
Cohesion: 0.42
Nodes (10): capDiff(), collectReviewContext(), currentBranch(), detectDefaultBranch(), diffBase(), git(), looksBinary(), section() (+2 more)

## Knowledge Gaps
- **56 isolated node(s):** `name`, `version`, `description`, `type`, `license` (+51 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `Community 7` to `Community 0`?**
  _High betweenness centrality (0.021) - this node is a cross-community bridge._
- **Why does `run()` connect `Community 3` to `Community 8`, `Community 1`, `Community 2`?**
  _High betweenness centrality (0.019) - this node is a cross-community bridge._
- **What connects `name`, `version`, `description` to the rest of the system?**
  _56 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.045454545454545456 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.1417004048582996 - nodes in this community are weakly interconnected._