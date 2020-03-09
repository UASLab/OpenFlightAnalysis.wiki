Wiki to define the oData Format. 

# Purpose of standard format
Provide a standard data representation for post-flight type data processing.
Preserve sufficient meta-data to support analysis (such as CG location, Calibrations, etc.)


# Principles
1. Read/Write from differing storage formats to support Aura/Goldy3/PX4
2. Verbose and consistent signal/parameter naming.

# Types of Analysis (Use Cases)
* Rigid body System/Parameter ID.
* Off-line EKF assessment.
* Flight / Sim comparisons
* 

# Types of data sets (??)
Flights - a full flight data set including required metadata.

Segments - short-ish sections of flight data to be analyzed. Metadata is provided from flight definition. Particularly useful for Goldy3 data as a segment no longer requires hierarchy of Controllers and can be collapsed.


# Naming Conventions
A verbose naming convention is defined to provide sufficient clarity to support **both** aircraft flight analysis and simulation. This is ugly an cumbersome but provides sufficient detail and self-documentation in segments of the code where details of reference frames, coordinates, and units are easily misrepresented (EKF, EOM, and auxillary/sensor models are prime examples).

## Reference Frames and Coordinate Systems
Always in Capital
* I – Earth Centered Inertial (ECI)
Non-rotating frame, Origin fixed at Earth Center
* E – Earth Centered Earth Fixed (ECEF)
ECEF frame rotates with respect to ECI frame, Origin fixed at Earth Center
* G – Geographic/geocentric 
Spherical earth model, coordinates are in lat, long, alt
* D – Geodetic (ex. WGS84)
Oblate type earth model, WGS84 is an example in use by GPS, coordinates are in lat, long, alt
* N – 'NED' Local level frame, origin at aircraft CG, x-North, y-East, z-Down (NED is often used solely as a Coordinate system in which case the origin is static at a defined reference location)
* U – 'ENU' Local level frame, origin at aircraft CG, x-East, y-North, z-Up (ENU is often used solely as a Coordinate system in which case the origin is static at a defined reference location)
* A – Airmass (Atmospheric = wind + gust + turbulence)
* S – Structural, origin at nose (typical); Coordinates: x-Aft, y-Right, z-Up
* B – Body frame, origin at aircraft CG; Coordinates: x-Fwd, y-Right, z-Down
* S – Stability, origin at aircraft CG; B rotated about y by angle of attack
* W – Wind, origin at aircraft CG; S rotated about z by angle of sideslip
* IMU - Frame attached to IMU; coordinates aligned with B
* GPS - Frame attached to GPS; coordinates aligned with B


## Conventions and Notation
* a – Acceleration
* v – Velocity 
* r – Position
* wDot – Rotation acceleration
* w – Rotation rate
* s – Orientation
* t - time
* temp - temperature
* pres - pressure


## Units
Internal storage and operations use SI units, radians for all angles.
Signals and Parameters should all contain units
'p' is used to present 'per', as in: 'meters per second squared' -> mps2

* m - meters
* s - seconds
* r - radians
* d - degrees (typically not used internally)
* N - Newton
* Pa - Pascal

## Examples
General: _Measure_ of _Element_ in _Frame_ with respect to _Frame_ in `CoordSystem`, units of _units_.

* a_BI_B_mps2 – Acceleration of frame B wrt frame I, in coordinate system B, units of m/s^2
This can be shortened to a_B_mps2 in many cases where the frames are implicitly understood without ambiguity.
* aX_B_mps2 - Acceleration X-component.
* rIMU_S_m – Position of the IMU in coordinate system S, units of m. (Implict that IMU is wrt S frame)
