```sh
#!/bin/bash
#SBATCH -o /home/hpc/pr23yo/ga45hir2/myjob.%j.%N.out
#SBATCH -D /home/hpc/pr23yo/ga45hir2/mydir
#SBATCH -J Jobname
#SBATCH --get-user-env
#SBATCH --clusters=serial
#SBATCH --partition=serial_mpp2
# alternatively, use serial_std
# (which will be retired soon)
# number of nodes
#SBATCH --ntasks=1
#SBATCH --mail-type=end
#SBATCH --mem=2200mb
# for serial_std, usually up to 800mb
#SBATCH --mail-user=kangyangjae@gmail.com
#SBATCH --export=NONE
#SBATCH --time=24:00:00

source /etc/profile.d/modules.sh

for i in 1 2 3 4 5 6
do
srun echo $i # srun은 batch 내에서 돌아가는 명령들임. ntask횟수만큼 작업을 실행시켜준다. 예를들면 1을 6번출력
done
```