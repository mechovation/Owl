# CLAUDE.md — Add IRS RMD Table II Support to Owl

## Task Summary

Add support for IRS Publication 590-B **Table II (Joint and Last Survivor Life Expectancy)**
to the Owl retirement planner. Currently, when a couple's age difference exceeds 10 years,
Owl throws:

```
Failed creation of plan '<name>': RMD: Unsupported age difference of more than 10 years.
```

This is a real IRS rule, not a bug in the user's data. When a spouse is **more than 10 years
younger** and is the **sole designated beneficiary**, the IRS *requires* Table II instead of
the standard Table III (Uniform Lifetime). Table II produces lower RMDs because it uses the
joint life expectancy of both spouses.

---

## Background: The Three IRS RMD Tables

| Table | When Used |
|---|---|
| **Table I** — Single Life Expectancy | Beneficiaries of inherited IRAs |
| **Table II** — Joint and Last Survivor | Owner whose spouse is sole beneficiary AND >10 years younger |
| **Table III** — Uniform Lifetime | Everyone else (the common case Owl already handles) |

Table III is a simple 1D lookup: `divisor = table3[owner_age]`.  
Table II is a 2D lookup: `divisor = table2[owner_age][spouse_age]`.  
Both spouses' ages must advance each year in the simulation.

The Table II divisors are **larger** than Table III divisors for the same owner age, meaning
**smaller required withdrawals** — sometimes dramatically so. For a 72-year-old owner with a
48-year-old spouse, Table II gives a factor of 36.6 vs. Table III's 25.6 — a 43% difference
in taxable income.

---

## Repository Layout (orient yourself here first)

```
src/owlplanner/       ← Core Python package; this is where all changes go
tests/                ← pytest test suite; add a test case here
examples/             ← TOML case files used as integration examples
papers/               ← LaTeX mathematical formulation (read for LP constraint context)
ui/                   ← Streamlit front-end (likely no changes needed here)
```

Key files to read before touching anything:

- `src/owlplanner/rmd.py` — Almost certainly where the error is thrown and where
  the Table III lookup lives. **Start here.**
- `src/owlplanner/plan.py` (or similar) — The LP problem construction; RMD constraints
  are expressed as linear inequalities here. Understand how the divisor is passed in.
- `src/owlplanner/rates.py` or `config.py` — May define age-related parameters and
  spouse tracking. Confirm both spouses' ages are already in scope.
- `tests/test_rmd.py` (or similar) — Existing RMD tests to understand the test pattern.

> **Do not guess at file names.** Run `find src/owlplanner -name "*.py" | sort` first to
> see exactly what exists, then read the files containing "rmd", "age", or "table" in their
> name or content before writing any code.

---

## Step-by-Step Implementation Plan

### Step 1 — Find and read the existing RMD code

```bash
grep -rn "Unsupported age difference" src/
grep -rn "Table III\|table3\|uniform_lifetime\|rmd_divisor\|rmd_factor" src/
```

Read the full file(s) returned. Understand:
- Where the divisor is looked up each year
- What data structure Table III currently uses (list, dict, numpy array?)
- What variables hold the owner's age and spouse's age at call time
- Whether the RMD divisor feeds directly into the LP constraint or is pre-computed

### Step 2 — Add the Table II data

Add the full IRS Joint and Last Survivor table as a Python data structure in the same
file as Table III (or a companion `tables.py` if one exists).

The table spans:
- **Owner ages**: 70 through 115
- **Spouse ages**: 0 through 115 (though in practice the relevant range is ~40–115)

The authoritative source is **IRS Publication 590-B, Appendix B, Table II**.
A machine-readable version is available from TIAA and Fidelity PDFs — cross-check at
least a dozen values against the IRS source directly.

Recommended data structure (matches Table III style, extend as needed):

```python
# IRS Pub 590-B Appendix B, Table II — Joint and Last Survivor Life Expectancy
# Indexed as: JOINT_LIFE_TABLE[owner_age][spouse_age]
# Owner ages 70-115, spouse ages 0-115
# Values are the distribution period (divisor) for RMD calculation

JOINT_LIFE_TABLE = {
    70: {40: 47.0, 41: 46.0, 42: 45.1, 43: 44.1, 44: 43.2,
         45: 42.2, 46: 41.3, 47: 40.4, 48: 39.4, 49: 38.5,
         50: 37.6, 51: 36.7, 52: 35.8, 53: 34.9, 54: 34.0,
         55: 33.1, 56: 32.3, 57: 31.4, 58: 30.6, 59: 29.8,
         60: 29.0, 61: 28.2, 62: 27.5, 63: 26.7, 64: 26.0,
         # ... continue through spouse age 115
         },
    71: { ... },
    # ... continue through owner age 115
}
```

> **Accuracy is critical.** These numbers directly affect tax calculations. After
> transcribing, spot-check at least 20 values against the IRS PDF. Add a comment
> citing the IRS publication and table number at the top of the data structure.

### Step 3 — Replace the exception with a conditional lookup

Find the code that currently raises `Unsupported age difference of more than 10 years`
and replace it with logic like:

```python
def get_rmd_divisor(owner_age: int, spouse_age: int | None, spouse_is_sole_beneficiary: bool) -> float:
    """
    Return the IRS RMD distribution period for the given ages and beneficiary status.

    Uses Table II (Joint and Last Survivor) when spouse is sole beneficiary and
    more than 10 years younger than owner, per IRS Pub 590-B.
    Otherwise uses Table III (Uniform Lifetime).
    """
    if (
        spouse_age is not None
        and spouse_is_sole_beneficiary
        and (owner_age - spouse_age) > 10
    ):
        # IRS Pub 590-B, Table II
        owner_key = min(max(owner_age, 70), 115)   # table starts at 70, ends at 115
        spouse_key = min(max(spouse_age, 0), 115)
        return JOINT_LIFE_TABLE[owner_key][spouse_key]
    else:
        # IRS Pub 590-B, Table III (existing logic — do not change)
        return UNIFORM_LIFETIME_TABLE[owner_age]
```

Keep all existing Table III logic untouched. Only the `>10 years` branch changes.

### Step 4 — Thread spouse age through the simulation loop

The simulation runs year by year. Each year, both `owner_age` and `spouse_age` must
advance by 1. Verify this is already happening for other calculations (IRMAA and Medicare
already need both ages). If spouse age is already tracked, just pass it to the divisor
lookup. If not:

```python
# At plan initialization
spouse_age_at_year_n = spouse_initial_age + n   # n = years into simulation
```

Also confirm: does `spouse_is_sole_beneficiary` need to be a user-configurable parameter
in the TOML case file? Check `PARAMETERS.md` for existing beneficiary-related fields.
It may already exist or may need to be added as an optional boolean (defaulting to `True`
for the married case, since that is the most common and conservative assumption for
Table II eligibility).

### Step 5 — Verify LP constraint compatibility

Owl uses linear programming (via SciPy/PuLP) to optimize across the full horizon. The
RMD constraint is likely something like:

```
withdrawal[i] >= account_balance[i-1] / divisor[i]
```

Since `divisor[i]` is a fixed scalar per year (computed before the LP is built), switching
from Table III to Table II only changes the *value* of that scalar — the constraint
structure stays the same. Confirm this is the case before assuming no LP changes are needed.

If the divisor is instead expressed symbolically inside the LP (unlikely but possible),
that would require more careful handling — ask the maintainer before proceeding.

### Step 6 — Add tests

Add a test in the `tests/` directory (mirror the existing test style). At minimum:

```python
def test_rmd_table_ii_used_when_spouse_more_than_10_years_younger():
    """Table II should be used when age gap > 10 and spouse is sole beneficiary."""
    # Age 73 owner, age 60 spouse → factor should be 28.7 per IRS Pub 590-B
    divisor = get_rmd_divisor(owner_age=73, spouse_age=60, spouse_is_sole_beneficiary=True)
    assert divisor == pytest.approx(28.7)

def test_rmd_table_iii_used_when_spouse_exactly_10_years_younger():
    """Table III applies when gap is exactly 10 (not more than 10)."""
    # 10 years younger → Table III, not Table II
    divisor = get_rmd_divisor(owner_age=73, spouse_age=63, spouse_is_sole_beneficiary=True)
    assert divisor == pytest.approx(26.5)   # Table III value for age 73

def test_rmd_table_iii_used_when_spouse_not_sole_beneficiary():
    """Table III applies even with large age gap if spouse is not sole beneficiary."""
    divisor = get_rmd_divisor(owner_age=73, spouse_age=55, spouse_is_sole_beneficiary=False)
    assert divisor == pytest.approx(26.5)   # Table III value for age 73

def test_plan_creation_succeeds_with_large_age_gap():
    """End-to-end: a plan with >10 year age difference should no longer raise."""
    # Use an existing example TOML as a template, modify ages appropriately
    # Assert plan creation succeeds and RMDs are non-zero
    ...
```

Reference values for spot-checking (from IRS Pub 590-B Table II):

| Owner Age | Spouse Age | Table II Factor |
|---|---|---|
| 70 | 59 | 29.8 |
| 72 | 48 | 36.6 |
| 73 | 60 | 28.7 |
| 75 | 62 | 28.3 |
| 79 | 59 | 28.7 |
| 80 | 65 | 25.0 |

### Step 7 — Run the full test suite

```bash
cd /path/to/owl
python -m pytest tests/ -v
```

All existing tests must continue to pass. The new tests must pass.

---

## Edge Cases to Handle

- **Age gap is exactly 10**: Use Table III (the rule is "more than 10 years younger").
- **Spouse dies during simulation**: IRS says Table II may be used for the year of death,
  but Table III must be used in all subsequent years. Check if Owl models spouse mortality;
  if it does, add a flag to revert to Table III after the spouse's modeled death year.
- **Owner age below 70**: Table II starts at owner age 70 (RMD start age is 73, so this
  shouldn't occur in practice, but clamp to 70 defensively).
- **Spouse age out of table range**: The IRS table covers spouse ages 0–115. Clamp to the
  table bounds if needed.
- **Negative age gap** (spouse is older than owner): Table III applies. The current code
  may already handle this correctly since the exception was only for the >10 case.
- **Single filer / no spouse**: Table III. No change needed.

---

## What NOT to Change

- Table III (Uniform Lifetime) logic — leave it entirely alone.
- The LP formulation structure — only the scalar divisor values change.
- The Streamlit UI — the age inputs are already collected; no new fields should be
  needed unless `spouse_is_sole_beneficiary` isn't already a parameter.
- IRMAA, Medicare, Roth conversion, or Social Security logic — orthogonal to this change.

---

## Submitting the Change

The maintainer (Martin-D. Lacasse) accepts contributions via GitHub pull request or email
(`martin.d.lacasse@gmail.com`). Before opening a PR:

1. Run `make` or check the `Makefile` for the project's lint/format targets (likely `flake8`
   based on the `.flake8` config in the repo root).
2. Confirm the Docker image still builds if you have Docker available.
3. In the PR description, cite IRS Publication 590-B as the source for all table data and
   note the specific couples' age scenarios that were previously broken.

---

## Reference

- **IRS Publication 590-B**, Appendix B, Table II — Joint and Last Survivor Life Expectancy  
  https://www.irs.gov/publications/p590b  
- **IRS RMD FAQ** — https://www.irs.gov/retirement-plans/retirement-plan-and-ira-required-minimum-distributions-faqs  
- **Owl GitHub** — https://github.com/mdlacasse/Owl  

