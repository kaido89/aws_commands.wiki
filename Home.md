Python parseargs

```
args = parser.parse_args()
parser.add_argument('-o', '--option', type=str, choices={'1', '2', '3'}, help="option")
parser.add_argument('-rn', '--role_name', type=str, help="Role option")
parser.add_argument('-a', '--accounts', type=str, choices={'1', '2', '3', '4'}, help="which account")
args = parser.parse_args()
args.accounts
```


Get IAM credential report 

```
#!/bin/sh
aws iam generate-credential-report
aws iam get-credential-report --output text --query Content  | base64 -D

```

Get EC2 meta data

```
curl http://169.254.169.254/latest/meta-data
```

Boto3 handle code
```
session = boto3.Session(profile_name='',region_name='')
ec2 = session.client("ec2")
ec2["RouteTables"][0]['Routes']
```