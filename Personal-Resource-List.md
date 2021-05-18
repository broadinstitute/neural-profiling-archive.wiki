## Onbroading

**General/random onboarding page**: 
- https://broadinstitute.atlassian.net/wiki/spaces/IP/pages/21726373/Orientation+for+Profiling+Imaging+Platform
- Example GitHub page: https://github.com/broadinstitute/cell-health
- Image Profiling group wiki: http://ipwiki.bitnamiapp.com/AWS_(Amazon_Web_Services)
-Printing https://intranet.broadinstitute.org/bits/service-catalog/equipment-support/printing-scanning

## Michaels Resources
Drive folder: https://drive.google.com/drive/u/0/folders/1MJMd0L-wf7P1BcjxiX1gutxlPveFKAkT
Gotchas List: https://docs.google.com/document/d/1iXz2HzdNHosqp8mImZgWepFh6IFceh49p5HP73xRrAc/edit
Long Questions List: https://docs.google.com/document/d/10hQ9T3NxxRvPAk3P1OTPpyvOMeE9y9wrEongQeays7w/edit?usp=sharing



# Profiling

**Allpowerfull image explaining the process**
https://github.com/broadinstitute/lincs-cell-painting/blob/master/profiles/media/cytominer_workflow.png
<img width="1235" alt="Screen Shot 2021-04-13 at 11 20 42 AM" src="https://user-images.githubusercontent.com/56402523/114577979-7e92e080-9c4a-11eb-824a-3f5bd603825c.png">
Image taken from https://paperpile.com/app/p/6b07ac0c-363f-0820-96e0-16b37b9dcfb0

## Cytominer
https://github.com/cytomining/pycytominer/tree/master/pycytominer
Pycytominer is a pipeline API from Greg which deals with all things processing from Level 1 to post-processing. 

### Cytominer-eval 
https://github.com/cytomining/cytominer-eval/tree/master/cytominer_eval
Docs: https://cytominer-eval.readthedocs.io/en/latest/
Cytominer-eval includes many evaluation methods including
- Precision @k 
- average Precision 
(we could add more here)

## LINCS dataset
https://github.com/broadinstitute/lincs-cell-painting
Level 1-3 data. Different Normilizations: https://github.com/broadinstitute/lincs-cell-painting/tree/master/profiles/2016_04_01_a549_48hr_batch1 

Level 5 consensus data: https://github.com/broadinstitute/lincs-cell-painting/tree/master/consensus/2016_04_01_a549_48hr_batch1

### Metadata
Broad sample ID, pertubation, MOA mapping: https://github.com/broadinstitute/lincs-cell-painting/blob/master/metadata/moa/repurposing_info_external_moa_map_resolved.tsv
Plate map Log (ie which plate map has which perturbation in which well: https://github.com/broadinstitute/lincs-cell-painting/tree/master/metadata/platemaps/2016_04_01_a549_48hr_batch1/platemap
Plate code, Plate map, Batch mapping: https://github.com/broadinstitute/lincs-cell-painting/blob/master/metadata/platemaps/2016_04_01_a549_48hr_batch1/barcode_platemap.csv

### Cell centers
Cell centers to the LINCS data can be found on the DGX. Those however are from the Unet and may be different from what CellProfiler/Cytominer is using. That is found on S3 in form of SQLite files 
https://imaging-platform.s3.us-east-1.amazonaws.com/projects/2015_10_05_DrugRepurposing_AravindSubramanian_GolubLab_Broad/workspace/backend/2016_04_01_a549_48hr_batch1
These can be extracted via the https://github.com/cytomining/DeepProfiler/commit/accd19c3765bbc44d9307bd6d10522b469b3aab7 script from Juan

## DeepProfiler
DeepProfiler repo. Check out Wiki for installation.
repohttps://github.com/cytomining/DeepProfiler

Juan's repo for experimental data and results with DP. Part of the repo includes some metrics that are important (and may need to be added to cyto eval) https://github.com/broadinstitute/DeepProfilerExperiments/tree/master/ta-orf

### DGX data 
There DP project on DGX which holds some images and metadata for the LINCS project. The Metadata is up to date, the locations maybe not. 

# Infrastructure

## DGX 
DGX01 is a IP group specific server which has some computing power and can be used for small calculations. 
Sign in via Google or better via ? 
http://dgx01.broadinstitute.org

## EC2
internal Wiki on how to set up AWS servers
http://ipwiki.bitnamiapp.com/AWS_(Amazon_Web_Services)
How to connect to EC2s https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html


# Other Stuff
General Cell Painting page: https://github.com/broadinstitute/lincs-cell-painting/tree/d471bbd38d9a13aa3ea1681337718bcba552fa16

## Niranj work
https://github.com/jump-cellpainting/jump-cellpainting
Niranj has been working on the JUMP project for 18 months. 

## Adeniyi work
https://github.com/broadinstitute/lincs-profiling-comparison/tree/master/1.Data-exploration/Profiles_level4/cell_painting
Link goes to a analysis page with some helpful processing steps

Example of a paper outline: 
https://docs.google.com/document/d/1AK2SaqG_Pd9h3erFcufzQSzInLrWeGx6aS20RFDL3AA/edit



