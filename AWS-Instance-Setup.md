Setup EC2 instance and Bitnami

In order to encode videos we need processing power. An EC2 instance enables us to scale processing power as needed and based on user traffic. However, if budget is a concern and your not worried about encoding videos right away, a Micro instance can be used which under certain circumstances, is free on AWS. You can always upgrade later.

We will start with a **t2.xlarge** (Paid and not cheap) for this project, because that is the minimum size needed to process and encode the videos reliably. The below link may have some old information but if you go to launch instances and search the AWS Marketplace you are looking for a Bitnami with the following information;


Login to the AWS Console and select instance types. Follow these instructions here: https://docs.bitnami.com/aws/get-started-marketplace/