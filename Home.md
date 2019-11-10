# AWS-AIML-examples


***


## Prerequisites

You need an AWS account for these labs, and depending on the lab you also need a role with administrator access on the account to configure the neccessary IAM roles.


***


## Step 1 - apply lab credits if you have any

Navigate to the account link at the top right of your window.

Select **Account**. 

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/navigate-account.png]]

Then navigate down to **Credits** and enter in the coupon.

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/apply-credits.png]]

***

## Step 2 - Set up your Sagemaker Jupyter Notebook instance

In the AWS console, navigate to Sagemaker. Then select, **Notebook** | **Notebook Instances**. Click the **Create Notebook instance** button.

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/notebook-instances-select.png]]

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/create-notebook-istance1.png]]

Notebook instance name: aimlbootcamp
Notebook instance type: any xlarge instance type

**Select the creation of a new IAM role**. Give it access to all S3 buckets.

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/create-new-iam-role-when-creating-nb-instance.png]]

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/create-notebook-instance-2.png]]

Git repositories:
> Choose "Clone a public Git repository to this notebook only"

> Git repository URL: https://github.com/dupled3031/AWS-AIML-examples.git

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/create-notebook-instance-git-repo-config.png]]

Click **Create Notebook Instance**
  
The instance will take about five minutes to start up. In the mean time, proceed to the next step.

***

## Step 3 - Give the Sagemaker instance IAM permissions to invoke with other AWS services

For the notebook instance you just created in the previous step, click on the hyperlink with the name of the instance to open up the instance detail panel.

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/navigate-created-notebook-instance.png]]

Now scroll down until you see the section **"Permissions and encryption"**. 

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/click-sagemaker-role.png]]

Where you see "IAM role ARN", click on the hyperlink, which will open up IAM.  

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/iam-viewing-sagemaker-role.png]]

Select the option to **"Add inline policy"**.



Where it shows the tabs "Visual Editor" and "JSON", click on **"JSON"**. 

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/iam-create-policy.png]]

Then paste in the following JSON in the window.  

[iam-policy.json](https://github.com/dupled3031/AWS-AIML-examples/blob/master/setup/iam-policy.json)

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/json-edit.png]]

After pasting.

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/policy%20after%20copy-paste.png]]

Click continue/review policy.

Give it a name like aimlbootcamppolicyforsagemaker

Step through all the steps. You should have something that looks like this.

[[https://github.com/dupled3031/AWS-AIML-examples/blob/master/images/iam-policy-done.png]]


