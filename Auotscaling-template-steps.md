Hi All,
Please use the autoscaling.yaml file in the cloud formation AWS which will do the below activity.

1. It will Launch two ec2 instances, behind a load balancer
2. Installing nginx on each ec2 and host a simple html from github, e.g.
    https://github.com/Aspirar/hello-world/tree/master/html
3. Ec2’s should be launched in a VPC, having 4 subnets (public and private)
4. This infrastructure should be scalable


This script was written for the ap-northeast-1 region so please change the region and the AMI id if you a planning to create the same in different AWS region.

Right now in the auto scaling configuration we configured for min 2 and max size is 3 and desired size is 2 so if you planning for more number please change the values in the configuration.

We can also create parameter for the size in that case we don't want to change the template every time.

Please let me know if you have any questions.









