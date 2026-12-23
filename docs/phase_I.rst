Benchmark Phase 1 - Full Wake, Neutral ABL
=============================================

Logistics
---------

..

* **Goal**: Simulate a full wake situation of two wind turbines in a near-neutral atmospheric boundary layer and the partial load regime of the power curve.

.. 

* Start Date: **02.11.2026**
* Submission Date: **06.01.2027**

..   

* Zenodo data link:  `https://zenodo.org/records/23778805 <https://zenodo.org/records/23778805?token=eyJhbGciOiJIUzUxMiJ9.eyJpZCI6ImMxZjMwOTM1LWVhZGYtNDA2NC05NTMyLTUzZTdmZGJjYzEwNSIsImRhdGEiOnt9LCJyYW5kb20iOiIyNzVmODBmOGJkMDg4MDAzM2IxYWFmNWUzMWRiMTBjZCJ9.Gi8sqjCBkktLV3XT94l-PuUEFZ8EaeamSoHarZ90CYsT20rEwsJh52PpHmDnTkJFq7tmeMyNc5tfFAL6aaDrEQ>`_
* :doc:`/turbine_model` description
* :doc:`/submissions`
* Submission NetCDF template: https://zenodo.org/records/25392057
* Submission upload directory: 'https://syncandshare.desy.de/index.php/s/5zaScPqE8K7TFTD'

..

* The benchmark is composed of an ensemble of six 10-minute periods with similar characteristics, as described below. You are expected to at least carry out a simulation of the average of all cases. If your model allows and you have the resources, you may also run the individual cases and submit those separately in one file per case as described in the submission instructions. 

Case Selection
-----------------------------
The benchmark cases are selected based on specific meteorological thresholds to isolate periods of interest that represent distinct atmospheric conditions. 

.. list-table:: Data Filtering Criteria
   :widths: 30 70
   :header-rows: 1

   * - Parameter
     - Condition
   * - Wind Speed Threshold
     - 8 m/s < U < 10 m/s
   * - Wind Direction Sector
     - 258.5° < Ψ < 262.5°
   * - Atmospheric Stability
     - \|dθ\| < 0.75 K / 100m
   * - Turbine Availability
     - OPUS1 and OPUS2 in normal operation, with OPUS1 producing power P > 1 MW
   * - Measurement Availability
     - Mast + Nacelle lidar + Profiling lidar + MWR
  
Filtering is based on regular 10-minute averages in first place. Adjustment to most stationary periods on a minute-scale is done manually in a second step.

.. .. image:: images/2025-2026_filtering.png
..   :width: 80%

The following meteorological conditions are observed at hub height (92 m) in the inflow for the determined periods after the filter:


.. list-table::
   :widths: 20 15 15 15 15 15 15 15
   :header-rows: 1

   * - Parameter
     - 19.12.2025, 15:25
     - 21.02.2026, 14:30
     - 21.02.2026, 16:10
     - 01.03.2026, 02:30
     - 05.04.2026, 18:12
     - 16.05.2026, 18:14
     - Average
   * - case no.
     - 1
     - 2
     - 3
     - 4
     - 5
     - 6
     - av
   * - U / m/s
     - 9.3
     - 8.8
     - 9.7
     - 9.2
     - 9.3
     - 7.8
     - 9.0
   * - Ψ\ :sub:`Wind` / °
     - 261.3
     - 262.2
     - 260.3
     - 261.7
     - 260.6
     - 261.3
     - 261.2
   * - σ\ :sub:`Ψ,Wind` / °
     - 4.1
     - 5.0
     - 3.2
     - 5.0
     - 5.0
     - 4.1
     - 4.4
   * - Ψ\ :sub:`OPUS1` / °
     - 260.3
     - 263.0
     - 260.4
     - 261.9
     - 262.3
     - 262.2
     - 261.7
   * - Ψ\ :sub:`OPUS2` / °
     - 264.3
     - 266.6
     - 258.5
     - 261.0
     - 259.0
     - 261.0
     - 261.7
   * - TI / %
     - 8.6
     - 10.1
     - 9.3
     - 10.7
     - 10.9
     - 12.2
     - 10.3
   * - α
     - 0.22
     - 0.35
     - 0.26
     - 0.21
     - 0.26
     - 0.24
     - 0.28
   * - dθ / K / 100 m
     - -0.22
     - 0.72
     - 0.56
     - 0.23
     - 0.23
     - 0.31
     - 0.30


Variable explanations:
^^^^^^^^^^^^^^^^^^^^^^

- **U**: Mean horizontal wind speed, defined as :math:`U = \sqrt{u^2 + v^2}` (in m/s).
- **Ψ**\ :sub:`Wind`: Mean wind direction (in °).
- **σ**\ :sub:`Ψ,Wind`: Standard deviation of the wind direction (in °).
- **Ψ**\ :sub:`OPUS1`, **Ψ**\ :sub:`OPUS2`: Mean orientation / yaw angle (or measured direction) of OPUS1 and OPUS2 (in °).
- **TI**: Turbulence intensity, defined as :math:`\mathrm{TI} = \sigma_U / \overline{U}` (in %).
- **α**: Wind shear exponent (power-law / Hellmann exponent, dimensionless).
- **dθ**: Vertical potential temperature gradient, indicating atmospheric stability (in K / 100 m).


Inflow Data
-----------

To create a high-quality, continuous atmospheric dataset for the benchmark, data from multiple instruments are processed, interpolated, and merged into a single vertical profile. The primary instruments include an IEC-compliant meteorological mast, a ZX300 wind profiling lidar (ZX), a Windcube-200S long-range lidar (WLS), and an RPG-HATPRO-G5 microwave radiometer (MWR).

Diurnal Cycle
^^^^^^^^^^^^^^

Wind profile and potential temperature time-height plot up to 2000 m. On 21 February 2026 and 01 March 2026, the long-range lidar for vertical profiling is not available, so that only ZX300 profiling data up to 300 m is shown.

19.12.2025

.. image:: images/phase1/202512191525_wind_diurnal.png
  :width: 50%
.. image:: images/phase1/20251219_theta_diurnal.png
  :width: 50%

21.02.2026

.. image:: images/phase1/202602211430_wind_diurnal_zx.png
  :width: 50%
.. image:: images/phase1/20260221_theta_diurnal.png
  :width: 50%

01.03.2026

.. image:: images/phase1/202603010230_wind_diurnal_zx.png
  :width: 50%
.. image:: images/phase1/20260301_theta_diurnal.png
  :width: 50%

05.04.2026

.. image:: images/phase1/202604051812_wind_diurnal.png
  :width: 50%
.. image:: images/phase1/20260405_theta_diurnal.png
  :width: 50%

16.05.2026

.. image:: images/phase1/202605161814_wind_diurnal.png
  :width: 50%
.. image:: images/phase1/20260516_theta_diurnal.png
  :width: 50%


At the ground station of the microwave radiometer, we observe the following diurnal cycles:

.. image:: images/phase1/ground_met_diurnal.png
  :width: 60%


Data of the ground met station can be found in the file: *phase1_ground_met.nc*


Vertical Grid and Temporal Averaging
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
All measurement data is aggregated into 10-minute temporal intervals. To ensure consistency across different sensor heights, the raw data is linearly interpolated onto a standardized vertical grid ranging from 10 m to 1000 m above ground level, with a strict vertical resolution of 2 m. 

Wind Profile Combination (Mast and Lidars)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The wind speed and wind direction profiles are constructed using a tiered approach that prioritizes mast measurements, blending them with lidar data at higher altitudes.

*   **Lidar Merging:** The ZX and WLS lidar profiles are first combined. In regions where both lidars provide valid data, their values are averaged (using a circular mean for wind direction).
*   **Bias Correction:** The combined lidar profile is bias-corrected to match the meteorological mast. The offset is calculated at the highest overlapping valid mast measurement, and this scalar shift is applied to the entire lidar profile. For wind direction, this correction calculates the shortest angular difference.
*   **Splicing:** The final profile utilizes the mast data where available. For wind speed, lidar data fills the heights above the mast, and a power-law extrapolation (fitted to the lowest 200 m of the raw data) acts as a fallback if lidar data is missing. For wind direction, mast data is strictly used above 30 m, falling back to lidar data at other heights, with the topmost valid measurement forward-filled if high-altitude data is absent. 

This yields the following profiles up to 1000 m:

.. image:: images/phase1/202512191525_wspeed_pro.png
  :width: 30%
.. image:: images/phase1/202602211430_wspeed_pro.png
  :width: 30%
.. image:: images/phase1/202602211610_wspeed_pro.png
  :width: 30%
.. image:: images/phase1/202603010230_wspeed_pro.png
  :width: 30%
.. image:: images/phase1/202604051812_wspeed_pro.png
  :width: 30%
.. image:: images/phase1/202605161814_wspeed_pro.png
  :width: 30%

In the rotor layer, including turbulence as error bars, interpolated from mast sonics and cup anemometers:

.. image:: images/phase1/202512191525_wspeed_pro_rotor.png
  :width: 30%
.. image:: images/phase1/202602211430_wspeed_pro_rotor.png
  :width: 30%
.. image:: images/phase1/202602211610_wspeed_pro_rotor.png
  :width: 30%
.. image:: images/phase1/202603010230_wspeed_pro_rotor.png
  :width: 30%
.. image:: images/phase1/202604051812_wspeed_pro_rotor.png
  :width: 30%
.. image:: images/phase1/202605161814_wspeed_pro_rotor.png
  :width: 30%


Data of all single cases can be found in the file: *phase1_interpolated_profiles.nc*

Potential Temperature Combination (Mast and MWR)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
A continuous potential temperature profile is generated by combining the high-resolution mast data with the MWR measurements. The MWR data is interpolated to the exact height of the topmost valid mast temperature measurement, and an offset is applied to force agreement at this boundary. The bias-corrected MWR profile is spliced above the mast data, and the combined dataset is interpolated to the 2 m target grid.



Combined profiles
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
For a single case-study simulation, we suggest an averaged profile of all cases. The spread and the averaged profile is shown here:

.. image:: images/phase1/profiles_combined.png
  :width: 80%

The data can be found in the file: *phase1_average_profile.nc*


Q&A
------------------

* Which case do I simulate?
 * The benchmark is composed of an ensemble of six 10-minute periods with similar characteristics, as described below. You are expected to at least carry out a simulation of the average of all cases. If your model allows and you have the resources, you may also run the individual cases and submit those separately in one file per case as described in the submission instructions. 
* How do I simulate my inflow?
 * In general, you are free to simulate it with your own choices. We provide a single inflow profile for each case which we assume to be homogenous across the rotor plane. A common practice would be to stretch the profile across the whole inflow plane. 
* How do I choose the RPM of the wind turbines?
 * We provide the wind turbine model which contains a look-up table for RPM over wind speed. Interpolate the data to the wind speed that your simulation produces at each wind turbine location and choose the appropriate RPM accordingly.
* How do I set up an engineering model?
 * For engineering models like PyWake, Floris or Foxes, there is the WiValdi_setup.json in the Zenodo repository.
* How is yaw-misalignment defined?
 * Nacelle yaw misalignment angles corresponding to each turbine in the layout. The angle offset is specified in clockwise direction, i.e. Ψ\ :sub:`Wind`-Ψ\ :sub:`OPUS`.
* How is TI defined?
 * We are calculating TI from sonic anemometers, since those instruments resolve the broades range of turbulence, including small scales with a resolution of 10 Hz.

.. math::

   \begin{aligned}
   U &= \sqrt{u^2 + v^2} \\
   \mathrm{TI} &= \frac{\sigma_U}{\overline{U}}
   \end{aligned}

* Which range is used to calculate dθ?
 * The value that is given in the overview table is calculated between 112m and 72m, i.e. hub height +-20m. We tried to give a value which is matching the other values at hub height. The temperature gradient is however not linear and depends on the range that you select for the calculation.
* Which resolution should the submitted data have?
 * Please extrapolate/interpolate to a resolution of 2m for all data, the inflow, the rotor and the wake.
* Where to upload the simulated data?
 * Please use this link for uploading: 'https://syncandshare.desy.de/index.php/s/5zaScPqE8K7TFTD'
 * If you have problems or prefer to create your own upload link, please let the benchmark leads know.
* How to name the submission file? 
 *  The file name should be ``IEA_WiValdi_ phasenr _ casenr _ solver _ contact .nc``, e.g. ``IEA_WiValdi_phase1_av_WRF_JohnDoe.nc``. 
* Why are also instantaneous snapshots at specific time steps requested?
 * We request both instantaneous and time-averaged fields. While our analysis will primarily focus on the time-averaged fields, the instantaneous fields are important for characterizing the resolved turbulence and identifying potential physical mechanisms that may explain differences in the results obtained from the different models.
 * Instantaneous fields allow us to analyse spatial spectra and investigate the different turbulent scales in more detail, identify coherent structures and flow organization, and perform quadrant analysis to better understand momentum transport in the atmospheric boundary layer and the turbine wake.
* Can we add the power and RPM of the turbines to the submission file?
 * Yes, upon multiple requests, it is added now in ``output_file_IEA_final_v3.nc`` here https://zenodo.org/records/25392057. 
* Is rotor power P in the output file supposed to be electrical or rotor power?
 * It is the electrical power.
* Shaft tilt, precone and overhang are not listed. Should I took the NREL 5 MW values (5 \°, 2.5 \°, 5 m)?
 * Yes. But we also do not expect it to have a large impact on the results.
*  Is :math:`x = 0` at the rotor plane or at the tower base? 
 * Please use the rotor plane.
*  Regarding the temporal output: 11 time steps with snapshots every minute from :math:`t_0` to :math:`t_0 + 10` min, with the averages taken over those 10 minutes, is this correct?
 * Yes, please use an online calculation for the time averaging if possible. If not, average over the 11 time steps you have as snapshots.
*  Do you have a preference for sign convention Fn and Ft?
 * Yes, positive in positive x-direction just like the wind speed (:math:`F_n>0` when :math:`loading>0`).

   
