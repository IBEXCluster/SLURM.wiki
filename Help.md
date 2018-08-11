Welcome to the SLURM workload manager help wiki page!
For any bugs/issues, please contact: 
# Job dependency condition in SLURM
## First job (first.sh)

"#!/bin/bash 
#SBATCH -N 1 \\ 
#SBATCH --partition=batch
#SBATCH --job-name first
#SBATCH --output firstjob.out
#SBATCH --error firstjob.err
#SBATCH --time=05:30
#run the application:

srun echo "My First Jobi started `date`"
srun sleep 10;
srun echo ${SLURM_JOB_ID}" 

