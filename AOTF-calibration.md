### Voltage to Power Linearity Curve

## Code

Setup Anaconda environments Git bash etc... 

In Anaconda Prompt: 

 

conda create –n “spim” python=3.10 #creates an anaconda environment named spim# 

conda activate spim # changes your environment to spim 

Cd Documents/Projects/aaopto_aotf 

pip install –e . 

Pip install numpy 

Pip install matplotlib 

Pip install tqdm 

 

In Git Bash (after installing git bash): cd Documents/Projects/ 

git clone https://github.com/AllenNeuralDynamics/aaopto-aotf.git 

cd aaopto-aotf/ 

git pull 

#Setup ssh key to validate between my computer and github:# 

$ ssh-keygen -t ed25519 -C "kaelinwulf@gmail.com" 

$ eval "$(ssh-agent -s)" 

$ ssh-add ~/.ssh/id_ed25519 

$ cat ~/.ssh/id_ed25519.pub 

git submodule update –init 