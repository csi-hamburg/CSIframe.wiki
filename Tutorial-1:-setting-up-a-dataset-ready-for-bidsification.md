Welcome to the tutorial walking you through some of the functionalities of CSIframe.

### 1. Setting up a superdataset
First, create a superdataset. It will host your data, resulting derivatives as well as the code and computation environment for processing. As it is a test run we'll call it "CSI_TEST". The naming convention is all caps, underscores instead of whitespaces and a "CSI_" prefix.

`mkdir CSI_TEST`

Next, clone this repository into the dataset and call it "code/"

`git clone https://github.com/csi-hamburg/CSIframe CSI_TEST/code`

Now move into code and fire up the dataset helper
 
`cd CSI_TEST/code && bash dataset_helper.sh`

The dataset_helper.sh script is designed to interactively help with annoying data logistics tasks like creating a dataset directory tree to operate in. It will help you completing the superdataset setup. After execution it will ask you on which dataset to operate. Enter `CSI_TEST`. Then it asks you which helper script to apply. Enter `finalize_superdataset`. It will create `CSI_TEST/data/` where your data will live and ask you for an absolute path to a directory containing the singularity containers you are going to employ in the workflows. It will symlink this directory to `CSI_TEST/envs/` within your superdataset.


### 2. Import your DICOMs

Execute the dataset_helper to import your DICOMS. After entering which dataset to operate on. Choose `import_dcms`