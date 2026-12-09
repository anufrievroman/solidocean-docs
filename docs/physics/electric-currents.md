---
description: >-
  Direct currents in the conductors of a 3D structure: the potential, the
  current density, resistances and the Joule heat.
icon: bolt
---

# Electric currents

`physics = "electric"` solves for the electric potential V(r) in the conductors of the model, with Ohm's law **J** = σ**E** = −σ∇V and charge conservation ∇·**J** = 0:

$$
\nabla\cdot(\sigma\,\nabla V) = 0
$$

with the electrical conductivity σ of each material. It is the stationary heat equation with k replaced by σ, so it shares the elements, the assembly, the selections and the solvers of heat transfer. One scalar unknown sits at every node of a conductor.

The currents settle at once: there is no capacitance and no inductance in the model, so a drive that alternates slowly (the kHz currents of a 3ω measurement, say) gives at every instant the stationary field scaled by the instantaneous current.

## Conductors and insulators

A material conducts when it has an electrical conductivity `sigma` (S/m, isotropic). One without it, or with `sigma = 0`, is an insulator:

* Only the elements of conductors enter the system, so insulators are not part of the problem at all. The faces of a conductor against an insulator are insulating, like its free faces.
* The potential is defined only in conductors that carry current. In insulators it is not defined, and neither is it in a conductor that touches no terminal (an isolated pad): such a conductor carries no current and is left out too. Both are NaN in the results, grey in the field view and gaps in line plots.

The conductivity may depend on the temperature `T` (K), evaluated at the problem's `temperature`:

```toml
[[materials]]
name = "Pt"
sigma = "9.4[MS/m] / (1 + 3.9e-3[1/K]*(T - 293.15[K]))"

[electric]
temperature = "Tc"        # a variable, which a sweep can step for R(T)
```

## Terminals

Faces without a terminal are **insulating**: n·**J** = 0. Terminals use the [selections](../model-file.md#selections) of every other condition:

| Terminal | Condition | Implementation |
| --- | --- | --- |
| `potential` | V = V₀ on the faces (0 V is a ground) | the nodes of the faces are held at V₀ and removed from the system |
| `current` | a total current I through the faces, which share one potential V_t | the nodes of the faces are merged into one unknown, V_t, which receives I in the right-hand side |

A current terminal is an ideal contact, an equipotential like a metal lead bonded over its whole face. Its potential comes out of the solution, which is the voltage a current source would read. A model needs at least one potential terminal: without a ground, the potential is only defined up to a constant.

## Discretisation

With a test function v, the weak form is

$$
\int_\Omega \sigma\,\nabla v\cdot\nabla V = \sum_t I_t\,v_t
$$

over the conducting elements Ω, which gives K V = I. Here K = ∫σ∇N·∇N is the conductance matrix and I holds the currents fed in at the current terminals. Quadratic elements reproduce a linear potential exactly, so a uniform bar gives Ohm's law to round-off.

After the solve, the current through each terminal is the residual K V summed over its nodes. These residual currents conserve charge exactly, so the currents of all terminals add up to zero.

## Joule heat and resistance

The current releases the Joule heat

$$
Q = \mathbf{J}\cdot\mathbf{E} = \sigma\,|\nabla V|^2 \quad [\mathrm{W/m^3}],
$$

whose integral is the power fed in, Σ V_t I_t. This gives the most accurate resistance: between a terminal at V₀ and the ground, R = V₀² / ∫Q, and with a current terminal, R = ∫Q / I². Both converge faster than a current read from a surface integral of **J**, because the energy of a finite element solution is more accurate than its gradients.

## Fields and quantities

| Field | Meaning |
| --- | --- |
| `V` | potential (V), NaN where no current flows |
| `Ex`, `Ey`, `Ez` | electric field −∇V (V/m), NaN where no current flows |
| `Jx`, `Jy`, `Jz` | current density σ**E** (A/m²), 0 outside the conductors |
| `Q` | Joule heat σ\|**E**\|² (W/m³), 0 outside the conductors |

Because **J** and Q are zero outside the conductors, `integral(Q)` over the whole model is the total power. Reduce V and **E** over a conductor instead, e.g. `mean(V, "Line")`.
