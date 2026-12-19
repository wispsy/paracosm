<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wispsy/paracosm/main/docs/assets/paracosm-avatar.png" width="75" alt="" /></td>
    <td>
      <h1>paracosm</h1>
      <a href="https://github.com/wispsy/paracosm/actions/workflows/tests.yml"><img src="https://img.shields.io/badge/CI%20%F0%9F%8D%91-private-blue" alt="CI 🍑 | private" /></a>
      <a href="https://pypi.org/project/paracosm/"><img src="https://img.shields.io/pypi/v/paracosm" alt="pypi | version" /></a>
      <a href="#quickstart"><img src="https://img.shields.io/badge/python-3.14%2B-blue" alt="python | 3.14+" /></a>
    </td>
  </tr>
</table>

Deterministic simulated worlds with optional model-neutral habitat minds.
Python 3.14+. Uses Thoughtform contracts without a mandatory model or harness.

## Quickstart

```sh
python -m pip install paracosm
```

In a compatible [Evok](https://github.com/wispsy/evok) project, run
`ev add paracosm` followed by `ev install`.

```python
from thoughtform import Being
from paracosm import Habitat, Resident, Snapshot, World

world = World(Snapshot('pluralopia', (Habitat('woods', 'The Woods'),),
    (Resident(Being('alice', 'Alice'), 'woods'),
     Resident(Being('bob', 'Bob'), 'woods'))))
result = world.step({})  # Missing policies propose wait; one deterministic tick.
assert result.snapshot.tick == 1
```

A policy implements `decide(Observation) -> Action`. Actor IDs determine call
order, and every observation comes from the same immutable pre-step snapshot.
Validate all proposals before committing any state. Unknown actors, identity
spoofing, unsupported actions and invalid targets preserve the entire step.
Trusted policy code is ordinary Python, not a sandbox. Reentrant steps fail.

Initial actions are `wait`, resident `move`, text `say`, and habitat-mind
`condition`. A mind is an explicit `Habitat(..., mind=Being(...))`; its policy
can propose condition changes only for that habitat. Role labels alone do not
grant authority. A model's text cannot rewrite the authoritative world.

`Step` returns the next immutable snapshot and accepted actions. This initial
in-memory foundation does not persist history or claim model inference replay.
Backpack snapshot/event storage, rule/version compatibility, learned minds and
experience exports have separate owning tasks. There are at most 32 habitats
and 128 total actors; observation/action text is explicitly bounded.

Run `uv sync`, `uv run paracosm` for the offline two-being example, and
`PYTHONPATH=src python -m unittest discover -s tests` for deterministic/atomicity
checks. CI qualifies wheel/source installations on Linux, macOS and Windows.

[Repository plan](IMPLEMENTATION_PLAN.md),
[complete family plan](https://github.com/wispsy/wispsy/blob/main/docs/cohesion-block-b/IMPLEMENTATION_PLAN.md),
and [Project](https://github.com/orgs/wispsy/projects/28).

## Development

Build both distributions with `uvx --from "evok==0.8.0" ev build --backend declared`.
