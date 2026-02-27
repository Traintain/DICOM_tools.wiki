On this step-by-step guide you will learn how to install and run nnUnet library. It's crucial to have a GPU with good capacity, ideally 16 GiB or more.

# System setup
## Install python and create a virtual environment

In case you don't have Python installed yet, go to the official webpage and install version 3.9 or higher. In linux you might need to install dead snakes:

`sudo add-apt-repository ppa:deadsnakes/ppa`

`sudo apt install python3.9 python3.9-venv python3.9-dev -y`

Once installed and configured, create a new virtual environment and activate it. In Windows it can be done with this command:

`py -m venv your_env_name`

`.\your_env_name\Scripts\activate`

> [!TIP]
> In Windows you might need to change the Execution Policy executing `set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser`

## GPU driver check
Check that the NVIDIA driver is working properly

`nvidia-smi`

## Install libraries

Before installing the packages, make sure you have the latest version for pip, setuptools and wheel

`pip install --upgrade pip setuptools wheel`

Next, install the proper pytorch for your GPU

`pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cuXXX`

`python -c "import torch; print(torch.cuda.is_available())"`

Install nnUnet and blosc2 libraries:

`pip install numpy==1.26.4`

`pip install blosc2`

`pip install nnunetv2`

Now, it's important to have create the folder structre nnUnet expects. You'll need 3 folders:
- nnUNet_raw
- nnUNet_preprocessed
- nnUnet_results

After creating them, set the corresponding paths as env variables. In Linux this can be done with:

`export nnUNet_raw="/nnUnet_data/nnUNet_raw"`

`export nnUNet_preprocessed="/nnUnet_data/nnUNet_preprocessed"`

`export nnUNet_results="/nnUnet_data/nnUNet_results"`

And in Windows with

`setx nnUNet_raw "D:\jm.rivera\nnUnet_data\nnUNet_raw\"`

`setx nnUNet_preprocessed "D:\jm.rivera\nnUnet_data\nnUNet_preprocessed"`

`setx nnUNet_results "D:\jm.rivera\nnUnet_data\nnUNet_results"`

After setting this restart the console or VisualStudioCode.

# Prepare the data
nnUnet can manage different formats. We will work with DICOM and JPEG files, that we will convert into NIfTI volumes. You can use the AISD to nnUnet data format notebook to achieve this.

`nnUNetv2_plan_and_preprocess -d 001 --verify_dataset_integrity`

Once the dataset is preprocessed, the plans will be available in the nnUNet_preprocessed folder. Now, to train the nnUnet execute the training.

`nnUNetv2_train Dataset001_AISD 3d_fullres 0`

it is recommended to run it using tmux on Linux or a process in PowerShell (Windows):

`Start-Process -NoNewWindow -FilePath ".\stroke_venv\Scripts\nnUNetv2_train.exe" `

`>> -ArgumentList "Dataset001_AISD 3d_fullres 0" `

`>> -RedirectStandardOutput "./fold0_out.txt" `

`>> -RedirectStandardError "./fold0_err.txt"`

If the trianing stops midway, it can be resumed with the `--c` flag

Also, in order to use the Residual Encoder modules instead of the CNN add the `-pl nnUNetPlannerResEncL` (in this case L is used for a 24 GiB GPU).

`nnUNetv2_plan_experiment -d 001 -pl nnUNetPlannerResEncL -overwrite_plans_name nnUNetResEnc`

