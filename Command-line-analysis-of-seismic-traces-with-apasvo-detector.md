The **apasvo-detector** tool allows you to perform onset picking/detection from the OS's console. Unlike **apasvo-gui**, **apasvo-detector** allows the serial processing of multiple files at once. 

Seismic signal processing with **apasvo-detector** can be performed in two ways:

* **Unsupervised mode or batch mode**: The traces are processed and the results are saved without user intervention. This is the default mode. 

* **Supervised mode**: After each signal processing the program displays a window that shows graphically each of the possible detected onset times and asks the user whether to save or discard it.



##Examples of use

***
```bash
$ python apasvo-detector.py meq01.bin meq02.bin -f 100 --takanami
```

Given two seismic signals, _meq01.bin_ and _meq02.bin_, sample rate 100 Hz (`-f 100`), performs event picking by using AMPA method (default method) together with Takanami method (--takanami) for onset time refining.

Saves results summary to _output.csv_.

***
```bash
$ python apasvo-detector.py meq01.txt --csv example.out -m stalta --lta 60 --takanami -s --show-all
```

Let _meq01.txt_ a text file containing seismic data, performs onset picking with the following settings:

* Sample rate: 50 Hz. (Default value).
* Picking Algorithm: STA-LTA.
    * STA window length: 5.0 seconds. (Default value).
    * LTA window length: 60.0 seconds (`--lta 60`).
* Apply Takanami AR method on results.

Works on supervised mode (`-s`), showing characteristic function, envelope function and espectrogram for each possible onset time (`--show-all`). Saves results summary to _example.out_ (`--csv example.out`).

***
```bash
$ python apasvo-detector.py meq01.bin --cf -t 1.5 --ampa-filters 50.0 25.0 12.5 6.25  --ampa-noise-threshold 75 -s --show-cf
```

Let _meq01.bin_ a binary file containing seismic data, detects seismic onsets whose characteristic function value is over 1.5. Onset detection uses the following settings:

* Detection Algorithm: AMPA.
    * Filter lengths: 50.0, 25.0, 12.5 and 6.25 seconds (`--ampa-filters 50.0 25.0 12.5 6.25`).
    * Noise threshold percentile: 75 (`--ampa-noise-threshold 75`).
* Detection threshold: 1.5 (`-t 1.5`).

Works on supervised mode, showing characteristic function for each possible event (`--show-cf`). Saves results summary to _output.csv_. Saves characteristic function (`--cf`) to _cf_data/meq01.cf.bin_ (binary 64-bits, float).

***
```bash
$ python apasvo-detector.py meq*.bin --csv example.out --cf --cff text @settings.txt
```

Performs event picking on all files matching _meq*.bin_ and takes some settings from a text file named _settings.txt_. Saves results summary to _example.out_. Saves characteristic functions to _cf_data_ folder, plain text format (`--cff text`).

The following settings are used:

* Picking Algorithm: AMPA.
    * Sliding window length: 200.0 seconds (`--ampa-window 200`).
    * Sliding window step: 100.0 seconds (`--ampa-step 100`).
    * Filter lengths: 50.0, 20.0, 10.0, 6.0, 3.0 (in seconds).
    * Noise threshold percentile: 75
    * Frequency range: 4-25 Hz (`--ampa-f-start 4.0 --ampa-f-end 25.0`).

So, the following is the content of _settings.txt_:

```bash
$ cat settings.txt
-m ampa
--ampa-window 200.0
--ampa-step 100.0
--ampa-filters 50.0 20.0 10.0 6.0 3.0
--ampa-noise-threshold 75
--ampa-f-start 4.0
--ampa-f-end 25.0
```