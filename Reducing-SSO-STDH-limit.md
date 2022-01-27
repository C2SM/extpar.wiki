Together with implementation of a new digital elevation model (DEM) data set MERIT/REMA for use in EXTPAR and ICON, numerical experiments by Günther Zängl showed that there is reason to reduce the hard-coded limit of 10m SSO-STDH in EXTPAR to a value of 1m.
In that case, more grid points are processed for computation of SSO parameters and verification results show that this is in most regions of the world beneficial for the ICON forecast performance.

Below are difference plots for SSO-SIGMA, SSO-GAMMA, and SSO-THETA (grid 0026_R03B07_G) of using limit 10m vs. limit 1m in EXTPAR. Regions where the smaller limit has an impact are e.g. Antarctica, Sibiria, Greenland.

![diff_0026_3](https://user-images.githubusercontent.com/29729271/151314463-0d82ac74-e46f-48ce-8bbe-d7576c72615b.png) ![diff_0026_0](https://user-images.githubusercontent.com/29729271/151314483-54a8bee6-ce08-4284-aeb6-3e8dbed790e5.png) ![diff_0026_5](https://user-images.githubusercontent.com/29729271/151314496-c2ce0e19-ef02-45b6-90a4-2fccafc0ad9a.png)


