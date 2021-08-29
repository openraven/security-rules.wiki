
**Ensure VPC flow logging is enabled in all VPCs**
  VPC Flow Logs is a feature that enables you to capture information about the IP traffic
  going to and from network interfaces in your VPC. After you've created a flow log, you can
  view and retrieve its data in Amazon CloudWatch Logs. It is recommended that VPC Flow
  Logs be enabled for packet "Rejects" for VPCs.

  Perform the following to determine if VPC Flow logs is enabled:
  Via the Management Console:
    1. Sign into the management console
    2. Select Services then VPC
    3. In the left navigation pane, select Your VPCs
    4. Select a VPC
    5. In the right pane, select the Flow Logs tab.
    6. If no Flow Log exists, click Create Flow Log
    7. For Filter, select Reject
    8. Enter in a Role and Destination Log Group
    9. Click Create Log Flow
    10. Click on CloudWatch Logs Group
  Note:
    Setting the filter to "Reject" will dramatically reduce the logging data accumulation
    for this recommendation and provide sufficient information for the purposes of breach
    detection, research and remediation. However, during periods of least privilege security
    group engineering, setting this the filter to "All" can be very helpful in discovering existing
    traffic flows required for proper operation of an already running environment.
  Impact:
    By default, CloudWatch Logs will store Logs indefinitely unless a specific retention period
    is defined for the log group. When choosing the number of days to retain, keep in mind the
    average days it takes an organization to realize they have been breached is 210 days (at the
    time of this writing). Since additional time is required to research a breach, a minimum 365
    day retention policy allows time for detection and research. You may also wish to archive
    the logs to a cheaper storage service rather than simply deleting them. See the following
    AWS resource to manage CloudWatch Logs retention periods:
      1. http://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/SettingLogRetention.html



**Ensure all EC2 EBS Volumes has snapshots**
  
Availability of the snapshot could prevent data lose and will simplify restoring in case of data encryption
  Current rule check existence of Snapshots for EBS Volumes of running EC2 instances

  1. Open the Amazon EC2 console at https://console.aws.amazon.com/ec2/.
  2. Choose Snapshots under Elastic Block Store in the navigation pane.
  3. Choose Create Snapshot.
  4. For Select resource type, choose Volume.
  5. For Volume, select the volume.
    (Optional) Enter a description for the snapshot.
    (Optional) Choose Add Tag to add tags to your snapshot. For each tag, provide a tag key and a tag value.
  6. Choose Create Snapshot.

**Ensure credentials unused for 90 days or greater are disabled**
  AWS IAM users can access AWS resources using different types of credentials, such as
  passwords or access keys. It is recommended that all credentials that have been unused in
  90 or greater days be removed or deactivated.

  Perform the following to remove or deactivate credentials:
    1. Login to the AWS Management Console:
    2. Click Services
    3. Click IAM
    4. Click on Users
    5. Click on Security Credentials
    6. As an Administrator
      - Click on Make Inactive for credentials that have not been used in 90 Days
    7. As an IAM User
      - Click on Make Inactive or Delete for credentials which have not been used in 9


**Ensure the default security group of every VPC restricts all traffic**
  
A VPC comes with a default security group whose initial settings deny all inbound traffic,
  allow all outbound traffic, and allow all traffic between instances assigned to the security
  group. If you don't specify a security group when you launch an instance, the instance is
  automatically assigned to this default security group. Security groups provide stateful
  filtering of ingress/egress network traffic to AWS resources. It is recommended that the
  default security group restrict all traffic.
  The default VPC in every region should have its default security group updated to comply.
  Any newly created VPCs will automatically contain a default security group that will need
  remediation to comply with this recommendation.

  Security Group Members
  Perform the following to implement the prescribed state:
    1. Identify AWS resources that exist within the default security group
    2. Create a set of least privilege security groups for those resources
    3. Place the resources in those security groups
    4. Remove the resources noted in #1 from the default security group
  Security Group State
    1. Login to the AWS Management Console at
    https://console.aws.amazon.com/vpc/home
    2. Repeat the next steps for all VPCs - including the default VPC in each AWS region:
    3. In the left pane, click Security Groups
    4. For each default security group, perform the following:
    5. Select the default security group
    6. Click the Inbound Rules tab
    7. Remove any inbound rules
    8. Click the Outbound Rules tab
    9. Remove any inbound rules
  Recommended:
    IAM groups allow you to edit the "name" field. After remediating default groups rules for all
    VPCs in all regions, edit this field to add text similar to "DO NOT USE. DO NOT ADD RULES"

**Ensure AWS Config is enabled in all regions**
AWS Config is a web service that performs configuration management of supported AWS
  resources within your account and delivers log files to you. The recorded information
  includes the configuration item (AWS resource), relationships between configuration items
  (AWS resources), any configuration changes between resources. It is recommended to
  enable AWS Config be enabled in all region

  To implement AWS Config configuration:
  Via AWS Management Console:
    1. Select the region you want to focus on in the top right of the console
    2. Click Services
    3. Click Config
    4. Define which resources you want to record in the selected region
    5. Choose to include global resources (IAM resources)
    6. Specify an S3 bucket in the same account or in another managed AWS account
    7. Create an SNS Topic from the same AWS account or another managed AWS account
  Via AWS Command Line Interface:
    1. Ensure there is an appropriate S3 bucket, SNS topic, and IAM role per the AWS Config Service prerequisites.
    2. Run this command to set up the configuration recorder
      aws configservice subscribe --s3-bucket my-config-bucket --sns-topic
      arn:aws:sns:us-east-1:012345678912:my-config-notice --iam-role
      arn:aws:iam::012345678912:role/myConfigRole
    3. Run this command to start the configuration recorder:
      start-configuration-recorder --configuration-recorder-name <value

**Avoid the use of the "root" account**
 The "root" account has unrestricted access to all resources in the AWS account. It is highly
  recommended that the use of this account be avoided.

**Ensure CloudTrail logs are encrypted at rest using KMS CMKs**

  AWS CloudTrail is a web service that records AWS API calls for an account and makes those
  logs available to users and resources in accordance with IAM policies. AWS Key
  Management Service (KMS) is a managed service that helps create and control the
  encryption keys used to encrypt account data, and uses Hardware Security Modules
  (HSMs) to protect the security of encryption keys. CloudTrail logs can be configured to
  leverage server side encryption (SSE) and KMS customer created master keys (CMK) to
  further protect CloudTrail logs. It is recommended that CloudTrail be configured to use
  SSE-KMS

  Perform the following to configure CloudTrail to use SSE-KMS Via the Management Console
    1. Sign in to the AWS Management Console and open the CloudTrail console at
    https://console.aws.amazon.com/cloudtrail
    2. In the left navigation pane, choose Trails .
    3. Click on a Trail
    4. Under the S3 section click on the edit button (pencil icon)
    5. Click Advanced
    6. Select an existing CMK from the KMS key Id drop-down menu
    Note - Ensure the CMK is located in the same region as the S3 bucket
    Note - You will need to apply a KMS Key policy on the selected CMK in order for
      CloudTrail as a service to encrypt and decrypt log files using the CMK provided.
      Steps are provided here for editing the selected CMK Key policy
    7. Click Save
    8. You will see a notification message stating that you need to have decrypt
    permissions on the specified KMS key to decrypt log files.
    9. Click Yes
  Via CLI
    aws cloudtrail update-trail --name <trail_name> --kms-id
    <cloudtrail_kms_key>
    aws kms put-key-policy --key-id <cloudtrail_kms_key> --policy
    <cloudtrail_kms_key_policy>

**Ensure CloudTrail is enabled in all regions**

  Perform the following to enable global (Multi-region) CloudTrail logging:
  Via the management Console
    1. Sign in to the AWS Management Console and open the IAM console at
    https://console.aws.amazon.com/cloudtrail
    2. Click on Trails on the left navigation pane
    3. Click Get Started Now , if presented
       Click Add new trail
       Enter a trail name in the Trail name box
       Set the Apply trail to all regions option to Yes
       Specify an S3 bucket name in the S3 bucket box
       Click Create
    4. If 1 or more trails already exist, select the target trail to enable for global logging
    5. Click the edit icon (pencil) next to Apply trail to all regions , Click Yes and
    Click Save.
    6. Click the edit icon (pencil) next to Management Events click All for setting
    Read/Write Events and Click Save.
  Via CLI
    aws cloudtrail create-trail --name <trail_name> --bucket-name <s3_bucket_for_cloudtrail> --is-multi-region-trail
    aws cloudtrail update-trail --name <trail_name> --is-multi-region-trail
  Note: Creating CloudTrail via CLI without providing any overriding options configures
    Management Events to set All type of Read/Writes by default.

**Ensure CloudTrail log file validation is enabled**

  CloudTrail log file validation creates a digitally signed digest file containing a hash of each
  log that CloudTrail writes to S3. These digest files can be used to determine whether a log
  file was changed, deleted, or unchanged after CloudTrail delivered the log. It is
  recommended that file validation be enabled on all CloudTrails

  Perform the following to enable log file validation on a given trail:
  Via the management Console
    1. Sign in to the AWS Management Console and open the IAM console at
    https://console.aws.amazon.com/cloudtrail
    2. Click on Trails on the left navigation pane
    3. Click on target trail
    4. Within the S3 section click on the edit icon (pencil)
    5. Click Advanced
    6. Click on the Yes radio button in section Enable log file validation
    7. Click Save
  Via CLI
    aws cloudtrail update-trail --name <trail_name> --enable-log-file-validation
  Note that periodic validation of logs using these digests can be performed by running the following command:
    aws cloudtrail validate-logs --trail-arn <trail_arn> --start-time
    <start_time> --end-time <end_time>

**Ensure security questions are registered in the AWS account**

The AWS support portal allows account owners to establish security questions that can be
used to authenticate individuals calling AWS customer service for support. It is
recommended that security questions be established.

  Perform the following in the AWS Management Console:
- Login to the AWS Account as root
- Click on the <Root_Account_Name> from the top right of the console
- From the drop-down menu Click My Account
- Scroll down to the Configure Security Questions section 
- Click on Edit
- Click on each Question
  - From the drop-down select an appropriate question
  - Click on the Answer section
  - Enter an appropriate answer
    - Follow process for all 3 questions
- Click Update when complete
- Place Questions and Answers and place in a secure physical location