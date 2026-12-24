# ≡TACK portfolio index

**This page holds no authority.** It is a map, not a rule. It grants nothing, approves nothing and is not part of the
Constitution. If it disagrees with a repository's own code, the code is right and this page is out of date.

Checked 2026-12-23 against each repository's `main` branch.

## What ≡TACK is

≡TACK is William N. King's library of repositories for governing AI: checking what an AI system says or does, recording
the evidence, and keeping a human in charge of what is allowed. The name is written ≡TACK; older text may say STACK or
≡STACK and means the same thing.

It is a library, not one running product. Most repositories work on their own. No repository here holds authority over
another.

## The repositories

Each line is a short description, not a claim about quality or readiness. Read the repository's own README for its
limits.

### Shared foundation

| Repository | What it is for |
|---|---|
| [CNS](https://github.com/wking53214/CNS) | Shared shapes and checks that let the other repositories exchange evidence |
| [SIGNET](https://github.com/wking53214/SIGNET) | Holds signing keys apart from the programs that need signatures |
| [constitution](https://github.com/wking53214/constitution) | The written principles. No version is in force yet, and no code enforces them |

### Evidence spine: following one document from source to store

| Repository | What it is for |
|---|---|
| [HERALD](https://github.com/wking53214/HERALD) | Reads a document and extracts claims |
| [TIE](https://github.com/wking53214/TIE) | Records HERALD's signed claims as evidence |
| [Conservation_Kernel](https://github.com/wking53214/Conservation_Kernel) | Checks that evidence keeps its meaning and origin as it changes form |
| [Governance_Gateway](https://github.com/wking53214/Governance_Gateway) | Accepts or refuses an artifact at the door |
| [CCC](https://github.com/wking53214/CCC) | Stores claims with their status and history |
| [CCCb](https://github.com/wking53214/CCCb) | Measures duplicate and recurring text for CCC |
| [Spine](https://github.com/wking53214/Spine) | Library that passes one document through the five stages above, HERALD to CCC |

### Decision spine: from observation to recorded decision

| Repository | What it is for |
|---|---|
| [interconnected_alpha](https://github.com/wking53214/interconnected_alpha) | Turns raw observations into named signals |
| [interconnected_zeta](https://github.com/wking53214/interconnected_zeta) | Checks which conditions those signals meet |
| [interconnected_beta](https://github.com/wking53214/interconnected_beta) | Applies written rules to reach a decision |
| [interconnected_delta](https://github.com/wking53214/interconnected_delta) | Records the decision in a tamper-evident ledger |

### Assurance circuit: controlled code change

| Repository | What it is for |
|---|---|
| [ASSAY](https://github.com/wking53214/ASSAY) | Test specimens with a known answer key |
| [ghost_tools](https://github.com/wking53214/ghost_tools) | Scans code for defects |
| [SWIZZLE](https://github.com/wking53214/SWIZZLE) | Builds attacks to test the other tools |
| [WARDEN](https://github.com/wking53214/WARDEN) | Runs the change: human approval, tests, and undoing rejected edits |
| [JUDGE](https://github.com/wking53214/JUDGE) | Reads the run's evidence and accepts, rejects or says there is not enough |
| [DRAFTER](https://github.com/wking53214/DRAFTER) | Proposes fixes for Warden to consider |
| [BURNISH](https://github.com/wking53214/BURNISH) | Critiques code and README quality |
| [WATCHER_MCU](https://github.com/wking53214/WATCHER_MCU) | Writes a plain-words account of a Warden run. Not a seat in the circuit |

### Enforcement and output control

| Repository | What it is for |
|---|---|
| [Enforcer](https://github.com/wking53214/Enforcer) | One-time permission check before a consequential action |
| [STACK-Kernel](https://github.com/wking53214/STACK-Kernel) | Contains and limits worker programs. Runs in user space, not as an operating system kernel |
| [ZTS](https://github.com/wking53214/ZTS) | Filters AI text and controls its release |
| [DIT](https://github.com/wking53214/DIT) | Checks, repairs and seals AI text |
| [fortress-kernel](https://github.com/wking53214/fortress-kernel) | Optional limits on how far an action may be adjusted |

### Governance engines

| Repository | What it is for |
|---|---|
| [GSA](https://github.com/wking53214/GSA) | Gateway that checks requests to and from a language model |
| [DGK](https://github.com/wking53214/DGK) | Prototype that screens transactions and records them |
| [PERCEIVE](https://github.com/wking53214/PERCEIVE) | Judges state changes against ordered policy gates |
| [URE](https://github.com/wking53214/URE) | Rates how stable a system is from its readings |

### Runtimes and domain examples

| Repository | What it is for |
|---|---|
| [sentinel_os](https://github.com/wking53214/sentinel_os) | Keeps governed decisions in a tamper-evident ledger |
| [OBSERVE](https://github.com/wking53214/OBSERVE) | Risk assessment from incoming signals. Its engine has not been clinically reviewed |
| [observe-perceive](https://github.com/wking53214/observe-perceive) | Joins observation, policy checks and guarded action |
| [GSA-815](https://github.com/wking53214/GSA-815) | Phone-menu (IVR) example built on sentinel_os |
| [ATS](https://github.com/wking53214/ATS) | Hiring-bias demonstration. Not a legal-compliance tool |

### Connecting to AI models, and reviewing their work

| Repository | What it is for |
|---|---|
| [UAI-2](https://github.com/wking53214/UAI-2) | Common way to exchange signed requests and decisions with AI systems |
| [GEMS](https://github.com/wking53214/GEMS) | Defines and checks work split across several AI roles |
| [Triad-42](https://github.com/wking53214/Triad-42) | Ordered review stages. Advice only |
| [Link](https://github.com/wking53214/Link) | Joins Triad-42, CCC and CNS |

### Research and process

| Repository | What it is for |
|---|---|
| [RACE](https://github.com/wking53214/RACE) | Method for turning an objective into discovery, build and verification prompts |
| [Research](https://github.com/wking53214/Research) | Keeps sources and findings linked during an investigation |
| [Reporting](https://github.com/wking53214/Reporting) | Published analyses and the code behind some of them |
| [experimental](https://github.com/wking53214/experimental) | Adaptive-governance prototype |
| [p3-2-governance-research](https://github.com/wking53214/p3-2-governance-research) | Written research behind that prototype |

Not listed: private repositories, archived repositories and personal projects.

## Which links are real

"Real" here means one of two things, and the difference matters.

### 1. Chains that run end to end in a test

These run daily in CNS's `chains` workflow, using each repository's `main` except HERALD, which is held at a fixed
version on purpose. All passed on 2026-12-23 ([workflow](https://github.com/wking53214/CNS/actions/workflows/chains.yml)).

| Chain | Path |
|---|---|
| Evidence spine | HERALD, TIE, Conservation_Kernel, Governance_Gateway, CCC |
| Decision spine | interconnected_alpha, zeta, beta, delta |
| Four-gate chain | Governance_Gateway and DGK before the work, DIT and URE after it |
| Model answer to store | UAI-2 to CCC, using a stand-in model, not a live one |

The assurance circuit runs in WARDEN's own checks, with ASSAY, ghost_tools, SWIZZLE and the real JUDGE at fixed commits.

**What this does not show.** A test joins the pieces; nothing found here runs these chains as a live service. The five
evidence-spine repositories do not import each other: Spine and a CNS script do the joining. Spine's README says it has
no production caller yet.

### 2. Repositories that install or include another one

| Repository | Needs | Can also use |
|---|---|---|
| Spine | HERALD, TIE, Conservation_Kernel, Governance_Gateway, CCC, CNS | |
| Link | CCC, Triad-42, CNS | CCCb |
| sentinel_os | CNS, Conservation_Kernel, DIT | |
| GSA-815 | sentinel_os, CNS | |
| observe-perceive | Conservation_Kernel | CCC, CCCb, GEMS, Governance_Gateway, fortress-kernel, CNS |
| interconnected_alpha, interconnected_beta | interconnected_zeta | CNS |
| interconnected_delta | interconnected_zeta, interconnected_beta | CNS |
| GEMS | Conservation_Kernel | CNS |
| DRAFTER | WARDEN, CNS | |
| WARDEN | CNS | ghost_tools |
| JUDGE | CNS | WARDEN, SIGNET |
| BURNISH | CNS | WARDEN |
| UAI-2, WATCHER_MCU | CNS | |
| STACK-Kernel | SIGNET (its signer component) | |
| ZTS | | CNS, Enforcer |
| CCC | | CNS, CCCb |
| Triad-42 | | CNS, CCC |
| Reporting (COMPAS analysis only) | interconnected_zeta, interconnected_beta, interconnected_delta | |

These also have an optional CNS connection and no other link: ASSAY, ATS, CCCb, Conservation_Kernel, DGK, DIT,
experimental, fortress-kernel, ghost_tools, Governance_Gateway, GSA, HERALD, interconnected_zeta, OBSERVE, PERCEIVE,
SWIZZLE, TIE, URE.

Some links exist only for testing: Enforcer with CNS, experimental with DGK, and SIGNET with interconnected_zeta, beta
and delta. ASSAY, ghost_tools, SWIZZLE, WARDEN, JUDGE and DRAFTER also test against one another.

Most of these links are pinned to an exact version, so a newer version of one repository does not reach the others until
someone moves the pin.

### Links that are not real

- **Being on this page is not a link.** Two repositories in the same table may share no code.
- **constitution** is enforced by no repository.
- **RACE, Research and p3-2-governance-research** install no other repository here, and none installs them.

## Keeping this page honest

Links in section 2 were read from each repository's install files (INSPECTED). Chain results were read from GitHub's
test runs (EXECUTED there). Descriptions are shortened from each repository's own (REPORTED). Update the date at the top
only after checking again.
