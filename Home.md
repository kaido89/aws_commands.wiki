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