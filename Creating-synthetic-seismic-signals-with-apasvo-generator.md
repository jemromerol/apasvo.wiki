The **apasvo-generator** tool allows you to generate sets of artificial seismic signals for test cases. It also allows to add background seismic noise to existing signals. 

Artificial earthquakes are generated at desired start point from white noise band-filtered and modulated by using different envelope functions for each band. 

Similarly, seismic background noise is modeled from white noise filtered by a noise model. The noise model is generated from real seismic noise observations according to Peterson's model (1993). 

In [bfirls](https://github.com/jemromerol/apasvo/tree/master/bfirls) directory, a file named [IAGPDS-bfirls.txt](https://github.com/jemromerol/apasvo/blob/master/bfirls/IAGPDS-bfirls.txt) is included containing FIR filter coefficients obtained from a seismic noise model generated from a set of 400 natural earthquakes recorded by the Andalusian Institute of Geophysics ([IAGPDS](http://iagpds.ugr.es)). You can use the contents of that file to model the seismic background noise generated with **apasvo-generator**. If you don't specify a noise model, white gaussian noise is used by default.



##Examples of use

***

```bash
$ python apasvo-generator.py -o example.out -f 100 -l 600 -t 200 -ep 5 -np 0
```
Generates a synthetic earthquake of the following characteristics:

* Earthquake power: 5.0 dB (`-ep 5`).
* Noise power: 0.0 dB (`-np 0`).
* Sample rate: 100 Hz (`-f 100`).
* Length: 600.0 seconds (`-l 600`).
* Arrival time: 200.0 seconds (`-l 200`).

Saves result to a file named _example.out_. Default format is binary (64-bits float).

***
```bash
$ python apasvo-generator.py meq.bin meq2.txt -f 50 -np 2 -fir coeffs.txt
```

Given two seismic signals, _meq.bin_ and _meq2.txt_, sample rate 50 Hz, adds background noise of 2.0 dB. Noise is modeled by a FIR filter whose coefficients are stored in a file named _coeffs.txt_.
Results will be saved to _eq00.out_ and _eq01.out_.

***
```bash
$ python apasvo-generator.py -o eq.bin -n 500 -l 3600 -t 100 -ep 2 -np 2 --f-low 4.0 --f-high 25
```

Generates a list of 500 synthetic earthquakes of the following characteristics:

* SNR: 0.0 (2.0 dB signal and noise power).
* Sample rate: 50 Hz. (Default value).
* Frequency range: 4-25 Hz (`--f-low 4.0 --f-high 25`).
* Background noise: Gaussian white noise.
* Length: 3600 seconds.
* Onset time: 100.0 seconds (`-t 100`).

Results will be saved to _eq00.bin_, _eq01.bin_, _eq02.bin_, ..., _eq499.bin_ (`-o eq.bin`). Numbering is added to the selected file name by following the pattern _eqXX.bin_.

***
```bash
$ python apasvo-generator.py -o eq.txt -n 30 --output-format text @settings.txt
```

Generates a list of 30 synthetic earthquakes and takes some settings from a text file named _settings.txt_.
Saves them to _eq00.txt_, ..., _eq29.txt_, plain text format.

Rendered signals has the following characteristics:

* Earthquake power: 10.0 dB.
* Noise power: 0.0 dB.
* FIR filter coefficients: _coeffs.txt_.
* Length: 1200 seconds.
* Arrival time: 250.0 seconds.

So, the following is the content of _settings.txt_:

```bash
$ cat settings.txt
-ep 10.0
-np 0.0
-fir coeffs.txt
-l 1200
-t 250
```
