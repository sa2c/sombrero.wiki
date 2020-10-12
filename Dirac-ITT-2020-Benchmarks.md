# SOMBRERO Benchmark_ITT for DiRAC-3 Extreme Scaling

SOMBRERO is a portable CPU-only parallel benchmark. SOMBRERO is written in ISO-C99 using the MPI standard for tread communication. Therefore, it is broadly portable across compilers and MPI implementations. 

Instructions for compiling and running SOMBRERO are available at

https://github.com/sa2c/sombrero

Compilation flags are set in the file Make/MkFlags. Template files for common processor architectures are provided in the directory Make. Vendors may use those files to familiarise with the runs and subsequently tweak the compilation parameters to achieve the best performance on their proposed solution. 

The programme is compiled by executing the command

```make```

in the top directory. This will produce six dynamic executables in the directory sombrero/. To run the code, vendors should make use of the script sombrero.sh, located in the top directory. This script, which can be embedded in a queue manager (for instance, a slurm template script is provided in the SOMBRERO documentation), runs in succession the six executables and extract from their output performance metrics, that are then written in the standard output. 

Vendors are requested to execute the following two runs:

(1)	Single-node parallel run:

```
./sombrero.sh -n Np -s medium > sombrero_sn.out
```

(2)	64-node parallel run:

```
./sombrero.sh -n Np -s large > sombrero_64n.out
```

Np should be adjusted to match the number of total parallel tasks for each job. Optimal values of Np are of the form 2^n or 3x2^m. Should the number of cores in the socket suggest a different Np, this is still supported. Alternatively, it is possible to maximally under-populate each node with one of the optimal patterns. E.g., for a 28-core processor, a convenient solution is to set the number of tasks per socket to 24 = 3x2^3.   

Vendors are requested to include the outputs sombrero_sn.out and sombrero_64n.out with their submission.   

In addition, vendors should include with their submission:

(1)	A gzipped tar file with their executable containing sources and executables runnable on the test system as potentially delivered, without further reconfiguration. The easiest option would be to provide a gzipped tar file of the top sombrero/ directory as obtained from the repository.

(2)	Separately, the file Make/MkFlags as used to generate the executable that produced the submission information.
