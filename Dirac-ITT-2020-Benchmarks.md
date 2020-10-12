# SOMBRERO Benchmark_ITT for DiRAC-3 Extreme Scaling

SOMBRERO is a portable CPU-only parallel benchmark. 

Instructions for compiling and running SOMBRERO are available at

https://github.com/sa2c/sombrero

Vendors are requested to execute the following two runs:

(1)	Single-node parallel run:

```
./sombrero.sh -n Np -s medium > sombrero_sn.out
```

(2)	64-node parallel run:

```
./sombrero.sh -n Np -s large > sombrero_64n.out
```

Np should be adjusted to match the number of total parallel tasks for each job. 

Vendors are requested to include the outputs sombrero_sn.out and sombrero_64n.out with their submission.   

In addition, vendors should include with their submission:

(1)	A gzipped tar file with their executable containing sources and executables runnable on the test system as potentially delivered, without further reconfiguration. The easiest option would be to provide a gzipped tar file of the top sombrero/ directory as obtained from the repository.

(2)	Separately, the file Make/MkFlags as used to generate the executable that produced the submission information.
