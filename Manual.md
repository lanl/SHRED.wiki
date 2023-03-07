---
author:
- A. J. White
date: 2022-11-14
title: "SHRED: Stochastic and Hybrid Representation Electronic structure
  by Density functional theory"
---

# Inputs Description

The code is fortran based and uses fortran namelists for the input
scheme. In the working simulation directory it looks for a single file
called 'input'. The input contains a series of namelists (and a couple
faux-namlists) which can appear in any order. Generally the namelists
correspond to different (not all required) aspects of the calculations/simulations. They are:

task_list\
parallel_groups\
simulation_grid\
system_parameters\
xc_functional\
thomas_fermi\
element_list\
numerics\
FFT\
Time_Dependent\
Kubo_Greenwood\
Stopping_Power\
positions\
velocities\
k_points

The namelists appear in the input with the format:\
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\
&namelist_name\
inputs_1= value_for_input_1\
inputs_2= value_for_input_2\
\...\
/

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\
\
In subsections we will describe list, show it's options with defaults in
the namelist format, and then describe the options individually. Note
that only non-default values are required, and that some options negate
the need for others. A default of $-1$ typically indicates either no
default allowed (though the quantity may be definable through other
options).

## task_list

The task list lists options for what types of calculation you would like
to perform.\
\
&tast_list\
read_density_from_file=.false.\
read_orbitals_from_file=.false.\
run_Time_Dependent=.false.\
run_Kubo_Greenwood=.false.\
run_Stopping_Power=.false.\
calculate_current=.false.\
initial_orbital_free=.false.\
Cheby_Filter=.false.\
/\
\
read_density_from_file: (.true.) Read a text file 'density.dat' to
obtain the starting density. This density is printed on the 3D grid by
the code, but allows transfer across machine, in contrast to the restart
files. (.false.) will cause SCF cycle to run.\
\
run_Time_Dependent: (.true.) Run either molecular dynamics (SCF done
each timestep) or electronic/nonadiabatic dynamics to run (real-time
TDDFT each step). (.false.) No dynamics, just a single-point
calculation. Related name_lists: Time_Dependent\
\
run_Kubo_Greenwood: (.true.) Calculate Linear Response Onsager
Coefficients, Electrical conductivity, Electrical Thermal Conductivity,
and Electrical Thermopower. (.false.) No calculation. Related
name_lists: Kubo_Greenwood\
\
calculate_current: (.true.) At each Real-time TDDFT timestep calculate
the electrical current in the system. (.false.) Don't calculate. Related
name_lists: Time_Dependent\
\
run_Stopping_Power: (.true.) Perform Stopping Power (Average force on a
High energy projectile) simulation with TDDFT (.false.) Don't perform.
Related name_lists: Stopping_Power, Time_Dependent\
\
Cheby_Filter: (.true.) Use Chebychev Filtering in eigensolver, see
https://doi.org/10.1016/j.cpc.2014.10.015 (.false.) Use LOBPCG,
https://doi.org/10.1137/S1064827500366124, or RMM_DIIS if set\
\
RMM_DIIS: (.true.) Use RMM_DIIS in eigensolver, see
https://doi.org/10.1016/0927-0256(96)00008-0 (.false.) Use LOBPCG, or
Cheby_Filter if set\
\
initial_orbital_free: (.true.) Before first Kohn-Sham SCF calculation,
perform and orbital-free DFT calculation to generate an initial density;
(.false.) start SCF for HGH PP with bare potential (*i.e.* no Hartree or
XC potential) or atomic electron densities provided by PP for PAW.
Chemical potential is initialized to 0.\

## parallel_groups

This section deals with how ranks are assigned for the MPI computation\
\
&parallel_groups\
n_k\_point_groups=1\
n_band_groups=1\
by_node=.false.\
/\
\
n_k\_point_groups: (number of processor divisions by k) the first level
of processor parallelism is over k-points. The ranks are divided into
n_k\_point_groups, with one or more k-points per group. Number of
k-points must divide by n_k\_point_groups, which may require some
checking if symmetry is used.\
\
n_band_groups: (number of processor divisions by the bands) the second
level of processor parallelism is over the bands/orbitals. Each k group
is sub-divided into n_band_groups, with one or more bands per group.
Groups can contain both stochastic and deterministic bands. Related
name_lists: system_parameters\
\
**NOTE:** The final level of parallelism is over space / planewaves (FFT
domain) and is determined by the quotient of the total number of ranks
and the product of the 2 groups.\
\
by_node: (.true.) ranks are distributed so all spatial decomposition
(FFT's) reside on same node. That is, each wavefunction is fully stored
on a node, all FFT's can be done on-node. Generally faster for sDFT.
(.false.) this is not forced.\

## system_parameters

This section deals with some physical and convergence parameters for the
problem.\
\
&system_parameters\
Temperature_eV= -1\
Density_gcc = -1\
N_k\_points =1\
Number_of_elements = -1\
Number_of_KS_orbitals = 0\
Number_of_stoch_vect = 0\
Number_of_buffer_orbitals = 0\
Number_of_smoother_orbitals = 0\
N_kpoints= -1\
k_divisions = -1 -1 -1\
k_shift = 0.0 0.0 0.0\
Time_Reversal_Symmetry=.false.\
kx=0.0\
ky=0.0\
kz=0.0\
Replica_x=0\
Replica_y=0\
Replica_z=0\
/\
\
Temperature_eV : (number greater than 0, real) the electron and ion
temperature in electron volts\
\
Density_gcc : (number greater than 0, real) the system density in grams
per cubic centimeter, uses the mass of all atoms to calculate the box
lengths. 'Length_angst' can be specified in simulation_grid namelist
which will allow Density_gcc to be ignored.\
\
N_kpoints: (integer greater than 0) The number of manually specified
k-points\
\
k_divisions: (3 integers greater than 0) The number of MP grid k-points
(N_kpoints $\to$ product(k_divisions)), k-points include Gamma by
default (only symmetric around Gamma if k_divisions is odd in all 3
directions. )\
\
k_shift: (3 reals) A shift in all the k-points calculated when
k_divisions \> 1\
\
Gamma: (logical) True: k-points requested by k_divisions \> 1 includes
shift so that Gamma is included. False: k-points are symmetric around
Gamma if k_divisions is odd. Default is true\
\
Time_Reversal_Symmetry: (logical) True: k-points reduced by TRS. False:
explicitly keep all k-points. Default: False\
\
Replica_x/y/z: (integer) Number of explicit replications for each
direction of your provided cell to create a supercell. A value of 1
means the cell is twice the length of the orginal in that direction, a
value of 2 means the cell is three times the original length, etc. The
computational grid, number of atoms, number of KS orbitals etc. are
increased proportionally to the supercell. Number of stochastic vectors
is not changed.\
\
Number_of_elements = (integer greater than 0) The number of elements in
the simulation bulk. Does not include the projectile in stopping power
calculations. Related name_list: element_list\
\
Number_of_KS_orbitals = (integer non-negative) The number of
deterministic (eigenstate) Kohn-Sham orbitals\
\
Number_of_stoch_vect = (integer non-negative) The number of stochastic
vectors used to calculate the density\
\
Number_of_buffer_orbitals = (integer non-negative) The number of
'buffer' orbitals, buffer orbitals are used to improve the accuracy of
the eigenstates, but they are not used to constrain the stochastic
vectors or to calculate density. They can help when using few
deterministic orbitals with large weight in combination with stochastic
vectors. Particularly they help when the Cheby_Filter option is used for
the eigensolver.\
\
Number_of_smoother_orbitals = (integer non-negative, less than or equal
to Number_of_KS_orbitals ) The number of KS_orbitals which are only
partially weighted. Used in combination with stochastic vectors to
prevent SCF oscillation due to orbital rearrangement during
optimization.\
\
SPECIAL NOTE: Setting all orbitals/vect to 0 initiates orbital-free DFT
calculation. If N_kpoints greater than 0: need to add the following
section to input file:\
\
&kpoints\
$k_x$ $k_y$ $k_z$ $k_{weight}$\
\...\
/\
\
\
 sum of k_weights must add to 1.0

## xc_functional

The section defined the exchange correlation functional using the LIBXC
library. Some functionals define exchange and correlation separately
while others define one combined functional. Only LDA and GGA allowed at
the moment. Names and References available at :
https://www.tddft.org/programs/libxc/functionals/\
\
&xc_functional\
exchange_correlation= 'NONE'\
exchange= 'LDA_X'\
correlation='LDA_C\_PZ'\
/\
\
exchange_correlation: (string) The name of a combined exchange
correlation functional\
\
exchange: (string) The name of an exchange functional\
\
correlation: (string) The name of a correlation functional\
\
SPECIAL NOTE: Only LDA and GGA type functionals are currently supported

## tf_functional

This section defines some parameters for the Orbital Free Kinetic
Energy/Entropy Functional and some numerical parameters for the orbital
free minimization\
\
&tf_functional\
lambda=1.0\
gamma=1.0\
energy_eps=1e-12\
brent_eps=1e-3\
max_iter=2000\
update_type=2\
dynamic_kedp=.false.\
/\
\
lambda: (real number) A weight for the von Weizäcker term in the KEDP\
\
gamma: (real number) A weight for the local (Thomas-Fermi like) term in
the KEDP\
\
energy_eps: (real number, hartree) The convergence criterion for the
energy in orbital-free minimization\
\
brent_eps: (real number) The convergence for the brent mixing in
orbital-free minimization\
\
max_iter: (integer greater than 0) The max number of iterations in
orbital-free minimization\
\
update_type: (1) Fetcher Reeves; (2) Polak Ribiere\
\
dynamic_kedp: (.true.) use the White & Collins Dynamic Kinetic Energy
Functional in TD-Orbital-Free-DFT; (.false.) No dynamic functional, just
Thomas Fermi Von Weizsäcker

## simulation_grid

This section defines the simulation grid, it can be defined using the
box length or density and the number of grid points or the plane-wave
energy cutoff. For PAW both the regular grid and the fine grid must be
defined. Options for FFT and storage of functions on grid are also
defined here.\
\
&simulation_grid\
Nx=-1\
Ny=-1\
Nz=-1\
Ecut=-1.0\
Length_angst=-1 -1 -1\
Nx_fine=-1\
Ny_fine=-1\
Nz_fine=-1\
Ecut_fine=-1.0\
ecutsm=0.0\
ecutsm=0.0\
pruned_WF_FFT=.true.\
internal_FFT=.true.\
use_time_reversal_sym=.false.\
debug_TRS=.false.\
/\
\
Nx/Ny/Nz = (integer) the number of grid points in each direction.
Negative y or z copies value from Nx. If all Negative, Ecut is used to
define grid density\
\
Ecut : (real number positive) The Energy cutoff used to determine
$Nx = \sqrt{2 E_{cut}}*length_x*2/\pi$. Electron Volts\
\
Length_angst: (3 real positive numbers, x, y, z) The length of the box
in real space in angstroms, overrides the Density_gcc if specified.\
\
Nx/Ny/Nz or Ecut \_fine : The same but for the fine PAW grid (only needed for PAW)\
\
ecutsm : (real number positive) the range of the smoothing of energy
cutoff near Ecut edge. See: https://doi.org/10.1103/PhysRevB.93.205147
section 2B and appendix B. Electron Volts\
\
internal_FFT: (.true.) use SHRED's internal 3D FFT implementation (based
on FFTW 1D FFT's) (.false.) use FFTW's 3D FFT with no pruning and extra
transpose. Recommended only for debugging potential FFT issue.\
\
pruned_WF_FFT: (.true.) use SHRED's internal 3D FFT implementation with
pruning for the wavefunctions, 0's in reciprocal space (planewaves).
*I.e.* the WF's are 1/2 the size in each direction in reciprocal space.
(.false.) No pruning, recommended only for debugging FFT issue.\
\
use_time_reversal_sym: (.true.) discard $\approx$ half the planewaves
for wavefunctions on the Gamma-point grid ($k_x=k_y=k_z=0$) due to time
reversal symmetry (these WF's are real). Only available and recommended
for single-point and Born-Oppenheimer MD calculations, not available for
Kubo-Greenwood or real-time TD-DFT. (.false.) Keep the Gamma-point WF's
complex.\
\
debug_TRS: (.true.) remove time reversal symmetry even for the densities
and potentials, which are always real. Recommended for debugging only.
(.false.) use TRS to reduce number of stored planewaves for densities
and potentials in reciprocal space.

## element_list

This section defines the elements, the number of atoms and the
psudopotential scheme and associated files. The order must be consistent
in each. Note: Many of these parameters have no default and just have to
be specified.\
\
&element_list\
Number_of_atoms_of_element\
PP_file\
PP_type\
Projector_Application = 'None'\
Mass_amu\
radius = 3.5\
OH_factor=2\
frozen_positions=.false.\
thawed_positions=.false.\
frozen_velocities=.false.\
thawed_velocities=.false.\
/\
\
Number_of_atoms_of_element : (integer greater than 0, one number for
each element) The number of atoms of each element.\
\
PP_file: (string, one for each element) The filename for each
pseudopotential file. Only Abinit form HGH files are supported.
Specified files must be found in working directory.\
\
PP_type: ('HGH') HGH norm conserving pesudopotentials. ('None') No
Pseudopotential NOT YET SUPPORTED ('PAW') Projector Augmented Wave. 
Not available for TD-DFT or Stochastic Kubo-Greenwood
\
Projector_Application: The method for applying the non-local part of the
pseudopotential to wavefunction and calculating energy ('Real_Local')
Integrate in real space in a local sphere around atom;
 ('Reciprocal') Apply in Reciprocal space, requires integral
for each band and atom, Real space will still be used for forces for now
('None') only local
pseudopotential\
\
Mass_amu: (real number greater than 0 for each element) The element
atomic mass\
\
radius : For 'Real_Local' application, the radius of the sphere in
bohr.\
\
OH_factor: Used in Ono Hirose method for non-local pseudopotential
application. Not necessary for HGH pseudopotential. The projectors are
defined first on a grid of OH_factor\*N\_x,y,z size, then smoothed onto
the coarse grid (N\_x,y,z). This is described in:
https://doi.org/10.1103/PhysRevB.102.195118\
\
frozen_position: logical array one for each element, (.true.) the atoms
of this element all have frozen positions. (.false.) the atoms MAY move
in Time dependent calculations\
\
thawed_position: logical array one for each element, (.true.) the atoms
of this element are all free to move. (.false.) the atoms MAY be frozen
in Time dependent calculations\
\
frozen_velocities: logical array one for each element, (.true.) the
atoms of this element all have constant motion. (.false.) the atoms MAY
feel forces in Time dependent calculations\
\
thawed_velocities: logical array one for each element, (.true.) the
atoms of this element are all subject to forces. (.false.) the atoms MAY
have a constant motion in Time dependent calculations\
\
Note that frozen and thawed position/velocities cannot both be true for
the same element.

## positions

The list of positions as a fraction of the box length. The atoms must be
listed in order of their element as listed in &element_list. T/F
specifies if the atoms are thawed (T), i.e. allowed to move in a time
dependent calculation, or frozen (F), i.e. not allowed to move.\
\
&positions\
X Y Z T/F\
\...\
/\
\
The T/F column can be omitted (and will be ignored) for any element that
has thawed_positions or frozen_positions equal to .true..

## velocities

The list of velocities in atomic units. The atoms must be listed in
order of their element as listed in &element_list. T/F specifies if the
atoms are thawed (T), i.e. allowed to accelerate in a time dependent
calculation, or frozen (F), i.e. constant velocity. If all are set to 0,
and Thermostat (Time_Dependent namlist) is 'IsoKinetic', then velocities
will be intitialized randomly, if specified they will be scaled to match
temperature.\
\
&velocities\
X Y Z T/F\
\...\
/\
\
The T/F column can be omitted (and will be ignored) for any element that
has thawed_velocities or frozen_velocities equal to .true.

## Time_Dependent

This section defines the parameters of the Born Oppenheimer molecular
dynamics or real-time TDDFT calculation\
\
&Time_Dependent\
dt=-1\
total_time=-1\
nt=-1\
pulse_E0=0.0\
pulse_t\_max_field=-1.0\
pulse_w\_field=0.0\
pulse_tw=1.0\
pulse_t0=-10\*pulse_tw\
pulse_phase_field=0.0\
BOMD_or_RealTime='None'\
Thermostat='IsoEnergy'\
ERTS_steps=0\
SIL_rank=5\
err_allowed=1.0E-4\
/\
\
Only need to specify two of three: dt, total_time, nt dt : (real number)
time step in atomic units\
\
total_time: (real number) total simulation time in atomic units\
\
nt: (integer) Number of time steps\
\
The following define the time pulsed, spatially uniform, electric field
if used. Defined by:

$$E_{x,y,z}(t)=E0_{x,y,z} * \sin(\pi*(t-t0)/tw)^2*\cos(w_{field}*time+phase_{field})$$

if $w_{field} > 0$ or

$$E_{x,y,z}(t)=E0_{x,y,z} * \exp(-(t-t0)^2/(2*tw^2)) / (\sqrt{2*\pi}*tw)$$

if $w_{field} \le 0$.
\
pulse_E0 : (3 real numbers, x, y ,z) the field strength in atomic units\
\
pulse_t\_max_field : (real number) off-time for the pulse\
\
pulse_w\_field : (real number) frequency of the pulse atomic units\
\
pulse_tw : (real number) the width of the pulse in atomic units\
\
pulse_t0 : (real number) maximum time in atomic units, can be negative\
\
pulse_phase_field: (real number) the phase shift of the pulse.
unitless.\
\
BOMD_or_RealTime : ('None') skips time dependent calculation, ignoring
the task specification. ('BOMD') Born Oppenheimer molecular dynamics.
('RealTime') Real time TD-DFT using split iterative Lancoz propagation
or Chebychev expansions.\
\
ETRS_steps: (integer) maximum number of enforced time-reversal symmtery
steps used in real-time wavefunction propagation. A value of 0 means
only the explicit forward step is done. A value of 1 is a standard
semi-implicit propagation.\
\
SIL_rank: (integer) Maximum Split Iterative Lancoz matrix rank (should
be larger for longer time-steps), SIL may terminate if err_allowed is
reached\
\
err_allowed: (real) If the magnitude of the highest coefficient of the
SIL expansion is lower than err_allowed the propagator with finish. If
it is not finished when the full SIL_rank is reached the propagation
will split into 2 SIL steps (up to 4 splits), with the Hamiltonian kept
constant. Smaller err_allowed should correlate with smaller dt or larger
SIL_rank\
\
Thermostat: ('IsoKinetic') Constant ion kinetic energy (from
temperature) ('IsoEnergy') Constant total energy\

## Stopping_Power

This section defines the parameters of the Stopping Power calculation, a
special form of the RealTime Time_Dependent calculation (TDDFT) with
nonadiabatic atom(s). A High velocity projectile is inserted to the
system and the average force on that atom is calculated as it propagates
through the periodic box. Only a single projectile is allowed at the
moment\
\
&Stopping_Power\
Projectile_PP_file\
Projectile_PP_type\
Projectile_Projector_Application\
Projectile_Mass_amu\
Projectile_radius=3.5\
Projectile_OH_factor=2\
Projectile_R\
Projectile_V\
Constant_Velocity=.true.\
remove_BO=.false.\
t0=0.0\
/\
\
**Note:** The options prefixed with Projectile\_ have the same meaning
as in the &elements_list.\
\
Projectile_R: (3 real numbers between 0 &1) The initial position of the
projectile by fraction of box length.\
\
Projectile_V: (3 real numbers, atomic units) The initial velocity of the
projectile.\
\
Constant_Velocity: (.true.) The projectile is propagated with constant
velocity, good for calculating Stopping power vs velocity. (.false.)
Projectile can accelerate / decelerate.\
\
remove_BO: (.true.) if background atoms are all frozen, there will be a
large force which averages to 0 due to the periodic ground state
electron density and frozen atoms. This setting removes that force from
the reported Stopping_Power, making it easier to average over time.
(.false.) Just print SP based on full instantaneous force.\
\
t0: (real number, atomic units) The time when the running average of the
Stopping_Power starts, used to eliminate initial perturbation due to
'drop in' / charging of the projectile.

## Kubo_Greenwood

This section defines the parameters for the Kubo Greenwood linear
response calculation (electron transport) for the Onsager Coefficients,
the electrical conductivity, electronic thermal conductivity and
electrical thermopower. Kubo Greenwood calculations occur before Time
Dependent calculations, based on input atom positions. 

$$\sigma = L_{11}$$

$$\kappa = \frac{1}{T}(L_{22}-\frac{L_{12}L_{21}}{L_{11}})$$

$$\alpha = \frac{L_{12}}{T L_{11}}$$


KG calculations are done in the time domain yielding the correlation
function, $C_{mn}(t)$ with the relationship
$L_{mn}(\omega)=\mathcal{F}[ie^{-(\delta t/2)^2}C_{mn}(t)]/\omega$. This
Fourier transform and calculation of $\sigma$, $\kappa$ , $\alpha$ are done
by python post-processing script.\
\
&Kubo_Greenwood\
delta_eV=0.5\
omega_max_eV=100.0\
dw_eV=0.5\
min_energy_gap_au=1.0E-7\
SIL_rank=5\
err_allowed=1.0E-4\
filter_stoc=.false.\
/\
\
delta_eV: (real number, electron volts) The width of the Gaussian
approximating the delta function. It sets the length of the time signal
calculated, thus the minimum $\delta$ usable in post-processing\
\
omega_max_eV: (real number, electron volts) The maximum of the frequency
dependent linear response spectrum.\
\
dw_eV: (real number, electron volts) The spacing between points in the
spectrum.\
\
min_energy_gap_au: (real number, hartree) The energy below which
eigenstates are considered degenerate.\
\
**Note:** Additional options are only used for stochastic or mixed
Kubo-Greenwood and have same meaning as in &time_dependent namelist\
\
filter_stoc=(.true.) use the form defined by Baer et all in
https://doi.org/10.1103/PhysRevB.100.195101 Equation 4, (.false.) remove
the formally unnecessary $(1-f_{FD}(\hat{h}))$.

## numerics

This section is a catch-all for some numerical convergence criterion and
other parameters that may affect performance but not final result.
Mostly related the Eigensolvers and SCF mixing.\
\
&numerics\
lobpcg_soft_lock_thresh=1.0E-8\
diis_min_resnorm =1.0E-8\
lobpcg_inner_steps=8\
pulay_n=5\
pulay_k=3\
pulay_max_iter=100\
pulay_L2_eps=1.0E-5\
pulay_eig_eps=1.0E-9\
precondition_density=.true.\
cheby_inner_steps = 8\
lobpcg_PC_type=2\
diis_PC_type=2\
kerker_plasma=.false.\
kerker_A=0.6 (for HGH, 0.4 for PAW)\
kerker_B= (kerker_A/0.1)\
kerker_C= (2.0+kerker_A)/3.0\
kerker_Amin=0.0\
n_scf_delay=0\
lobpcg_n\_init= 1(if using Cheby_Filtering, 4 is RMM-DIIS)\
/\
\
lobpcg_soft_lock_thresh: (real number, unitless) LOBPCG criterion for
the value of the Residual before eigenvector is 'soft-locked' and is not
further optimized, but is still included in the Rayleigh Ritz step.\
\
lobpcg_inner_steps: (integer) The number of internal LOBPCG iterations
between big (all orbital) Rayleigh Ritz / SCF cycles.\
\
pulay_n: (integer) the number of retained potentials in the pulay mixing
scheme.\
\
pulay_k: (integer) the pulay mix occurs every k'th step, linear mix in
between steps.\
\
pulay_alpha: (integer) the linear mix coefficient.\
\
pulay_L2_eps: (real number, unitless) the convergence criterion for the
mixed SCF potential.\
\
pulay_eig_eps: (real number, Hartree) the convergence criterion for the
eigenvalues of the bands, or chemical potential for stochastic vectors.\
\
cheby_inner_steps: (integer) The number Chebychev expansion terms in the
Deterministic SCF Chebychev Filtering algorithm (not related to
stochastic Chebychev Fermi-operator expansions)\
\
lobpcg_PC_type : For LOBPCG (1) use a fixed preconditioner for the WF
residual; (2) use a preconditioner that depends on average Kinetic
energy of the WF diis_PC_type : For DIIS (1) use a fixed preconditioner
for the WF residual; (2) use a preconditioner that depends on average
Kinetic energy of the WF

kerker\_plasma: (.true.) use kerker density
residual preconditioner that depends on average density based Fermi
momentum. (.false.) use parameter based kerker density residual
preconditioner. kerker\_A/B/C/Amin: The density residual preconditioner,
*i.e.* the initial guess of the inverse dielectric, has the form :
$$\epsilon_0^{-1} = \text{MAX}[A_{min}, A(\frac{1.0}{B}+C^2G^2)/(1.0+C^2G^2)]$$
 This is a generalization of the Kerker preconditioners
used by Abinit and VASP.\
\
n_scf_delay: (integer, positive) Number of iterative (non)-SCF steps at
fixed initial density, used to generate good initial wave functions.\
\
lobpcg_n\_init: (integer, greater than 1) Number of SCF steps which
should be done with LOBPCG before switching to Chebychev Filtering or
RMM-DIIS. CF needs lowest eigenvalue, RMM-DIIS needs good initial WF's.
