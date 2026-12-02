# Running Models

This guide covers how to run models, configure solvers, and work with scenarios.
For structural modeling steps, see the [Modeling guide](modeling.md).

The `JCGEExamples` package includes equilibrium models that can be run
directly. StandardCGE, for example, provides `model`, `baseline`, and `solve`.

```julia
using JCGEExamples

result = JCGEExamples.StandardCGE.solve()
```

The no-argument call uses the bundled StandardCGE calibration. You can also
supply your own SAM file or table.

For a multi-region reference model with bilateral trade and a declared shock:

```julia
using JCGEExamples

result = JCGEExamples.GTAP7.solve(
    scenario_name=:productivity,
    productivity_region=:EAST,
    productivity_product=:MANUF,
    productivity_multiplier=1.10,
)
```

GTAP7 includes an open synthetic fixture and uses perfect CET transformation
in its reference calibration. Its `:trade_cost` scenario changes the transport
services required per unit shipped on a route. The global transport pool
sources those services from regional suppliers, who receive the freight
payments. For a local, calibrated GTAP Standard 7 parameter export, use
`GTAP7.full_model` with the input format documented by
[JCGEExamples](https://Examples.JCGE.org).

The same compact fixture and counterfactual interface are also available as an
explicit mixed-complementarity formulation for PATH:

```julia
using JCGEExamples.GTAP7MCP

result = GTAP7MCP.solve()
```

For an example with multiple equilibria, `KEHOMGE` uses three starting price
vectors in its bundled calibration to reproduce distinct solutions.

## Build a spec and run it

Use the following steps once `spec` is defined and Ipopt is installed in the
active project.

```julia
using JCGECore, JCGERuntime, Ipopt

report = validate_spec(spec)
report.ok || error("Model validation failed")

result = run!(spec; optimizer=Ipopt.Optimizer)
diagnostics = validate_model(result.context)
```

`run!` compiles the closure conditions marked `:enforce` and evaluates any
conditions marked `:accounting_check` after solution. The latter remain in the
equation inventory but are not supplied to the solver. See
[Closures & Checks](closures.md) for setup and residual inspection.

## Solvers

- Nonlinear programming (NLP) models use Ipopt (`Ipopt.Optimizer`).
- Mixed complementarity (MCP) models can use PATHSolver (`PATHSolver.Optimizer`).

PATHSolver requires a license for larger problems. You can provide the license
via environment variable:

```bash
export PATH_LICENSE_STRING="<LICENSE STRING>"
```

If the problem is small enough, PATHSolver can run without a license.

## Runtime options

Typical runtime controls include:

- Choice of optimizer and solver parameters.
- Output directories and report formats.
- Scenario labels for comparison workflows.

Exact options depend on the runtime package entry points you use.

## Scenarios and experiments

Run the same model under multiple parameter sets to compare outcomes. A common
workflow is to:

1. Define a baseline calibration.
2. Apply policy or shock parameters.
3. Solve and compare outputs.

Use consistent naming for scenarios to make reports reproducible.

Generic batch mechanics for parameter grids, policy grids, reference comparisons,
frontier selection, sensitivity screens, and closure checks live in
`JCGERuntime.Experiments`. Model packages remain responsible for their own model
builders, indicators, and interpretation of results.

Starting with `JCGERuntime` v0.1.2, independent experiment grids can also use
process-based distributed execution:

```julia
records = JCGERuntime.Experiments.run_grid(specs;
    runner = run_experiment,
    execution = :distributed,
    workers = 8,
    worker_modules = [:MyModelPackage],
)
```

Serial execution remains the default. The distributed mode is meant for
parameter-space and policy-grid exploration where each experiment can be solved
independently.

When the aim is to choose policy settings subject to an outcome constraint,
see [Policy Optimization](optimization.md).

## Troubleshooting

- Check validation reports before solving.
- Confirm that all calibration outputs map to block parameters.
- For PATHSolver issues, confirm the license string and solver availability.

## Next steps

- [Blocks guide](blocks.md) for reusable components.
- [Closures & Checks](closures.md) for closure diagnostics.
- [Calibration guide](calibration.md) for data workflows and schema details.
- [Output guide](output.md) for reporting and exports.
