# Modeling

This guide outlines a typical modeling workflow in JCGE, from data-backed
calibration to a solved model and exported outputs. It focuses on the structural
steps and how the pieces fit together.

If you are new to the ecosystem, start with [Getting Started](../getting-started.md)
and then return here for a deeper walkthrough of model construction.

## 1. Start from data

Use `JCGECalibrate` to load a SAM and produce calibrated parameters and
starting values. The canonical input format is described in the
[Calibration](calibration.md) and [Imports](imports.md) guides.

Key ideas:

- Data should be mapped into the canonical schema before building blocks.
- Calibration outputs become model parameters and initial values.
- Keep data transformations explicit so the pipeline is reproducible.
- Keep observed physical quantities, their units, and their driver mappings in
  a separate calibrated data layer when they are needed for reporting.

## 2. Build a RunSpec

A `RunSpec` combines a model's sets, mappings, and blocks with its closure
and scenario. Start with the bundled StandardCGE specification to follow the
validation and solve steps below.

```julia
using JCGEExamples

spec = JCGEExamples.StandardCGE.model()
```

To assemble your own specification, group the blocks into sections and pass
the closure and scenario to `build_spec`. This fragment assumes that your
model defines `sets`, `mappings`, `production_block`, and `market_block`.
Include the remaining demand, income, and equilibrium conditions required by
your model.

```julia
using JCGECore
using JCGEBlocks

numeraire_block = numeraire(:numeraire, :factor, :LAB, 1.0)
closure = ClosureSpec(:LAB; kind = :factor)
scenario = ScenarioSpec(:baseline, Dict{Symbol,Any}())
sections = [
    section(:production, Any[production_block]),
    section(:markets, Any[market_block]),
    section(:closure, Any[numeraire_block]),
]

custom_spec = build_spec("MyModel", sets, mappings, sections;
    closure = closure, scenario = scenario)
```

### Common block types

JCGEBlocks provides a library of reusable economic blocks. Typical models mix:

- Production blocks (Cobb-Douglas, CES, Leontief).
- Market clearing blocks.
- Demand or institutional behavior blocks.
- Closure and numeraire blocks.
- Auxiliary-quantity blocks when a calibrated supplementary quantity must
  enter the equilibrium equations.

The [Blocks guide](blocks.md) gives concrete examples and parameterization details.

### Closures and normalization

Closures specify which variables are fixed and which adjust. A numeraire
normalizes the price level and avoids indeterminacy.

When an identity is implied by the selected closure, retain it as an accounting
check rather than an additional solver constraint. This preserves complete
equation reporting without creating a redundant system. See
[Closures & Checks](closures.md) for the declaration pattern and residual
diagnostics.

## 3. Validate

```julia
using JCGECore

report = validate_spec(spec)
report.ok || error("Model validation failed")
```

Use `validate_spec` to check the sets, structure, and closure before solving.
Use `validate_model(result.context)` to inspect the built model and its
residuals after solving.

## 4. Solve

Install Ipopt in the active project with `Pkg.add("Ipopt")` before using
it as the solver here.

```julia
using JCGERuntime, Ipopt
result = run!(spec; optimizer=Ipopt.Optimizer)
```

Solver configuration depends on the model class. For MCP models, PATHSolver is
required. Use the [Running guide](running.md) for configuration patterns and runtime
options.

## 5. Inspect and export

Use `JCGEOutput` to render equations or export results.

Typical outputs include:

- Equation listings for verification.
- Report tables by sector or account.
- Scenario comparison exports.
- Physical-flow projections and signed physical-balance checks, referenced to
  the solved zero-policy baseline.

Physical quantities can be treated in two different ways. Use
`JCGEOutput` satellite reporting when they are derived from solved model
drivers and do not alter equilibrium. Create a solved baseline reference once,
then project every scenario against that reference; this reproduces the
observed baseline quantity exactly while retaining any calibration difference
for inspection. If a quantity instead constrains production, demand, or a
market identity, represent it in the model through the generic auxiliary
quantity blocks described in the [Blocks guide](blocks.md).

## Tips for building models

- Start from a minimal model and expand iteratively.
- Keep data and structure separate so you can swap datasets.
- Prefer reusable blocks over copy-pasted equations.
- Make closures explicit and document them in the model description.

## Next steps

- [Blocks guide](blocks.md) for reusable components and parameterization.
- [Closures & Checks](closures.md) for solver conditions and post-solution identities.
- [Calibration guide](calibration.md) for data workflows and schema details.
- [Running guide](running.md) for solvers, scenarios, and batch execution.
