# G-PhoCS practice

## Three files:
- sequence file (neutral loci)
- control file (model specification and MCMC parameters)
- output: trace

### Control file
Consists of modules:
GENERAL­-INFO, CURRENT­-POPS, ANCESTRAL­-POPS, and MIG­-BANDS
Looks like something similar to nexus files for MrBayes
Example: 
MIG-BANDS-START	
	BAND-START		
       source  D
       target  B
       mig-rate-print 0.1
	BAND-END

MIG-BANDS-END

### Output
 Sample	theta_A	theta_B	theta_C	theta_D	theta_AB	theta_ABC	theta_root	tau_AB	tau_ABC	tau_root	m_D->B	Data-ld-ln	Full-ld-ln   

0	 1.07929	 0.90811	 1.04995	 0.99621	 1.03841 1.09161	 1.07027	 0.06311	 0.10215	 0.53910	 0.00000-1345.611388	-1406962.115103  
1	 1.12968	 0.94429	 1.05250	 0.99863	 1.07590 1.13152	 1.04501	 0.06326	 0.10240	 0.54041	20.66430-1344.514923	-1405566.470043  

Columns:
* Sample = MCMC iteration;
* theta = Ne
* tau = Tmrca = population divergence time
* m = migration rate
* Data-ld = average log Lk (across all loci)
* Full-ld = full log Lk (across all loci and concidering priors).

Trace can be analysed using bin/readTrace or read by Tracer. To see convergence on the fly you can visualise traces in Tracer.

! NB ! bin/readTrace program from the  github repo cannot read trace files. Shows "Unable to count lines of the trace file" instead. To read trace files download and install older g-phocs version located at the website.
