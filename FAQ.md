# Frequently Asked Questions (FAQ)

Here the most frequent question to the procedure and possible setup error will be written and updated after more user experience is gathered. If you have questions you can add them into the [issue tab](https://github.com/Energinet-SimTools/IMTB/issues) or to [simuleringsmodeller@energinet.dk](mailto:simuleringsmodeller@energinet.dk). 

## Errors

### “Result .psout file not found!” error in the log.
This error message can have multiple causes:
- The fortran compiler extension for the temporary folder in PSCAD is set incorrectly in the GUI. Recheck if the actual folder and the settings are matching.
- In earlier PSCAD version (<=v5.0.1) it has been noticed that the PSCAD simulation does not save the “.psout” result files if started from snapshot. Try to disable the snapshot functionality and add the time of the snapshot to the “settling time” parameter. You can also try newer PSCAD version.

### “Not found: ‘…\ProductList.xml’” error
The error occurs if the PSCAD product list is not created on the machine the IMTB is run. Follow the steps in Section 4.2 for the Fortran Medic software. If needed the fields of the GUI can be populated with custom values (e.g. name of the fortran compiler).

# Scan setup

### “How to start with the scan?”
It is recommended to start with a trial scan with simple type of frequency sweep in your targeted frequency scan range to get an understanding of the suitable scan parameters of your model. After expected results can be obtained, then start full scans to get the full data. 
Some recommended scan setups:
- Perturbation size: 0.01-0.02 pu
- SISO scan using wider frequency range up to kHz (low resolution for trial run e.g. by using “truelog” setting)
- MIMO scan using frequency range up to 2nd to 4th order harmonics.
- Settling time can be chosen as small in trial runs to see if the results are sufficiently accurate. If the frequency scan results are not smooth, increase it until the scan results become consistent. 
- Injection time needs to be at least a few integral periods of the greatest common divisor of the existing frequency components to ensure the correct scan. E.g. for MIMO scan, the existing frequency components can have fp, fp-2f1 and f1, if fp is defined as perturbation frequency in the sequence domain, and f1 is the system fundamental frequency. 
