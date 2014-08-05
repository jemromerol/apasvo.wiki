## Welcome to the APASVO wiki!

APASVO is a graphical tool to perform onset detection and picking in seismic traces in an easy and user friendly way. To do that, APASVO implements three different automatic picking algorithms: STA-LTA [\[1\]](#ref1), AMPA [\[2\]](#ref2) and Takanami's AR-AIC algorithm [\[3\]](#ref3). Using APASVO you can read a seismic trace stored in a text or binary file, configure and apply one of the picking algorithms included, view and/or edit manually the results if necessary, and finally save either the list of detected onsets to CSV format or the estimated characteristic function to text or binary format.

APASVO is a multiplatform tool that works on Windows, Linux and OS X. Prebuilt packages of APASVO are available for Windows and Linux, you can download them [here](https://github.com/jemromerol/apasvo/releases). It is licensed under GNU [GPLv3](http://www.gnu.org/licenses/gpl-3.0.html) license, giving users the freedom to use, distribute and even modify the code (as long as the modified version is also distributed as free software under the GPL license). APASVO is currently at an early stage of development, meaning it is open to new features and changes.

### Main features:

* Three different picking algorithms available: STA-LTA [\[1\]](#ref1), AMPA [\[2\]](#ref2) and Takanami's AR-AIC algorithm [\[3\]](#ref3). 
* Design concepts and proper functionality from DSP and audio processing tools: scrolling, zooming, panning, playbacking... 
* Detection mode: Find all characteristic function's peaks which value is over a threshold value.
* Signal envelope, spectrogram and estimated characteristic function visualization.
* Manually editing of picked seismic events or picking new ones.
* Support for text and binary files containing seismic traces. Several data types (16, 32 or 64 bit PCM or float, little-endian or big-endian) are supported for binary raw data. 
* Save picked events to CSV format. It is a simple text-based format, easy to process, and readable from multiple tools like Matlab, Octave, MS Office, etc ... 
* The estimated characteristic function can be saved in both text and binary format. 
* Generated graphics can be saved to several image file formats (png, jpeg, gif ...). 
* A additional command-line tool, named apasvo-generator, to generate synthetic seismic traces to text or binary file format. 
* Another additional command-line tool, named apasvo-detector, that allows picking/detection of one or multiple files simultaneously from command line in either batch or supervised mode.


### Screenshots

[[[http://jemromerol.github.io/media/apasvo-screenshot-1.jpg|float|frame|align=left|height=200px]]](http://jemromerol.github.io/media/apasvo-screenshot-1.jpg)
[[[http://jemromerol.github.io/media/apasvo-screenshot-2.jpg|float|frame|align=left|height=200px]]](http://jemromerol.github.io/media/apasvo-screenshot-2.jpg)
[[[http://jemromerol.github.io/media/apasvo-screenshot-3.jpg|float|frame|align=left|height=200px]]](http://jemromerol.github.io/media/apasvo-screenshot-3.jpg)
[[[http://jemromerol.github.io/media/apasvo-screenshot-4.jpg|float|frame|align=left|height=200px]]](http://jemromerol.github.io/media/apasvo-screenshot-4.jpg)
[[[http://jemromerol.github.io/media/apasvo-screenshot-5.jpg|float|frame|align=left|height=200px]]](http://jemromerol.github.io/media/apasvo-screenshot-5.jpg)
[[[http://jemromerol.github.io/media/apasvo-screenshot-6.jpg|float|frame|align=left|height=200px]]](http://jemromerol.github.io/media/apasvo-screenshot-6.jpg)
###  References

<a name="ref1">[1]</a>	Trnkoczy, A. (2002). Understanding and parameter setting of STA/LTA trigger algorithm. IASPEI New Manual of Seismological Observatory Practice, 2, 1-19.

<a name="ref2">[2]</a>	Álvarez, I., García, L., Mota, S., Cortés, G., Benítez, C., & De la Torre, A. (2013). An Automatic P-Phase Picking Algorithm Based on Adaptive Multiband Processing. Geoscience and Remote Sensing Letters, IEEE, Volume: 10, Issue: 6, pp. 1488 - 1492

<a name="ref3">[3]</a>	Takanami, T., & Kitagawa, G. (1988). A new efficient procedure for the estimation of onset times of seismic waves. Journal of Physics of the Earth, 36(6), 267-290.

<a name="ref4">[4]</a>	Peterson, Jon. "Observations and modeling of seismic background noise." (1993): 93-95.