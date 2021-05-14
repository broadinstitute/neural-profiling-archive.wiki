This Wiki is a general knowledge page on Cloud computing and useful things to know when working on AWS or the DGX

# Running EC2 Instances
Read: 
http://ipwiki.bitnamiapp.com/AWS_(Amazon_Web_Services)
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/launching-instance.html

## Choosing a type 
For DeepProfiler, we want to optimize the speed of the training and profl
Instance P2, because I think its the smallest GPU instance. 
Security Groups: SSH, Source: my local IP at the Broad

Screenshot of details: 
<img width="1350" alt="Screen Shot 2021-04-29 at 4 20 37 PM" src="https://user-images.githubusercontent.com/56402523/116613784-19f0aa80-a907-11eb-8417-26c7e042dd8e.png">


## important commands
How to pull from S3: 
aws s3 cp s3://my_bucket/my_folder/my_file.ext my_copied_file.ext
use --recursive to pull folders

upload to EC2: 
scp -i /path/my-key-pair.pem /path/my-file.txt ec2-user@my-instance-public-dns-name:path/



Tipps and tricks: 
 2>&1 | tee logs/6_log_profile_1.txt


## Creating new Images 
Go to Volumes, make new or use existing
Actions -> attach 

Then on bash: 
`lslbk` check the name

`sudo mkfs -t ext4 /dev/VOLUMENAME`
`sudo mount /dev/VOLUMENAME /home/ubuntu/TARGETNAME`
`sudo chmod 777 ~/TARGETNAME/`

Mounting more volume: sudo resize2fs /dev/xvdf

python3 deepprofiler --root=/home/ubuntu/dp/features1/ --config=config.json --metadata=medium_index.csv profile 2>&1 | tee logs/12_medium_run.txt
