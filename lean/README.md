# Checking the partial Lean results

The [original research snapshot](https://github.com/evch40/open-math-agents/tree/b6c840e6576c38a68a287cdbba17edadb127fd0d/research/a401614) was checked with Lean 4.33.1 and [Mathlib at `0df444a`](https://github.com/leanprover-community/mathlib4/tree/0df444a360eaa60ab8c11dca51a86af692955474). The Lean files and the [original audit log](SkylineAudit.log) are copied byte for byte. The archive does not require the rest of the Open Math Agents repository.

## Scope

* [SkylineRestricted.lean](SkylineRestricted.lean) proves `SkylineCut.restricted_max_contact_shortening`, the exact shortening assertion for maximum height at most the number of maxima. The [main audit](SkylineAudit.lean) lists this result and its key supporting theorems.
* [SkylineSmallR2Witnesses.lean](SkylineSmallR2Witnesses.lean) checks 28 witnesses and a finite comparison conditional on a geometric decomposition.
* [SkylineTwoTailCertificate.lean](SkylineTwoTailCertificate.lean) checks the interior degrees, terminal conditions, length and savings of the replacement core. It does not settle arbitrary external attachments.
* [P0Certificate.lean](P0Certificate.lean) proves arithmetic closure for the twelve states from [brennanmceachran’s notes](https://lefttosolve.com/p/oeis-a401614/agent.txt). It does not prove that the states geometrically exhaust the possible pieces.

The [statement module](OMAStatements/S_oeis_a401614.lean) is retained from the [upstream snapshot](https://github.com/lefttosolve2/open-math-agents/tree/f68f59b28932ddf5916b36e9e8d6786e6d0f88b1) for its definitions. Its theorem `OMA.S_oeis_a401614.main` contains an explicit `sorry` and is **not** a solution. The partial proofs do not invoke that theorem. The warning when compiling the statement is expected. The axiom reports for the checked results should not list `sorryAx`; the usual standard axioms are `propext`, `Classical.choice` and `Quot.sound`.

## Reproduction

Use Bash on a Unix-like system with Git and Lean’s Elan toolchain manager installed. Start at the root of this archive. The following commands obtain the pinned Mathlib checkout in a fresh temporary directory, fetch its compiled dependencies, and compile the files in dependency order. The original audit log is a record from the earlier build, not the output of a new run.

```bash
set -eu
src="$PWD/lean"
work="$(mktemp -d)"
git clone https://github.com/leanprover-community/mathlib4.git "$work/mathlib4"
cd "$work/mathlib4"
git checkout --detach 0df444a360eaa60ab8c11dca51a86af692955474
lake exe cache get
lake env lean --version

export src
lake env bash -eu <<'BUILD'
# Keep Lake's paths rooted at the Mathlib checkout when changing directory.
paths="$src"
IFS=: read -ra dirs <<< "$LEAN_PATH"
for dir in "${dirs[@]}"; do
  case "$dir" in
    /*) paths="$paths:$dir" ;;
    *)  paths="$paths:$PWD/$dir" ;;
  esac
done
export LEAN_PATH="$paths"
cd "$src"
for mod in OMAStatements/S_oeis_a401614 P0Certificate \
  SkylineCut SkylineBoundary SkylineBounded SkylineTwoCuts SkylineRepair \
  SkylineMaxGap SkylineComparison SkylineOneContact SkylineRunBound \
  SkylineNoAdjacent SkylineTopBudget SkylineRestricted SkylineSmallR2Witnesses \
  SkylineTwoTailGeometry SkylineTwoTailEdges SkylineTwoTailDegrees \
  SkylineTwoTailWDegrees SkylineTwoTailCertificate \
  SkylineAudit SkylineTwoTailProofAudit SkylineTwoTailCertificateAudit
do
  lean -o "$mod.olean" "$mod.lean"
done
BUILD
```

## Source and credits

The problem is credited to Sudharsan Rajendiran. The original research files come from [evch40’s pinned research branch](https://github.com/evch40/open-math-agents/tree/b6c840e6576c38a68a287cdbba17edadb127fd0d/research/a401614). The [license](LICENSE) and [notice](NOTICE) are unmodified copies from that repository; directory names in the notice refer to the source repository. See the [paper’s attribution section](../FINDINGS.md#7-sources-and-attribution) for earlier contributions and methodology.
