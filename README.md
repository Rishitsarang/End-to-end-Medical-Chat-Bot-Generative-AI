# End-to-end-Medical-Chat-Bot-Generative-AI

step 1:
git clone repository https link
step 2:
download the miconda link 
https://repo.anaconda.com/miniconda/Miniconda3-py310_24.1.2-0-Windows-x86_64.exe
step 3:
once miniconda download put the path on the enviroment variable 
step 4:
conda create -n medibot python=3.10 -y
if not work it give some error like this 
"PS F:\End-to-end-Medical-Chat-Bot-Generative-AI> conda create -n medibot python=3.10 -y

CondaToSNonInteractiveError: Terms of Service have not been accepted for the following channels. Please accept or remove them before proceeding:
    • https://repo.anaconda.com/pkgs/main
    • https://repo.anaconda.com/pkgs/r
    • https://repo.anaconda.com/pkgs/msys2

To accept a channel's Terms of Service, run the following and replace `CHANNEL` with the channel name/URL:
    ‣ conda tos accept --override-channels --channel CHANNEL

To remove channels with rejected Terms of Service, run the following and replace `CHANNEL` with the channel name/URL:
    ‣ conda config --remove channels CHANNEL
"
then run comands
"conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
"
step 5:
conda activate medibot
if not work "Set-ExecutionPolicy RemoteSigned -Scope CurrentUser"
step 6:
pip install -r requirements.txt
step 7:


