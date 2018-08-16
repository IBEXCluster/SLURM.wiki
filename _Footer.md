# **SLURM Job dependency example**
### Any bugs/issues, please report Nagarajan.kathiresan@kaust.edu.sa
#!/bin/bash
## Any bugs/issues, please e-mail: nagarajan.kathiresan@kaust.edu.sa
echo "Submitting 5 jobs with 4 job dependency condition";
 
## Submit First job
First_CMD="sleep 40";
First_Job="sbatch --partition=batch --job-name=First_Step --time=30:00 --o utput=First-%J.out --error=First-%J.err --nodes=1";
First_ID=$(${First_Job} --parsable --wrap="${First_CMD}");
echo "First Job submitted (\" ${First_CMD} is executing \") and this job id is " ${First_ID};
 
## Execute the Second job only when First job is successful
Second_CMD="hostname";
Second_Job="sbatch --partition=batch --job-name=Second_Step --ti me=30:00 --output=Second-%J.out --error=Second-%J.err --nodes=1";
Second_ID=$(${Second_Job} --parsable --dependency=afterok:${First_ID} --wrap="${Second_CMD}");
echo " Second Job (\" ${Second_CMD} \")  was submitted (Job_ID=${Second_ID}) and it will execute when the First Job_ID=${First_ID} is successful"
 
## Execute the Third job only when Second job is started
Third_CMD="mpirun";
Third_Job="sbatch --partition=batch --job-name=Third_Step --time=30:00 --output=Third-%J.out --error=Third-%J.err --nodes=1";
Third_ID=$(${Third_Job} --parsable --dependency=after:${Second_ID} --wrap="${Third_CMD}");
echo " Third Job (\"${Third_CMD} \") was submitted (Job_ID=${Third_ID}) and this job will start once Second Job_ID=${Second_ID} is started"
 
## Execute the Forth job only when Third job is Terminated
Forth_CMD="which mpirun";
Forth_Job="sbatch --partition=batch --job-name=Forth_Step --time=30:00 --output=Forth-%J.out --error=Forth-%J.err --nodes=1";
Forth_ID=$(${Forth_Job} --parsable --dependency=afterany:$ {Third_ID} --wrap="${Forth_CMD}");
echo " Forth Job (\"${Forth_CMD} \") was submitted (Job_ID=${Forth_ID}) and it will start depends on Third Job_ID=${_ID} termination"
 
 
## Execute the Fifth job only when Forth job is failed
Fifth_CMD="whoami";
Fifth_Job="sbatch --partition=batch --job-name=Fifth_Step --time=30:00 --output=Fifth-%J.out --error=Fifth-%J.err --nodes=1";
Fifth_ID=$(${Fifth_Job} --parsable --dependency=afternotok:${Forth_ID} --wrap="${Fifth_CMD}");
echo " Fifth Job (\"${Fifth_CMD} \") was submitted (Job_ID=${Fifth_ID}) and it will start only when  Forth Job_ID=${Forth_ID} fails"
 
 
echo " The status of running jobs are ..."
echo "---------------------------------------------------------------------------------------------------------------------------------"
squeue -u $USER -l 
echo "-------------------------------------------------------------------------------- -------------------------------------------------"
 