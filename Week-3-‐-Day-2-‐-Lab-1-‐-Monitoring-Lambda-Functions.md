# Task 1

Log into AWS with the provided credentials and access the AWS Lambda service under compute.

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%201.png)

# Task 2

Find and click the "Create a function" button to start the function creation wizard in AWS Lambda.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%202.png)

# Task 3

Choose the "Use a blueprint" option, select the "Getting started with Lambda HTTP" template, set the function name to "myLambdaFunction". Then, ensure the option to create a new role with basic Lambda permissions is selected, and acknowledge the "Function URL" by marking the checkbox below the code. Once done, click "Create function" to finalize.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%203.png)

# Task 4

Navigate to the "Configuration" tab under the Function Overview window. Select "Function URL" from the sidebar, and trigger the Lambda function by clicking the URL.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%204.png)

# Task 5

On the loaded page, open the link for "Step 1: Read user input in your Lambda function" and incorporate an interactive form into the page.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%205.png)

# Task 6

Go back to AWS, access the Monitor tab in your Lambda function's console, click "View CloudWatch logs", and examine the most recent log group to ensure it includes execution logs.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%206.png)

# Task 7

Choose the "All alarms" option from the CloudWatch side menu under Alarms, then click on the "Create alarm" button to initiate the alarm creation wizard.

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%207.png)

# Task 8

In the presented windows, click on "Select Metric" and navigate through "Lambda" > "By Function Name". Choose the metric for "myLambdaFunction" with "Duration" as the chosen metric. Lastly, click "Select metric" to confirm your choice.

![Task 8](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%208.png)

# Task 9

Configure the metric conditions by choosing "1 minute" as the period, selecting "Static" for the Threshold type, setting "Lower" as the duration condition, and defining 10 as the threshold value. Lastly, click on "Next" to proceed to the next step.

![Task 9](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%209.png)

# Task 10

Complete the alarm setup by navigating the remaining prompts using the "Next" button and performing the following:
* Remove any default notifications by pressing the "Remove" button.
* Name the alarm "Unusual Execution Time", providing a description "Function terminated too quickly".

Lastly, finalize the process by clicking on "Create Alarm".

![Task 10](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%2010.png)

# Task 11

Go back to your Lambda function's HTTPS page and submit multiple legitimate inputs to establish a baseline for normal function behavior. Then, confirm the state changes to "OK" in the Alarms view.

![Task 11](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%2011.png)

# Task 12

Return to your Lambda function's HTTP page, edit the URL to include ?user[name]=John&user[location]=london as parameters, causing the function to crash and return a null message. Repeat this several times and then check the alarm status in CloudWatch.

![Task 12](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Monitoring%20Lambda%20Functions/Task%2012.png)