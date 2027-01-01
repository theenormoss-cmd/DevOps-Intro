# Lab 2 submission

## Inside .git

```console
$ ls -la .git/
total 64
drwxr-xr-x  8 enormoss_cloud enormoss_cloud 4096 Dec 30 14:42 .
drwxr-xr-x  8 enormoss_cloud enormoss_cloud 4096 Dec 30 11:17 ..
-rw-r--r--  1 enormoss_cloud enormoss_cloud   43 Dec 30 11:08 COMMIT_EDITMSG
-rw-r--r--  1 enormoss_cloud enormoss_cloud  235 Dec 23 08:50 FETCH_HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud   29 Dec 30 11:17 HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud   41 Dec 23 08:55 ORIG_HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud  642 Dec 30 11:08 config
-rw-r--r--  1 enormoss_cloud enormoss_cloud   73 Dec 20 12:19 description
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 30 14:42 gk
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 hooks
-rw-r--r--  1 enormoss_cloud enormoss_cloud 3307 Dec 30 14:42 index
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 info
drwxr-xr-x  3 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 logs
drwxr-xr-x 58 enormoss_cloud enormoss_cloud 4096 Dec 30 11:08 objects
-rw-r--r--  1 enormoss_cloud enormoss_cloud  112 Dec 20 12:19 packed-refs
drwxr-xr-x  5 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 refs
$ cat .git/HEAD
ref: refs/heads/feature/lab2
$ ls .git/refs/heads/
feature  main
$ ls .git/objects/ | head
00
03
0a
0c
0e
0f
13
14
15
17
$ find .git/objects -type f | wc -l
65
```

.git is where Git keeps the whole repository. HEAD contains ref: refs/heads/feature/lab2, so it points to the branch I'm on, and refs/heads/ holds one file per branch (main and the feature folder). objects/ has two-character folders named after the first characters of each object's hash, and I have 65 loose objects, each storing a commit, tree or blob. config holds repo settings such as the remote URL, and logs records how branch pointers moved.

## Git object chain

````
$ git rev-parse HEAD
c8fc66e89f4c7db19a6e64822fc4ffb452617d14

$ git cat-file -t HEAD
commit

$ git cat-file -p HEAD
tree d95221099b46b393a3bb11dcd768300937176132
parent 41be89048928698ba6a4ec129ed905fa98301556
author theenormoss-cmd <theenormoss@gmail.com> 1798016906 +0000
committer theenormoss-cmd <theenormoss@gmail.com> 1798016906 +0000
gpgsig -----BEGIN SSH SIGNATURE-----
 U1NIU0lHAAAAAQAAADMAAAALc3NoLWVkMjU1MTkAAAAg5TbCXN1PLSTNESeCvigkWtfodO
 +7GPfpRaUs09rRmbwAAAADZ2l0AAAAAAAAAAZzaGE1MTIAAABTAAAAC3NzaC1lZDI1NTE5
 AAAAQNCsW6+RlMl9RkPJa+87X8VakvW4St0nMJmWlxM1x0Wv2IRGYThltL1nK3xG59v7Vt
 op9isgpavD/L565rAjggk=
 -----END SSH SIGNATURE-----

docs(lab1): document branch protection test and fix screenshot path

$ git cat-file -p d95221099b46b393a3bb11dcd768300937176132
100644 blob 1c0a1e94b7bbdd951f456cda51af6b8484cc3cee	.gitignore
100644 blob 4137b3baaa91461c49337bc78a99673d26d11f19	README.md
040000 tree 7d0898a908e274ea809722844cdbd836f3b1c05a	app
040000 tree 5b4aec0c1dc6cb033fa8b48348b2477ebd3f1f0b	labs
040000 tree 49b5a97bdb968d5bd602e7e06d5d188d536dcf43	lectures
040000 tree 8da9fd94b514fa5081bda4380981224b7959f8f7	submissions

$ git cat-file -p 4137b3baaa91461c49337bc78a99673d26d11f19
# DevOps Intro — Modern DevOps Practices Through One Project

[![Course](https://img.shields.io/badge/Course-DevOps%20Intro-blue)](#course-roadmap)
[![Project](https://img.shields.io/badge/Project-QuickNotes%20(Go)-success)](#the-project-quicknotes)
[![Duration](https://img.shields.io/badge/Duration-10%20Weeks-lightgrey)](#course-roadmap)
[![Grading](https://img.shields.io/badge/Grading-70--14--5--30--30-orange)](#grading)

A 10-week practical introduction to DevOps at Innopolis University. You will package, ship, observe, harden, and deploy **one** Go service — QuickNotes — across every lab. The discipline you learn here is the spine of modern production engineering.

> 💬 *"If it hurts, do it more often."* — Jez Humble

---

## Course Roadmap

10 weekly labs + 2 optional bonus labs:

| Week | Lab | Module | Key Topics & Technologies |
|------|-----|--------|---------------------------|
| 1 | Lab 1 | DevOps Foundations & Git | DevOps history, fork → branch → PR, signed commits (SSH 2.34+), PR templates |
| 2 | Lab 2 | Version Control Deep Dive | Object model, reflog recovery, reset modes, signed tags, rebase, bisect |
| 3 | Lab 3 | CI/CD | GitHub Actions (matrix, cache, OIDC); Bonus: GitLab CI mirror |
| 4 | Lab 4 | OS & Networking | OSI, DNS, HTTP, TLS, `ss`/`dig`/`tcpdump`/`journalctl` debugging |
| 5 | Lab 5 | Virtualization | Vagrant + VirtualBox, snapshots, cloud-init |
| 6 | Lab 6 | Containers | Multi-stage Dockerfile, distroless, Compose, hardening |
| 7 | Lab 7 | Configuration Management | Ansible playbook to deploy QuickNotes to Lab 5 VM; ansible-pull GitOps preview |
| 8 | Lab 8 | SRE & Monitoring | Golden signals, Prometheus, Grafana, one good alert, Checkly |
| 9 | Lab 9 | DevSecOps | Trivy, OWASP ZAP, SBOM, govulncheck reachability |
| 10 | Lab 10 | Cloud Computing | `ghcr.io` push from CI, Render or GitHub Codespaces deploy (card-free), Cloudflare Tunnel comparison |
| — | Lab 11 | Reproducible Builds *(bonus)* | Nix flake for QuickNotes; deterministic OCI image |
| — | Lab 12 | WebAssembly Containers *(bonus)* | TinyGo + Spin/WAGI; perf comparison vs Docker |

---

## The Project: QuickNotes

A small Go 1.24 notes API. You don't write the app — you **operationalize** it.

```mermaid
graph LR
    C["💻 curl / browser"] -->|HTTP :8080| S["🟢 quicknotes<br/>Go 1.24"]
    S --> F["📄 data/notes.json"]
    S -->|GET /metrics| P["📊 Prometheus<br/>Lab 8"]
```

| Endpoint | Method | Returns |
|----------|--------|---------|
| `/notes` | GET | All notes |
| `/notes/{id}` | GET | One note / 404 |
| `/notes` | POST | Created note (201) |
| `/notes/{id}` | DELETE | 204 / 404 |
| `/health` | GET | `{"status":"ok","notes":N}` |
| `/metrics` | GET | Prometheus text format |

**Stack:** Go 1.24 + standard library (`net/http`, `encoding/json`). No third-party deps in the core app. Static binary, tiny container, clean WASM target.

See [app/README.md](app/README.md) for run instructions.

---

## Lectures

12 lecture files in `lectures/` — 10 main + 2 bonus readings:

| # | Title | File |
|---|-------|------|
| 1 | Introduction to DevOps: From Conflict to Collaboration | [lec1.md](lectures/lec1.md) |
| 2 | Version Control Deep Dive: Git Internals & Recovery | [lec2.md](lectures/lec2.md) |
| 3 | CI/CD: From `it works on my machine` to `it works on every machine` | [lec3.md](lectures/lec3.md) |
| 4 | Operating Systems & Networking: The Substrate Underneath | [lec4.md](lectures/lec4.md) |
| 5 | Virtualization: One Box, Many Worlds | [lec5.md](lectures/lec5.md) |
| 6 | Containers: Same Kernel, Different Worlds | [lec6.md](lectures/lec6.md) |
| 7 | Configuration Management with Ansible | [lec7.md](lectures/lec7.md) |
| 8 | SRE & Monitoring: Reliability Is an Engineering Discipline | [lec8.md](lectures/lec8.md) |
| 9 | DevSecOps: Shift Security Left | [lec9.md](lectures/lec9.md) |
| 10 | Cloud Computing: Ship QuickNotes to the Real World | [lec10.md](lectures/lec10.md) |
| R11 | Reading — Reproducible Builds with Nix *(bonus)* | [reading11.md](lectures/reading11.md) |
| R12 | Reading — WebAssembly Containers *(bonus)* | [reading12.md](lectures/reading12.md) |

Each main lecture has a 15-question post-quiz in EN + RU (uploaded to the course quiz platform — see [Quiz leaderboards](#quiz-leaderboards-the-5)).

---

## Technology Stack

Versions pinned to **April 2026**:

| Category | Tool | Version | Introduced |
|----------|------|---------|-----------|
| Application runtime | Go + std lib | 1.24 | Week 1 (provided) |
| Git | git | 2.49+ | Week 1 |
| CI/CD | GitHub Actions, GitLab CI | — | Week 3 |
| Hypervisor | VirtualBox | 7.1.x | Week 5 |
| VM provisioning | Vagrant | 2.4.x | Week 5 |
| Containers | Docker + Compose | 28.x | Week 6 |
| Configuration Mgmt | Ansible | 10.x | Week 7 |
| Metrics | Prometheus | v3.x | Week 8 |
| Dashboards | Grafana | 13.x | Week 8 |
| Security scan | Trivy | 0.59.x | Week 9 |
| DAST | OWASP ZAP | 2.16.x | Week 9 |
| Cloud | Render / GitHub Codespaces + Cloudflare Tunnel (card-free) | — | Week 10 |
| *(bonus)* Reproducibility | Nix Flakes | 2.x | Lab 11 |
| *(bonus)* WASM | TinyGo + Spin | 0.34 / 3.x | Lab 12 |

---

## What Ships vs What Students Produce

The upstream course repo provides plumbing. Students produce skill in their forks.

| Path | Ships in repo | Students produce |
|------|:-------------:|:----------------:|
| `app/` (Go service + tests + Makefile + seed.json) | ✅ | |
| `lectures/` | ✅ | |
| `labs/labN.md` (lab specs) | ✅ | |
| `.github/pull_request_template.md` | | ✅ Lab 1 |
| `.github/workflows/ci.yml` | | ✅ Lab 3 |
| `Vagrantfile` | | ✅ Lab 5 |
| `app/Dockerfile`, `compose.yaml` | | ✅ Lab 6 |
| `ansible/` (playbook, inventory, templates) | | ✅ Lab 7 |
| `monitoring/` (Prometheus + Grafana provisioning) | | ✅ Lab 8 |
| `docs/runbook/` | | ✅ Lab 8 |
| Security headers middleware, `.trivyignore` | | ✅ Lab 9 |
| `cloud/` (deploy scripts, fly.toml) | | ✅ Lab 10 |
| `flake.nix`, `flake.lock` | | ✅ Lab 11 (bonus) |
| `wasm/` (main.go, spin.toml) | | ✅ Lab 12 (bonus) |
| `submissions/labN.md` | | ✅ every lab |

---

## Lab Structure

Every main lab (1-10) follows the same shape:

| Task | Points | Description | Required? |
|------|-------:|-------------|:---------:|
| **Task 1** | 6 | Core step that advances the project. Future labs depend on it. | Yes |
| **Task 2** | 4 (3 in Lab 1) | Deeper dive into the week's topic. Skippable — won't affect future labs. | No |
| **Task 3** | 1 pt | *Lab 1 only* — open-source community engagement (GH or GitLab) | Lab 1 only |
| **Bonus Task** | 2 | Extension for motivated students (flat 2 pts each, no difficulty weighting). | No |

Bonus labs 11 & 12: **Task 1 (4 pts) + Task 2 (4 pts) + Bonus Task (2 pts) = 10 pts each.**

### Submission Workflow

```mermaid
graph LR
    A[Fork course repo] --> B[Clone locally]
    B --> C[git switch -c feature/labN]
    C --> D[Complete tasks; sign commits]
    D --> E[Push to your fork]
    E --> F[Open PR → course main]
    F --> G[Submit PR URL via Moodle]
```

PRs target the **upstream course repo's `main`**, not your fork's main.

---

## Grading

| Component | Weight | What it rewards |
|-----------|-------:|-----------------|
| **Main labs 1-10** (Task 1 + Task 2 + Task 3-where-applicable) | **70%** | Diligent project work — the floor for any serious student |
| **Bonus tasks 1-10** (2 pts each, flat — no difficulty weighting) | **14%** | Going above and beyond on weekly topics |
| **Quiz leaderboards** (5 rolling per-2-labs windows, top-10 share 1% pool each) | **up to 5%** | Engagement + excellence; rewards late-joining students too |
| **Bonus labs 11 + 12** (4+4+2 pts each — 10 pts each, 20 raw total) | **20%** | Mastering reproducibility + WebAssembly |
| **Final exam** | **30%** | Optional path — written, comprehensive |
| **Sum (capped at 100%)** | **139%** | Multiple paths to A |

### What this produces in practice

| Profile | Main | L-bonus | Bonus labs | Exam | Quiz | Total |
|---------|-----:|--------:|-----------:|-----:|-----:|------:|
| All Task 1 only, nothing else | 42% | 0% | 0% | 0% | 0% | **42%** |
| All Task 1+2, no bonuses, no exam | 70% | 0% | 0% | 0% | 0% | **70%** |
| Add all weekly bonuses | 70% | 14% | 0% | 0% | 0% | **84%** |
| + good quiz | 70% | 14% | 0% | 0% | 5% | **89%** ← *just short of A* |
| + finish at least one bonus lab (10 pts → 10% of grade) | 70% | 14% | 10% | 0% | 5% | **99%** (A) |
| + both bonus labs (20 pts → 20% of grade) | 70% | 14% | 20% | 0% | 5% | **109%** (capped 100%, A) |
| Or take the exam instead of bonus labs | 70% | 14% | 0% | 30% | 5% | **119%** (capped 100%, A) |
| Do everything | 70% | 14% | 20% | 30% | 5% | **139%** (capped 100%, A with overflow signal) |
| Coast (Task 1 only + lucky quiz) | 42% | 0% | 0% | 0% | 5% | **47%** |

### Quiz leaderboards (the 5%)

Each lecture has a post-quiz on the course quiz platform. Quizzes feed 5 rolling leaderboards:

| Window | Labs covered |
|-------:|--------------|
| 1 | labs 1-2 |
| 2 | labs 3-4 |
| 3 | labs 5-6 |
| 4 | labs 7-8 |
| 5 | labs 9-10 |

Top-10 per window share 1% of the total grade.

### Performance tiers

| Grade | Range | Required to reach |
|-------|------:|-------------------|
| **A** | 90-100 | All main labs + at least one of: bonus labs / exam (multiple paths) |
| **B** | 75-89 | Main labs + most bonuses, no extension work |
| **C** | 60-74 | Main lab Task 1 across most labs |
| **D** | 0-59 | Below expectations |

### Late submissions

- Within 1 week of deadline: max 6/10 for that lab
- After 1 week: 0
- Bonus tasks and bonus labs: no late credit

---

## Required Software

| Week | Add |
|-----:|-----|
| 1 | Git 2.49+, Go 1.24, an SSH client, a GitHub *or* GitLab account |
| 3 | (nothing new — CI runs in the cloud) |
| 4 | `tcpdump`, `ss` (iproute2), `dig`, `mtr`, `jq`, optionally Wireshark |
| 5 | VirtualBox 7.1.x, Vagrant 2.4.x |
| 6 | Docker 28.x (Compose v2 built in) |
| 7 | Ansible 10.x (Python 3.11+) |
| 8 | (Prometheus + Grafana run in containers — nothing host-side needed) |
| 9 | (Trivy + ZAP run in containers) |
| 10 | A Render account (free, GitHub sign-in); GitHub Codespaces if Render asks for a card; `cloudflared` for the Bonus tunnel |
| 11 (bonus) | Nix (Determinate installer recommended) |
| 12 (bonus) | TinyGo 0.34+, Spin 3.x |

---

## Repository Structure

```text
DevOps-Intro/
├── app/                      # QuickNotes Go service (provided)
│   ├── main.go, store.go, handlers.go
│   ├── *_test.go             # tests
│   ├── go.mod, Makefile
│   ├── .golangci.yml, README.md
│   └── seed.json
├── lectures/
│   ├── lec1.md … lec10.md    # 10 main lectures
│   ├── reading11.md          # Nix bonus reading
│   └── reading12.md          # WASM bonus reading
├── labs/
│   ├── lab1.md … lab10.md    # 10 main lab specs
│   ├── lab11.md, lab12.md    # 2 bonus lab specs
└── README.md                 # you are here
```

Students add (in their forks):

```text
├── .github/                  # Lab 1, Lab 3
├── Vagrantfile               # Lab 5
├── ansible/                  # Lab 7
├── monitoring/               # Lab 8
├── cloud/                    # Lab 10
├── flake.nix                 # Lab 11
├── wasm/                     # Lab 12
└── submissions/
    ├── lab1.md … labN.md
```

---

## Key Books & Resources

* 📕 *The Phoenix Project* — Gene Kim, Kevin Behr, George Spafford (2013) — DevOps via novel
* 📕 *The DevOps Handbook* — Kim, Humble, Debois, Willis (2nd ed 2021) — the practitioner's manual
* 📕 *Accelerate* — Forsgren, Humble, Kim (2018) — the scientific evidence behind DORA
* 📗 *Pro Git* — Chacon & Straub — free at [git-scm.com/book](https://git-scm.com/book)
* 📗 *Continuous Delivery* — Humble & Farley (2010) — Jolt-award winner
* 📘 *Site Reliability Engineering* — Beyer, Jones, Petoff, Murphy — free at [sre.google](https://sre.google/sre-book/table-of-contents/)
* 📘 *Docker Deep Dive* — Nigel Poulton — practical containers
* 📘 *Ansible: Up & Running* — Lorin Hochstein & René Moser (3rd ed)
* 📘 [Brendan Gregg — Linux Performance](https://www.brendangregg.com/linuxperf.html) — the canonical map of Linux observability

---

## Course Completion

By Week 10, you will have:
- Forked, signed-committed, and PR-merged your way through 10 weeks
- Built CI, containers, VMs, monitoring, security scans, and a real cloud deploy of **the same** Go service
- Filed a blameless mini-postmortem after each lab
- Maybe pushed yourself further with Nix and/or WebAssembly

The tools change every five years. The discipline doesn't. Welcome to DevOps.

> 🎯 *Reference: this course's Spring 2026 structure mirrors the SRE-Intro standard (Innopolis University, completed Apr 2026). DevOps-Intro is the broader intro to **how software is shipped**; SRE-Intro is the deeper dive into **keeping it reliable**.*
````

The idea is to observe that Git stores everything as three kinds of objects (commits, trees and blobs), each named by the hash of its content. NOTE: Two files of identical contents will share one blob hash.

## Simulate Disaster + Recover

```console
$ git switch -c lab2-reset-demo
Switched to a new branch 'lab2-reset-demo'
$ echo "important work" > submissions/reset-demo.md
$ git add submissions/reset-demo.md
$ git commit -S -s -m "wip(lab2): start"
[lab2-reset-demo b262f92] wip(lab2): start
 1 file changed, 1 insertion(+)
 create mode 100644 submissions/reset-demo.md
$ echo "more important work" >> submissions/reset-demo.md
$ git commit -S -s -am "wip(lab2): more progress"
[lab2-reset-demo e9fb0dc] wip(lab2): more progress
 1 file changed, 1 insertion(+)
$ git --no-pager log --oneline -3
e9fb0dc (HEAD -> lab2-reset-demo) wip(lab2): more progress
b262f92 wip(lab2): start
d3bd0cd (origin/feature/lab2, feature/lab2) docs(lab2): update .git exploration output and explanation

$ git reset --hard HEAD~2
HEAD is now at d3bd0cd docs(lab2): update .git exploration output and explanation
$ ls submissions
lab2.md
$ git --no-pager log --oneline -3
d3bd0cd (HEAD -> lab2-reset-demo, origin/feature/lab2, feature/lab2) docs(lab2): update .git exploration output and explanation
e779fa6 docs(lab2): add git object chain
ea37c0c docs(lab2): rerun .git exploration on feature/lab2 and explain

$ git --no-pager reflog -10
d3bd0cd HEAD@{0}: reset: moving to HEAD~2
e9fb0dc HEAD@{1}: commit: wip(lab2): more progress
b262f92 HEAD@{2}: commit: wip(lab2): start

$ git reset --hard e9fb0dc
HEAD is now at e9fb0dc wip(lab2): more progress
$ cat submissions/reset-demo.md
important work
more important work
```

If git gc had run between my reset and my recovery, I would still have recovered my work, because my commits were only minutes old and git gc only prunes unreachable commits after a grace period (30 days by default). The work would only have been lost if the reflog had been expired and the objects pruned immediately, for example with git reflog expire --expire=now --all and git gc --prune=now, after which git reset --hard e9fb0dc would fail with "bad object".

## Signed release tag

```console
$ git tag -v "v0.1.0-lab2-${USER}"
object b79ae9871539dcf7e9f48dd18a6075df155bfe03
type commit
tag v0.1.0-lab2-enormoss_cloud
tagger theenormoss-cmd <theenormoss@gmail.com> 1798822100 +0000

Lab 2 milestone — version control deep dive
Good "git" signature for theenormoss@gmail.com with ED25519 key SHA256:cpVPeNnmEw1UMiTCaFpwoObEI9z02+QPhZkZ0XF/mQQ
$ git ls-remote --tags origin
d24c3ad6d540da3b18852312b53f959929d3e1f7        refs/tags/v0.1.0-lab2-enormoss_cloud
b79ae9871539dcf7e9f48dd18a6075df155bfe03        refs/tags/v0.1.0-lab2-enormoss_cloud^{}
```

## Rebase onto updated main

```console
$ git switch main
Already on 'main'
Your branch is up to date with 'origin/main'.
$ git commit -S -s --allow-empty -m "docs: upstream moved while you worked"
[main 6349ebf] docs: upstream moved while you worked
$ git push origin main
Enumerating objects: 1, done.
Counting objects: 100% (1/1), done.
Writing objects: 100% (1/1), 449 bytes | 449.00 KiB/s, done.
Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Bypassed rule violations for refs/heads/main:
remote: 
remote: - Changes must be made through a pull request.
remote: 
To https://github.com/theenormoss-cmd/DevOps-Intro.git
   b79ae98..6349ebf  main -> main

$ git switch feature/lab2
Switched to branch 'feature/lab2'
Your branch is up to date with 'origin/feature/lab2'.
```

### Before the rebase

```console
$ git --no-pager log --oneline --graph -8
* d77edca (HEAD -> feature/lab2, origin/feature/lab2) docs(lab2): add reset --hard recovery exercise
* 4b5e7fa docs(lab2): add reset --hard recovery exercise
* d3bd0cd docs(lab2): update .git exploration output and explanation
* e779fa6 docs(lab2): add git object chain
* ea37c0c docs(lab2): rerun .git exploration on feature/lab2 and explain
* 1dc9825 docs(lab2): add .git directory exploration
* b79ae98 (tag: v0.1.0-lab2-enormoss_cloud) docs: add PR template
* bad2887 (upstream/main, upstream/HEAD) docs(lab10): add GitHub Codespaces as Task 2 fallback for Render
```

### Rebase

```console
$ git fetch origin
$ git rebase origin/main
Successfully rebased and updated refs/heads/feature/lab2.
```

### After the rebase

```console
$ git --no-pager log --oneline --graph -8
* 14e48a3 (HEAD -> feature/lab2) docs(lab2): add reset --hard recovery exercise
* e72278f docs(lab2): add reset --hard recovery exercise
* 6f75ce4 docs(lab2): update .git exploration output and explanation
* c5ce6c8 docs(lab2): add git object chain
* f9d2267 docs(lab2): rerun .git exploration on feature/lab2 and explain
* a6c961d docs(lab2): add .git directory exploration
* 6349ebf (origin/main, origin/HEAD, main) docs: upstream moved while you worked
* b79ae98 (tag: v0.1.0-lab2-enormoss_cloud) docs: add PR template
```

### Force push

```console
$ git push --force-with-lease origin feature/lab2
Enumerating objects: 25, done.
Counting objects: 100% (25/25), done.
Delta compression using up to 4 threads
Compressing objects: 100% (18/18), done.
Writing objects: 100% (24/24), 9.87 KiB | 918.00 KiB/s, done.
Total 24 (delta 16), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (16/16), completed with 1 local object.
To https://github.com/theenormoss-cmd/DevOps-Intro.git
 + d77edca...14e48a3 feature/lab2 -> feature/lab2 (forced update)
```

I would rebase a feature branch that only I am using, to replay my commits on top of the latest main. This keeps the history linear and readable, and it's what my repo's linear-history rule requires. Rebase rewrites commits and changes their hashes, as it did for my Lab 2 commits, so I would never rebase a branch that others have already pulled. In that case, or when I want to preserve the exact history of how parallel work came together, I would merge instead. A merge commit is safe for shared branches because it doesn't change existing commits.