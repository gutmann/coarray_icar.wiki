For now scaling results are being tested on Cheyenne using gfortran and opencoarrays
[Cheyenne](https://www2.cisl.ucar.edu/resources/computational-systems/cheyenne) is a 36 core/node supercomputer at NCAR

Initial scaling results on a small domain yielded little above ~72 cores (2 nodes)

After increasing the domain size substantially, scaling continued up to 180 cores pretty easily. 
![large domain scaling figure](images/scaling_1.png)
