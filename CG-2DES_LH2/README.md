### LH2-CG2DES
Here are the tutorials for the CG_2DES calculation with the LH2 system as an example. Here, provide one snapshot Hamiltonian and one snapshot dipole file, which you need as an input file to generate the input binary file for the NISE calculation. 
1. First, you need to make sure that your system has installed Python and a required package, numpy. 
2. Second, you just run the two files with Python: gen_energy_LH2.py and gen_dipole.py, and it generates Energy.txt and Dipole.txt files. 
3.  Then you need to convert the txt file to the binary file in order to run the NISE calculation with just run the comment: ~/NISE/NISE_2017/bin/translate inpTra(Here you need to change the location to where your NISE program installed)
4.  Now, you can run the MC-FRET calculation to generate the rate matrix by submitting the submit_mcfret.sh file, which will generate the thermal corrected rate matrix without the thermal corrected matrix. You can choose which you want. You need to note that the rate matrix name for the CG-2DES calculation is "RateMatrix.dat." you need to make sure the name is correct for the next calculation.
5. Finally, you can just submit the job and run the calculation for CG-2DES calculations by submitting the submit_CG2DES.sh file.

#### CG F-2DES
Before running a F-2DES calculation on NISE, you'd need to have files containing
* your excitation energy transfer matrix (e.g. from MCFRET): _RateMatrix.dat_
* the transition dipole moments in binary: _Dipole.bin_
* the Hamiltonian trajectory in binary: _Energy.bin_
* a script for submitting your job: _submitFDCG_
* an input file containing specfications on your submission: _inputFDCG_
* two text files containing your 1 and 2 photon quantum yields: _Q1s.dat, Q2s.dat_ ( you can generate these running _QYields.py_ )

If you already have your window and doorway functions from a previous calculation, you can actually reduce the computation time by choosing `FD_CG_2DES_combine` as the Technique in your input file. Be sure to copy the following files into the folder where you will be running your calculation:
* windows_SE.dat
* windows_GB.dat
* windows_EA.dat
* doorway.dat

After running NISE, we would like to analize the resulting 2D spectral files, for this system specifically, we are interested in the parallel polarization data files _2D.par.dat_. This file consists of four columns. The first one being the excitation frequency $\omega_1$ and the second is the detection frequency $\omega_3$. In the third and fourth columns, we have the imaginary and the real parts of the signal, respectively. Here, we will be working with the real part only.

```
# Load data - update path to your actual data location
columns = ['w1','w3','im','re']
path = '/homeN/sNUMBER/YourPath/'

# Read in 2D data
data_path1 = path+'00d001/'+'2D.par.dat'
t4_00d001ps = pd.read_csv(data_path1, sep=' ', header=None, names=columns)
```
