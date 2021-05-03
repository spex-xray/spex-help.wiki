We are working towards improving SPEX by adding more features and flexibility.  
Your comments, suggestions, and contributions are welcome.  

**New models**

* _Updated reflection model_  
Priority: high  
What it is: We need a reliable quasi-continuum model (including relativistic blurring / Compton scattering) against which we can study any high-resolution intervening features with XRISM/X-IFU. In principle, relxill can be plugged in as a “user” model but its spectral resolution is too poor, and the implementation as “user” model is not optimal. Should we “make” relxill for Spex using the same ingredients (in consultation with J. Garcia?). Or shall we come up with our “own product”? 

* _3D projection models (supernova / cluster)_  
Priority: high/medium  
What it is: spherically symmetric 3D models with some parametrized dependence of e.g. temperature, density, velocity, and either nei (SNR) or cie (cluster) spectra associated with each shell; projected to generate a model in a specific 2D region (typically annulus, more difficult if region shape is more complex). Existed in old Spex but need to check if they still work in the new Spex structure and if we need to implement more flexibility. Even though spherical symmetry is still a coarse approximation, this would be much better and more realistic than the usual single-temperature (or even 2T) fits, and allow to easily include some higher spatial resolution information (e.g. radial gradients from Chandra) into the analysis.

* _Xride – ISM absorption (dust+gas)_  
Priority: medium/high  
What: We currently have an interstellar dust absorption model in Spex (‘amol’). Aim to update this using recent lab measurements. ‘Level 0’: basic model with little flexibility; purpose: account for ISM absorption when studying other sources (AGN/XRB); intended to be available for both Spex/Xspec. ‘Higher level’:  more flexibility, can be used to study dust size distribution and chemical composition (intended for Spex only).

* _Transition from optically thick to optically thin zones of broad line region_  
Priority: medium(?)  
What it is: a type of “3D projection” model for the broad line region, accounting for the presence of multiple zones with various optical depths. Similar things exist in Cloudy and Xstar but none of them is harnessing the power of the pion model. 

* _Tpho – timing spectroscopy_  
Priority: medium  
What it is: time-dependent photoionization model; currently being tested on data by Daniele Rogantini. The plan is to implement more flexibility in the model and in the output format. 

* _Time-dependent electron-ion equilibration_  
Priority: ?  
What it is: time-dependent nei (in a similar vein as Tpho but for collisional rather than photoionization). Important for SNR science.

* _Kappa distribution_  
Priority: medium  
What it is: there is a suggested method to decompose a power-law tail of the electron distribution into a sum of Maxwellians, that Spex can easily handle. However, it needs to be tested if this method is robust, and to implement it into a model. Could be important especially for SNR science with XRISM/X-IFU.

* _Charge exchange_  
Priority: low/medium  
What it is: ‘cx’ model already exists in Spex. May be already sufficient for XRISM. The highest priority item would be to check how this CX model impacts ion concentrations in the CIE model. The ion concentrations of the CX model itself should also be revised (lower priority). Beyond this, significant improvements depend on obtaining better atomic cross sections. It has been suggested an MSc student could help compile updates from literature that could be useful in this sense.

* _Resonant scattering and radiative transfer_  
Priority: low/medium  
What it is: A way to account for radiative transfer effects using Monte Carlo simulations already exists, but this is unwieldy for a real-time fit procedure. Another idea would be to use pre-calculated or parametrized “escape factors”. Need to design a clever implementation for this.

* _Broad-band emission from disk corona (beyond X-rays)_  
Priority: low  
What it is: flux at other wavelengths (optical/UV) is important for determining the input to/outcome of the pion model. Broad-band emission models exist in literature (e.g. by Chris Done) and could be implemented into Spex.

**New functionalities**

* _Include uncertainties of atomic models_  
Priority: high  
What: An analytic approximation exists for the flux uncertainty of a certain line as a function of its intensity (paper submitted by Liyi). It is very important that this simple approximation is included in Spex and usable before the XRISM launch. Ultimately we would like to improve on this by consulting with theory/literature but it is likely that this first approach already meets most “XRISM-era” needs.

* _Modern statistical methods_  
Priority: low in the short term, high in the long term  
What: by using a modular approach to Spex, one could use certain elements of it (such as the model calculations) while bypassing the Spex “fit” command, replacing it with other statistical methods already developed outside the Spex environment. This could incorporate e.g. Bayesian priors, inference methods, neural network emulators, hierarchical modeling, joint fits between different missions, PSF scattering / deconvolution using existing image, links to instrument simulators such as simx, SIXTE, Marx, allowances for cross-calibration between instruments, and imposing more complex mathematical relations between parameters of different models.

* _Remove specific line/s from model_  
Priority: finished  
What: The option to remove (currently up to 10) specific lines from a model (for instance in case the line strength/position clearly does not agree with the data, or if the line strength/position are of interest to be measured explicitly by the user, the line can be replaced by a Gaussian with free normalization/centroid).

* _Label strong lines / instrumental features_  
Priority: ?  
What: This feature existed in an older version of Spex. Some care is required in cases of line blends (e.g. fold the model with the arf to determine which of several nearby lines has the highest count rate). Could make Spex attractive to users who are relatively new to high-resolution spectroscopy.


