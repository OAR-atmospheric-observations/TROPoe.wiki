As one of the motivations for TROPoe was to provide an improved retrieval for the ARM AERIs, and due to the fact that D.D. Turner has been part of the DOE ARM program since the mid-1990s, the format of the output file is guided by the ARM data philosophy.  Similarly, for each observation type, there will be readers (options) to allow the ARM data to be read in easily.  The primary feature of the ARM data format is the time fields: “base_time” is the number of seconds since 1 Jan 1970 at 00:00:00 UTC, and “time_offset” is an array of times that are added to base_time to specify the actual times for each sample in the output file.  To make it easier for the user, we only include a maximum of a single day worth of data in a netCDF file, and the 8-digit date is given in the filename.  We also include the field “hour” in the output file, which is the hour from 00 UTC on the given date. 

The original version of this retrieval was called AERIoe, which had the AERI serving as the master instrument and all other observations were interpolated to the sample times of the AERI.  However, we can also run the retrieval in MWR mode (i.e., without an IRS instrument), but this requires an additional key-value pair in the VIP file to indicate that the MWR is the master instrument as it is possible (and often done) to include both the IRS and MWR in a single retrieval.  If you desire to use the MWR as the master instrument (i.e., there won’t be an IRS dataset included), then this key-value pair must be added to the VIP: `irs_type` = –1. 

## Infrared spectrometer
### Basic instrument / measurements
At the moment, TROPoe is configured to use downwelling spectral infrared radiance data from two instruments: the AERI (manufactured by ABB) and the ASSIST (manufactured by LRtech).  (The mention of any particular vendor does not imply endorsement in any way).  The ASSIST and AERI are essentially identical instruments from both a philosophical and dataset perspective.  Both instruments measure downwelling spectral radiance using an interferometer with a 1 cm maximum optical path delay, regularly view two high-emissivity blackbody targets operating at a warm (usually 60 degC) and ambient temperatures, account for instrument issues like detector nonlinearity, finite field-of-view self-apodization, and spectral calibration using a metrology laser.  Due to the use of complex arithmetic in the calibration process (Revercomb et al. 1988), the uncertainty for each observed infrared spectrum is provided and is an important input (along with the radiance spectrum itself) to TROPoe.  Explicit details on the hardware and calibration software of the AERI are provided by Knuteson et al. 2004a, 2004b, and Minnett et al. 2000.  A paper describing the details of the ASSIST is not yet published, but the calibration approach is very similar to the AERI (Luc Rochette, personal communication).  The key point here is that we can model the AERI and ASSIST using an identical approach in the forward model within TROPoe.

As part of the on-board processing by the instrument, the AERI and ASSIST each product three primary files per day.  These are:

* The “channel 1/A” radiance file, which is the spectral radiance from the MCT detector and typically spans from 530 to 1800 cm-1.  For some “extended range systems, the lower wavenumber region may start at 400 cm-1.  Some important calibration data is stored in this file.
* The “channel 2/B” radiance file, which is the spectral radiance from the InSb detector and typically spans from 1800 to 3000 cm-1.  Note that the channel 2 data are not currently being used by TROPoe.
* The “summary” file, which contains spectral uncertainty for each radiance observation and a lot of the instrument housekeeping data.

The ARM program decided in the mid-1990s to split the summary file into two data streams, which they call “summary” and “engineering”.  Ultimately, TROPoe needs input from both of those data streams.  However, the raw AERI data has all of the needed housekeeping in the one summary file.  Some groups, such as the CLAMPS team, process the raw AERI summary file into a single netCDF file, and thus we will list the same path in the VIP file for both.  Details on this below.

### The IRS block in the VIP file
Thus, the AERI data may come in slightly different file formats depending on if ARM ingested the data to netCDF or one of the various ingest scripts used by the community did.  Furthermore, the ASSIST data format is slightly different still.  Thus, the first keyword needed in this block is “irs_type”, which will specify which type of data that is being read.  This keyword currently can assume these values:

* 1 - the data are in the ARM data format, and we will need to read in the irsch1, irssummary, and irsengineer files
Note: TROPoe can also operate using irsch2 data (i.e., data from the 1800-3000 cm-1 range that is available from the ASSIST and AERI).  Using data from channel 2 requires that different spectral regions are selected using the VIP keyword “spectral_bands”.  However, using channel 2 data is very exploratory at this time and is not encouraged without discussion with the TROPoe authors
* 2 - the raw AERI data were converted to netCDF using the University of Wisconsin – Madison / Space Science Engineering Center (SSEC) “dmv2cdf” application, which is part of their “AERI Armory”.  This expects the channel 1 files to be named yyyymmddC1_rnc.cdf and the summary files to be named yyyymmdd_sum.cdf.  The engineering path must point to the summary file
* 3 - the raw AERI data were also converted by dmv2cdf, but the files are named differently: channel 1 files are yyyymmddC1.RNC.cdf and summary files are named yyyymmdd.SUM.cdf.  Again, the engineering path must point to the summary files
* 4 - the raw AERI data were converted by dmv2cdf, but the channel 1 and summary files were renamed to conform to the ARM naming convention.  Again, the engineering path must point to the summary files
* 5 - the native ASSIST netCDF files produced by the instrument
* -1 - this is a special entry that is used to specify that (a) there will be no IRS data input and (b) that the MWR is consider the “master” instrument.  It is likely this particular option will be removed and a new more intuitive keyword added in the future.

Assuming the `irs_type` > 0, then the code will read in IRS data.  (Note that we anticipate updating the codebase to reading in other IRS dataset, such as the REFIR-PAD, in the future and thus additional irs_type values will be added).  The next few keywords are required to find the needed data:

* `irsch1_path` – the path to the channel 1 data (e.g., `/data/sgpaerich1C1.b1`)
* `irssum_path` – the path to the summary data
* `irseng_path` – the path to the engineering data, but this should be identical to the irssum_path for `irs_type = {2,3,4,5}`. 

The AERI and ASSIST both use a gold-plated scene mirror to direct radiance from different directions into the interferometer.  There are versions of both instruments that look in multiple elevations.  For example, during the RHUBC-2 field campaign (Turner and Mlawer 2010), the AERI was configured to collect data from both zenith and 60 degrees off zenith.  The ASSIST is designed to provide not only zenith radiance observations, but also provides radiance observations of both black bodies in its channel 1 output file.  Both instruments include a field in the channel 1 file that is named `sceneMirrorAngle` that captures the elevation angle of this mirror when the sample was collected.  TROPoe needs to know what angle is associated with the zenith angle.  Typically, this is 0 deg for the ASSIST and 180 degrees for the AERI.  Thus, we need to specify the value of this keyword in the VIP file to identify the proper zenith angle for TROPoe:

* `irs_zenith_scene_mirror_angle` – the unit of this is degrees.

However, there are times when the AERI’s `sceneMirrorAngle` is set to -9999; fortunately, in this case, all of the radiance data are zenith views so setting the value of this keyword to -9999 will allow the code to process the data correctly.

There is a very simple quality control check applied that identify obviously bad spectra before the processing occurs.  This test looks at the mean brightness temperature in the 675-680 cm-1 window, which provides an estimate of the near surface air temperature.  There are two keywords that specify the minimum and maximum temperature; observations outside these bounds are assumed to be bad and are skipped.  If the environment is significantly warmer or colder than the default values for these two keywords, then add the keywords to the VIP file and redefine their limits to something that is more appropriate for the environment. 

```
irs_min_675_bt = 263 K
irs_max_675_bt = 313 K
```

Another keyword that may be useful is `irs_noise_inflation`.  As indicated above, both the AERI and ASSIST provide estimates of the random uncertainty in the observation, and this is used for the retrieval.  However, if the user expects that the code is trying to overfit the spectral radiance (i.e., that the noise estimate may be too small), then this keyword can be used to increase the observed noise by a multiplicative factor.  Generally speaking, we consider this more of an experimental keyword and it isn’t used in typical operational processing.

There are many other experimental keywords in the IRS block.  These are primarily associated with performing sensitivity tests associated with various calibration factors used in the IRS calibration.  These are discussed in the appendix.

### Noise filtering
When the AERI was first developed, the standard sampling strategy was to view the sky continuously for 3 minutes, and then each calibration blackbody for 2 minutes, resulting in a single spectrum every 7 minutes.  However, this was found to convolve clear and cloudy radiances into the average spectrum, which makes it much harder for retrieval algorithms to separate out the signals.  In the early 2000’s, the sampling strategy changed to “rapid scan” mode, wherein the sky averaging period was reduced to ~15 seconds; typically, 6 to 8 sky samples are collected before the blackbodies are viewed.  This results in a markedly larger random noise level in the AERI data.  The ASSIST has chosen to use a similar rapid scan sampling strategy.  To reduce the random error, a principal component noise filter for IRS spectra was developed (Turner et al. 2006).  We highly recommend that this noise filter be applied, especially if the data you are analyzing were collected in broken sky conditions.  This noise filtering is applied to the channel 1 radiance data before TROPoe is executed.  Eventually, this capability will be made available via another container; in the meantime, contact D.D. Turner for implementation details if you desire to use it. 

The sampling strategy of the IRS instrument, whether or not it has had the noise filter applied, and desired the temporal resolution of the retrieval all should be considered when setting an important keyword “avg_instant”, which can take on 3 values:

* 1 – take the instantaneous sample closest to the middle of the averaging period
* 0 – average all of the spectral observations found in the tres averaging period, and decrease the average noise value by the square root of the number of samples in the retrieval
* -1 – average all of the spectral observations found in the tres averaging period, but use the average noise in the retrieval (i.e., do not decrease it by sqrt(N)).

A few thoughts here.  If `tres = 0`, then all three of these options for `avg_instant` yield the same results.  However, if `tres > 0` then we recommend you either use `avg_instant = 1` or `avg_instant = -1` in your processing, as we have found that using `avg_instant = 0` results in TROPoe overfitting the data and the quality of the resulting retrievals is poor.  Using `avg_instant = 1` is recommended if the IRS data have been noise filtered, as using `avg_instant = -1` will convolve clear and cloudy scenes in the averaging process (if the sampling period has broken clouds overhead). 

## Microwave radiometer
### Basic instrument / measurements
There are a multitude of ground-based microwave radiometers available to the operational and research community.  For thermodynamic profiling, the most common models are the MP-3000 (manufactured by Radiometrics; Solheim et al. 1998) and the HATPRO (manufactured by Radiometer Physics; Rose et al. 2005).  (Again, mention of any particular vendor does not imply endorsement in any way). Both of these radiometers make multiple measurements along the side of the 22.2 GHz water vapor absorption line (i.e., the K-band) and the side of the 60 GHz oxygen complex (i.e., the V-band).  However, radiometers have also been built to take advantage of the much stronger 183.3 GHz water vapor band, especially for profiling in the Arctic (e.g., Cimini et al. 2009).  Additionally, some MWRs have only a few channels (e.g., ARM’s two and three channel systems; Cadeddu et al. 2013), and including observations from any of these MWRs provides additional constraints to the retrieved profiles and cloud properties.  Thus, TROPoe was designed to use any set of microwave frequencies. 

In all of these cases, the basic measurement made by the MWR is the downwelling sky brightness temperature at several frequencies.  Often, the MWR is collecting data at multiple elevation angles, as this increases the optical depth along the path and thus can provide additional information to the retrieval (e.g., Crewell and Löhnert 2004).  TROPoe uses two different VIP blocks to handle the zenith and off-zenith (i.e., elevation scan) observations.

The sky brightness temperature observations (henceforth called Tbsky) can be arranged in the input file a couple different ways.  One way is to store the data as a set of 1-dimensional time-series, with each frequency having a different field name; e.g., the ARM 2-channel microwave radiometer data files have the fields tbsky23 and tbsky31.  A second way is to have a single 2-dimensional field, perhaps called tbsky, where the two dimensions are time and frequency.  In this case, we need to provide in the VIP file the name of the field that contains the frequency information.  In both of the previous cases, elevation scans may be interspersed within the zenith observations and thus a separate field is used to identify the elevation angle for each sample (the name of this field must also be specified in the VIP file).  A third case, which is used heavily in Europe, is where the MWR data have been quality controlled using software developed at the University of Cologne; a trademark of this format is that they use a 3-dimensional matrix to encode the elevation scans as a function of time, frequency, and elevation. 

The MWR community has typically used an elevation angle of 90 degrees as the zenith angle.  We adopt that strategy here, and only data that point in this direction will be included using the configuration in this `mwr_type` block.
 
Unlike the IRS observations, most MWRs do not provide uncertainty estimates for the observed brightness temperatures.  Thus, the user needs to indicate, via the VIP, the uncertainty level that should be assumed for each frequency.  TROPoe will assume that these uncertainties are uncorrelated. 

The bandpass typically used in MWRs is between 50 to 1,000 MHz, depending on vendor and frequency channel.  TROPoe models each channel using a central wavelength; i.e., it does not perform a high-spectral resolution run which is then convolved with the filter bandpass.  As some radiometers use a double-side passband (i.e., measuring two specific bandpasses on either side of a set frequency point), this does possess challenges in properly simulating the radiometer’s observation.  TROPoe has adopted the perspective that each MWR frequency channel can be represented with a single “center wavelength”, wherein that frequency is specified in the VIP file for each brightness temperature frequency.

Lastly, many MWRs have exhibited what appears to be radiometric biases in their brightness temperature observations.  TROPoe allows the user to specify, again via the VIP, a brightness temperature offset that should be added to the observation at each frequency before the retrieval begins.

### The MWR block in the VIP file
* `mwr_type` – the type of zenith pointing data
  * 1 – all Tbsky data arranged as a series of 1-dimensional time-series. 
  * 2 – all Tbsky data arranged as a single 2-dimensional field (frequency by time)
  * 3 – the data arranged following the Univ Cologne data format
* `mwr_path` – the path to the MWR data (again, starting from `/data`)
* `mwr_rootname` – the rootname of the MWR data file
* `mwr_elev_field` – the name of the elevation field. If all data are zenith, then omit this
* `mwr_freq_field` – the name of the frequency field, if `mwr_type = 2`
* `mwr_n_tb_fields` – the number of Tbsky fields to use in the retrieval
* `mwr_tb_field_names` – the name of the Tbsky field(s).  If `mwr_type = 2`, then this is a single name.  If `mwr_type = 1`, then a comma-delimited list with the name of the `mwr_n_tb_fields` in the netCDF file to read (note that the order of the names should match the order of the frequencies listed below)
* `mwr_tb_field1_tbmax` – a very simple QC test, wherein the observed brightness temperature of the first field listed above must be below this value.  [D.D. Turner uses a simple rule-of-thumb wherein if the observed Tbsky at 31 GHz is above 100 K, then it is raining; thus, he usually lists this frequency first and sets this threshold to 100 K]
* `mwr_tb_freqs` – a command-delimited list of central frequencies, in GHz, to use for each of the `mwr_n_tb_fields` channels
* `mwr_tb_noise` – the random noise level, in K, to assume for each of the `mwr_n_tb_fields` channels
* `mwr_tb_bias` – the bias error, in K, to assume for each of the `mwr_n_tb_fields` channels.  This will be added to the observed `Tbsky` values

### MWRscan_type (describe each, including format)
If the MWR is collecting data at elevation angles other than zenith, then the user can include these observations using this block.  As indicated above, the MWR community has traditionally used 90 degrees as the zenith elevation.  Some MWRs only scan in a single half-plane (i.e., from near 0 degrees to 90 degrees), whereas others scan in the entire plane (i.e., from 0 degrees through 90 degrees to near 180 degrees).  Typically, these full-plane scans are done with “equal elevation” angles on both sides of zenith; i.e., if there is a 10-degree observation there will also be one at 170 degrees.  TROPoe assumes the atmosphere is plane-parallel when treating these elevation scans, and thus these equal elevation scans are modeled exactly the same way.  Azimuthal scans are ignored, for the same plane-parallel assumption. 

The MWRscan block has a very similar set of keywords as the mwr_type block above; just use “mwrscan_” in place for each “mwr_” in the above list.  Note that the number of Tbsky fields used in the mwrscan_ block does not have to be the same as in the mwr_ block; for example, Crewell and Löhnert (2004) recommend only using the more-opaque channels in the V-band in elevation scans.  However, we do recommend that if you use some of the same channels in both the mwr_ and mwrscan_ blocks that they have the same center frequencies, noise levels, and Tb bias offsets.
There are two new keywords that are unique to the mwrscan_ block that are not in the mwr_ block.  These are associated with the elevation scans:

* `mwrscan_n_elevations` – the number of elevation angles to use
* `mwrscan_elevations` – the elevation angles to use in the retrievals (comma-delimited)

As an illustration, suppose that a MWR is regularly scanning and the elevation scans are 10, 25, 40, 90, 140, 155, and 170 (which are then repeated ad nauseum).  The 90-degree scan should be handled using the mwr_ block.  Suppose you would like to include only the 10, 25, 40, and 140 degree scans in your retrieval (e.g., let’s pretend that the 155 and 170 degree data are obscured by trees or something).  Then the mwrscan_n_elevations should be equal to 4, and the mwrscan_elevations = 10, 25, 40, 140.
 
### Bias determination / correction
Most MWRs use an internal noise diode to provide a second reference point (the primary reference being an internal ambient temperature blackbody target) for calibration.  There are multiple ways to calibrate the noise diode; e.g., so-called TIP curves and external liquid nitrogen (LN2) cooled blackbodies.  Both methods have strengths and weaknesses.  However, many radiometers demonstrate drift in the radiometric calibration of one or more channels with time.  This can result in spectral Tbsky observations that are aphysical; i.e., there does not exist an atmospheric state that will satisfy the spectral observations.  This is one example where a bias correction scheme can be useful.  The second is when the sky is clear but the retrieval is providing LWP >> 0 g/m2; this is usually attributed to a bias in the more transparent K-band channels.  The mwr_tb_bias and mwrscan_tb_bias keywords enable the user to apply a brightness temperature offset to one or more channels before the retrieval is performed.  Details on how to determine these biases is shown in the appendix.

## Surface met
Many sites where either IRS or MWRs are located has surface meteorological stations that measure atmospheric pressure, temperature, and relative humidity with in-situ probes.  Indeed, most MWRs have sensors like this integrated into the instrument.  These met observations provide additional information to the retrieval, and are especially useful for MWR-only retrievals (e.g., Guy et al. 2022).  Here are the keywords needed to include surface met observations into the retrieval:

* `ext_sfc_temp_type` –one of multiple values, indicating what data format to expect
  * 1 – use ARM met data
  * 2 – use NCAR ISFS data
  * 3 – use CLAMPS MWR met data
* ext_sfc_temp_rep_error – size of the representativeness error (deg C) to add to the surface met observation
* ext_sfc_wv_type – one of multiple values, indicating what data format to expect
  * 1 – use ARM met data
  * 2 – use NCAR ISFS data
  * 3 – use CLAMPS MWR met data
* ext_sfc_wv_mult_error – multiplier to scale the random error of the surface water vapor mixing ratio uncertainty
* ext_sfc_wv_rep_error – size of the representativeness error (g/kg) to add to the surface water vapor mixing ratio observation
* ext_sfc_path – path to the surface met data file (e.g., /data/surface_met).  Note this path is used for both the temperature and water vapor data
* ext_sfc_relative_height – height of the surface station relative to the height of the IRS scene mirror (if irs_type > 0) or MWR (if irs_type < 0)
* ext_sfc_pres_type – one of multiple values
  * 0 – use the internal IRS pressure (if irs_type > 0) or MWR pressure
  * 1 – use ARM met data
  * 2 – use NCAR ISFS data
  * 3 – use CLAMPS MWR met data

The code is currently set to read three basic file types.  Here are the fields needed from each:
1. ARM met: base_time, time_offset, atmos_pressure [kPa], temp_mean [degC], and rh_mean [%RH]
2. NCAR ISFS: base_time, time_offset, pres [hPa], tdry [degC], rh [%RH]
3. CLAMPS MWR met data: base_time, time_offset, sfc_pres [hPa], sfc_temp [degC], sfc_rh [%RH]

> Note that, for the surface met, the basic assumption is that the temperature is measured with a random uncertainty of 0.5 degC,

### Basic instrument / measurements
In-situ meteorological measurements are very common, and typically measure atmospheric pressure, ambient temperature, and relative humidity.  (Wind and precipitation observations, which are also made by most met stations, are not used by TROPoe).

### ext_sfc_XX_type (describe each)
TROPoe has the ability to read in in-situ met data from a range of different sources.  These are the sources that are currently available within TROPoe, and the fields that are read in:
ARM surface met data: base_time (single value, time since 1970-01-01 00:00:00 UTC), time_offset (array, seconds since base_time), atmos_pressure (array, kPa), temp_mean (array, degC), and rh_mean (array, %RH).
NCAR ISFS met data: base_time (single value, time since 1970-01-01 00:00:00 UTC), time (array, seconds since base_time), pres (array, hPa), tdry (array, degC), and rh (array, %RH)
MWR met data: base_time (single value, time since 1970-01-01 00:00:00 UTC), time_offset (array, seconds since base_time), {sfc_pres,p_sfc} (array, hPa), {sfc_temp,t_sfc} (array, degC or degK), and {sfc_rh,rh_sfc} (array, %RH).  Note this is the only option for the surface met input where the code checks the units of the temperature field to look for “K”, “k”, or “Kelvin” and if found, will convert it to Celcius.
Note that the moisture field is always assumed to be in relative humidity [units %RH].

### Assumed uncertainties
The user has the ability, via the VIP file, to specify the random error in the in-situ temperature and relative humidity observations.  This is done via the VIP keywords ext_sfc_temp_random_error and ext_sfc_rh_random_error.  The default values for these two VIP values are 0.5 degC and 3.0 %RH, respectively.  The uncertainties are propagated in the standard way to provide the uncertainty in the surface-level water vapor mixing ratio value.  Note that the ambient pressure is assumed to have zero uncertainty.

## Ceilometer
The retrieval will always assume there is a cloud somewhere in the atmosphere (unless the user disables the cloud retrieval by setting both retrieve_lcloud and retrieve_icloud to zero in the VIP file – which is not recommended).  Thus, the algorithm needs to have some information on how high to place this cloud, should it exist. (It will not exist if the retrieved liquid water path and ice cloud optical depth are zero within their uncertainties).  Note that currently the measured cloud base height from the ceilometer (or the default value, if that is used) is assumed to have no uncertainty.

### Basic instrument / measurement
The ceilometer is a simple attenuated backscatter lidar that is designed to identify the lowest height that has a markedly larger backscatter return above the background value. Ceilometers are commercially available from many different vendors, and are typically deployed around airports.  Many experimental research sites will include ceilometers as part of the instrument complement due to their rugged automated capability, simplicity of use, and the importance of having observations of the cloud base height.  The desired unit for cloud base height within TROPoe is km above ground level (AGL), where the 0 km AGL is the height of the master instrument (either the IRS or MWR).

### Possible formats
There are multiple different readers implemented within TROPoe, selected using VIP.ceil_type:
1. ARM ceilometer data: base_time (single value, time since 1970-01-01 00:00:00 UTC), time_offset (array, seconds since base_time), and first_cbh (in m AGL).  Files should be named *ceil*yyyymmdd*.
2. ASOS/AWOS ceilometer data (also known as the Blumberg ingest): base_time (single value, time since 1970-01-01 00:00:00 UTC), time_offset (array, seconds since base_time), and cloudBaseHeight (in km AGL).  Files should be named either *ceil*yyyymmdd* or *cbh*yyyymmdd*
3. NOAA CLAMPS Doppler lidar fixed point (zenith) data: base_time (single value, time since 1970-01-01 00:00:00 UTC), time_offset (array, seconds since base_time), and cbh (in km AGL).  Files should be named either *dlfp*yyyymmdd*
4. ARM Doppler lidar vertical motion moment datastream: base_time (single value, time since 1970-01-01 00:00:00 UTC), time_offset (array, seconds since base_time), and dl_cbh (in m AGL).  Files should be named *dlprofwstats*yyyymmdd*.
5. JOYCE Vaisala ceilometer data: base_time (single value, time since 1970-01-01 00:00:00 UTC), time_offset (array, seconds since base_time), and first_cbh (in m AGL).  Files should be named *ct25k*yyyymmdd*.
6. JOYCE Jenoptic ceilometer data: time (array, unix time + 2.0828448e+09 in seconds), cbh (in m AGL).  Files should be named *CHM*yyyymmdd*
7.E-PROFILE ceilometer data: time (array, unix time in days), cloud_base_height (a 2-d matrix, will use the first level, units of m AGL, and vertical_visibility (array, units m AGL).  Files should be named L2*yyyymmdd*.  If the CBH <= 0 and visibility > 0, then the latter will replace the former.

