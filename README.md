# EEG-Based Imagined Speech Classification Using CNN-LTC

FYP Project 2: actual experimental carried by using Kaggle Notebook.



### Brief Description

|Stage|Summarization of experiments made|Notebook \& Kaggle Notebook Link|
|-|-|-|
|Stage 1|Establishes the initial CNN-LTC reference behavior under the shared benchmark protocol (focusing strictly on CNN-LTC for this study).|"Stage\_1\_5modelnewenv.ipynb"<br /><br />*(https://www.kaggle.com/code/kaixin315/5modelnewenv)*|
|Stage 2|Conducts systematic architectural and regularization ablations (Baseline and 6 experiments models) over 350 fixed epochs on GPU to identify optimal pooling, hidden dimensionality, LTC cell coupling, dropout, and weight decay.|"Stage\_2\_bci2020-cnn-ltc-exp1-6.ipynb"<br /><br />*(https://www.kaggle.com/code/kaixin315/bci2020-cnn-ltc-exp1-6)*|
|Stage 3|Evaluates crash-safe training with training-loss early stopping, 3-seed ablations (in 4 experiments) testing data augmentation, strong weight decay with label smoothing and cosine annealing, architectural slimming, and band-pass filtering, followed by 5-seed verification, 5-seed logit ensemble evaluation, per-subject analysis, and resource profiling.|"Stage\_3\_architecture-exp.ipynb"<br /><br />*(https://www.kaggle.com/code/kaixin315/architecture-exp)*|



The source codes are being placed in the GitHub repository.



To exactly reproduce the experiments, the original Kaggle Notebooks were shared publicly with the url links. Each notebook provides the models' checkpoints as the output.



### Remarks

1. To run the Notebook, select the "Copy \& Edit" button at the right upper conner, which will create a new Kaggle Notebook owned by you to open the edit console.

2. Don't forget to check the "Input" of your recently created Notebook as "Multi-class imagined speech classificatio(BCI2020)" is listed in the "DATASETS" section. It is the BCI2020 Competition Track#3 Imagined speech classification dataset.

3. In case the model checkpoints (Purpose: without re-run the whole training process again) are not exist in your Notebook, there are 2 ways to do:

   1. **At the edit console of your recently created Notebook:**
The right-hand-sided side bar contains the "Input" and "Output" sections. Within the "Input", a button of "Add Input" should be selected, then typed the Notebook name of the original url link(placed on the left upper conner). 
Once you find it exists, then select it with the "+" button beside the displayed Notebook.
Then returned to the previous side bar menu by press the "x" at the upper-right conner. Check the "Input" section:
You shall see the "NOTEBOOKS" with the original Notebook name exists, and a tiny triangle shown beside as you able to check the files within.

   2. **If the file path unable to check after the above step**:
Check the original Notebook. Find the "Version x of \*" button. (x is the version shown, \* is the total number of versions used to save.)
(*For Stage 1 it only had 1 version so should be no issue with previous step.
Stage 2 also should be fine with previous step.)*

Please find the version of 18(Named as "Add model structures + resour..." for Stage 3. Select the three dots beside and choose "View full version".
Select the "Output" tab (which aligned horizontally as "Notebook", "Input", **"Output"**, "Logs", "Comments").
There are one more side bar written as "Output" at the right-hand side, press the three dots and select "Download output" which it will then compressed all the checkpoints to be a zip file.

Brings the zip file to your recently created Notebook, check the sidebar with "Input". There is an "Upload" button, press it and select "New Model".
Just drag the zip file to container, fill up the **Model Name**, select "PyTorch" for **Framework** and "Unknown" for **License**. Then press the "Create" button below.

You will see the first cell shows the code as the table below in your recently created Notebook. 
Under your "Input" section within the side bar, press the triangle beside the Model Name you just typed. Inside should got 2 folder, "checkpoints\_exp" and "checkpoints\_exp\_v2". Once you hover on the folder, the right-hand-side of the same line you will see a copy button to copy path.

The bolded and strikethrough texts in the cell table below should be replaced by the folder path relatively **(KEEP THE "/\*")**. Once you start running, the Notebook should be able to directly load the checkpoints which save time from model re-training.



|!mkdir -p /kaggle/working/checkpoints\_exp<br />!mkdir -p /kaggle/working/checkpoints\_exp\_v2<br />!cp -n <b>~~/kaggle/input/models/kaixin315/cnn-ltccheckpoints/pytorch/default/1/checkpoints\_exp~~</b>/\* /kaggle/working/checkpoints\_exp/<br />!cp -n <b>~~/kaggle/input/models/kaixin315/cnn-ltccheckpoints/pytorch/default/1/checkpoints\_exp\_v2~~</b>/\* /kaggle/working/checkpoints\_exp\_v2/|
|-|


If you expected to run local, please download from the GitHub and change the file path within the Notebook to where you placed it.



