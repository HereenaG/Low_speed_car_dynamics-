# References

## Core model
- **Rajamani, R.** — *Vehicle Dynamics and Control*, 2nd ed., Springer 2011 — source of the kinematic (§2.2) and dynamic (§2.3) bicycle models.

## Low-speed / singularity-free tire models
- **Koo, S.-M. & Tan, H.-S.** — *Dynamic-Deflection Tire Modeling for Low-Speed Vehicle Lateral Dynamics*, ASME JDSMC 129(4), 2007 — slip angle from deflection ratio; only model experimentally validated at exactly zero speed.
- **Maurice, J.P. & Pacejka, H.B.** — *Relaxation Length Behaviour of Tyres*, Vehicle System Dynamics 27, 1997 — first-order force lag; non-singular but predicts zero force at standstill.
- **Canudas de Wit, C., Olsson, H., Åström, K.J. & Lischinsky, P.** — *A New Model for Control of Systems with Friction*, IEEE TAC 40(3), 1995 — LuGre bristle-deflection state model.

## Tire force laws
- **Pacejka, H.B.** — *Tire and Vehicle Dynamics*, 3rd ed., Butterworth-Heinemann 2012 — brush/Fiala derivation (§3.2.1) and turn slip (§3.2.4).
- **Freudenstein, S.** — *Luftreifen bei Schräg- und Kurvenlauf*, Deutsche Kraftfahrtforschung No. 152, 1961 — peak aligning moment at zero wheel speed.
- **Patterson, V., Thornton, S.M. & Gerdes, J.C.** — *Tire Modeling to Enable MPC of Automated Vehicles From Standstill to the Limits of Handling*, AVEC'18 — affine brush model with saturated denominator.

## Low-speed control approaches
- **Kong, J., Pfeiffer, M., Schildbach, G. & Borrelli, F.** — *Kinematic and Dynamic Vehicle Models for Autonomous Driving Control Design*, IEEE IV 2015 — states that any tire model becomes singular at low speed.
- **Ge, Q., Li, S.E., Sun, Q. & Zheng, S.** — *Numerically Stable Dynamic Bicycle Model for Discrete-time Control*, IEEE IV 2021 — backward-Euler discretization.
- **Zhang, Y., Takács, D. & Orosz, G.** — *From Donuts to Drifting and Beyond*, Vehicle System Dynamics 2025 — slips normalized by wheel speed, admits negative speeds.

## Nonholonomic mechanics
- **Qin, W.B., Zhang, Y., Takács, D., Stépán, G. & Orosz, G.** — *Nonholonomic Dynamics and Control of Road Vehicles*, Nonlinear Dynamics 110(3), 2022 — Appellian pseudo-velocity choice; eliminates configuration singularities, rigid wheels only.
- **Orosz, G., Vörös, I. & Takács, D.** — *On the Handling Dynamics of Automated Vehicles: An Appellian View*, CISM vol. 620, Springer 2026 — assumes V constant throughout.

## NSAID / AVTC
- **Elsberry, A.H., Dawkins, J.J., Mao, A.M. & Whitcomb, L.L.** — *Nullspace Adaptive Identification of Plant and Actuator Model Parameters for Underactuated Ground Vehicles*, MECC/IFAC 2024.
- **Elsberry, A.H., Dawkins, J.J. & Whitcomb, L.L.** — *Nullspace Adaptive Velocity Controller for Ground Vehicles*, IEEE RA-L 10(7), 2025.
- **Mao, A.M., Moore, J.L. & Whitcomb, L.L.** — *Adaptive Identification of Second-Order Mechanical Systems with Nullspace Parameter Structure*, IEEE CDC 2024.
- **Harris, Z.J., Mao, A.M., Paine, T.M. & Whitcomb, L.L.** — *Stable Nullspace Adaptive Parameter Identification of 6-DOF Plant and Actuator Models for Underactuated Vehicles*, IJRR 42(12), 2023.
