Setup EC2 instance and Bitnami

In order to encode videos we need processing power. An EC2 instance enables us to scale processing power as needed and based on user traffic. However, if budget is a concern and your not worried about encoding videos right away, a Micro instance can be used which under certain circumstances, is free on AWS. You can always upgrade later.

We will start with a **t2.xlarge** (Paid and not cheap) for this project, because that is the minimum size needed to process and encode the videos reliably. The below link may have some old information but if you go to launch instances and search the AWS Marketplace you are looking for a Bitnami with the following information:

_WordPress Certified by Bitnami and Automattic_
 _(129)| 5.8.3-12-r02 on Debian 10 Previous versions | By Bitnami by VMware_
_Linux/Unix, Debian 10 | 64-bit (x86) Amazon Machine Image (AMI) | Updated: 1/21/22_
_WordPress is the world's most popular content management platform. It includes the new Gutenberg editor and over 45,000 themes and plugins. This image is certified by Bitnami as secure, up-to-date, and packaged using industry best practices, and approved by Automattic, the experts behind WordPress._
_More info_

Login to the AWS Console and select instance types. Follow these instructions here: https://docs.bitnami.com/aws/get-started-marketplace/

From here, you should have WordPress installed on your server now.

Now you need to ensure you have an Elastic IP to avoid being charged extra. Follow the steps provided here: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html