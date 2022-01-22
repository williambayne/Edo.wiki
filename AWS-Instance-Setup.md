Setup EC2 instance and Bitnami

In order to encode videos we need processing power. An EC2 instance enables us to scale processing power as needed and based on user traffic. However, if budget is a concern and your not worried about encoding videos right away, a Micro instance can be used which under certain circumstances, is free on AWS. You can always upgrade later.

We will start with a **t2.xlarge** (Paid and not cheap) for this project, because that is the minimum size needed to process and encode the videos reliably.

Login to the AWS Console and select instance types.
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.sqlshack.com%2Foverview-of-ec2-instance-types-in-aws%2F&psig=AOvVaw0BAFV87Zu2Hzk6OJF2VU8k&ust=1642901805941000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCLi2mKmcxPUCFQAAAAAdAAAAABAI)