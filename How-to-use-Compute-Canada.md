# Getting Started
1. Create a [CCDB account](https://www.computecanada.ca/research-portal/account-management/apply-for-an-account/). Ask your supervisor (Liam/Glen) to add you to their account using your account ID.

2. Once your account has been approved, you should be able to SSH into the Compute Canada cluster. Assuming you’re attempting to login onto Narval, the command would be: `ssh {your-username}@narval.computecanada.ca`. For information on computing clusters, you can search for the hostname on this [wiki](https://docs-dev.computecanada.ca/wiki/Compute_Canada_Documentation#gsc.tab=0).

3. Now set up [Globus](https://docs.globus.org/how-to/get-started/) so you can transfer files. Start by creating an account (probably use your Google account since UdeM/Mila aren't recognized by Globus). Then, go [here](http://globus.computecanada.ca/) and log in. Download [Globus Connect Personnal](https://www.globus.org/globus-connect-personal) and set it up on your machine. Give it a few minutes, and then refresh the web app: your endpoint should show up (you can search for it in the seach bar)
    
    ![image](https://user-images.githubusercontent.com/31974070/170354063-b4a3afff-5bcd-49c6-b9ac-02e95627b722.png)

    Finally, search for a CCDB machine.

    ![image](https://user-images.githubusercontent.com/31974070/170354305-c9097d02-419e-4b2f-9dfa-8939e8311606.png)

    It'll ask you to log in a billion times, but once you're fully logged in, you're done. You can now transfer files from CCDB to your machine.


4. Files are stored in a certain way on Compute Canada. You can learn more about it [here](https://docs.computecanada.ca/wiki/Storage_and_file_management). 
It’s recommended that you store all your files according to the following:
    * Code at: `~/projects/def-lpaull/{your-username}`.
    * Datasets at: `~/projects/def-lpaull/Datasets`.
    * Singularity images at: `~/projects/def-lpaull/Singularity`.

5. Go over [this tutorial](https://github.com/SIMEXP/tutorials/blob/master/HPC_use/How_to_use_compute_canada.md) to submit your first job. You will need to change: `#SBATCH --account=def-pbellec` to: `#SBATCH --account=def-gberseth` (or `def-lpaull` if on Liam's account).

6. Your supervisor can have multiple accounts. Both Liam and Glen have default accounts begining with `def-` (`def-gberseth` and `def-lpaull`). Those accounts usually are not associated with any project-specific allocations. Your supervisor might also have an account the begins with `rrg-`. Those accounts are a resultant of winning resource allocation competitions, and should be used as much as possible.

7. As a general rule, `def` accounts do not have a GPU allocation, meaning you will wait long times to get your job to run on a CPU/GPU node. `rrg` accounts can have GPU, CPU, or a mix of both as allocations. If your supervisor only has GPU allocation for their `rrg` account, you **must** use a GPU when running a job as CPU-only jobs will result in error messages.

8. Congratulations! You’ve successfully submitted your first job! You can learn more about Compute Canada on the main [wiki page](https://docs.computecanada.ca/wiki/Getting_started).

# Using Singularity

You may need to use singularity to run your jobs. The image files should either have a `.simg` or `.sif` filetype. Details on using Singularity can be found [here](https://docs.computecanada.ca/wiki/Singularity).

## Creating a Singularity Image
If you have a docker image that you would like to run on the cluster, it needs to be converted into a Singularity image. Docker cannot run on the cluster as it allows root access to non-root users!

To convert a docker image to singularity:
1. Create your local docker image that runs your code. **This image should not have non-root users**. Singularity can only access environment variables that are set by root.
2. Run `docker images` to get the `tag` and `repository`.
3. Run the following command to create a singularity image: `sudo SINGULARITY_NOHTTPS=1 singularity build <image-name>.sif docker-daemon://<repository>:<tag>`
4. Upload the singularity image to compute canada and you’re good to go!


# Example Job Script:
```
#!/bin/bash
#SBATCH --account=def-lpaull # Use 'rrg' account for better chance to run GPU
#SBATCH --time=5:00:00  # Time you think your experiment will take. Experiment gets killed if this time is exceeded. Shorter experiments usually get priority in queue.
#SBATCH --job-name=aaaa #Job name that will appear from ssh'd terminal
#SBATCH --ntasks=1 # Number of tasks per node. Generally keep as 1.
#SBATCH --cpus-per-task=8           # CPU cores/threads. 3.5 cores / gpu is standard.
#SBATCH --gres=gpu:a100:2                  # Number of GPUs (per node)
#SBATCH --mem=64Gb                  # RAM allowed per node
#SBATCH --output=%j.out   # STDOUT

# Load modules
module load cuda/11.1.1 cudnn/8.2.0
module load singularity/3.8

# Run training
cd $SLURM_TMPDIR/continual-semantic-segmentation
singularity exec --nv --home $SLURM_TMPDIR /home/$USER/projects/def-lpaull/$USER/singularity_image.sif python train.py --configurations
```

**Maintainer:** Ali Harakeh, Charlie Gauthier