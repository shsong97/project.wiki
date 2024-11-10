Welcome to the project wiki!

# Aws setup

### w3 bucket policy 
정책 설정시 resource 부분에 /* 을 넣어여 forbidden 403 에러가 발생하지 않음


    {
    "Version": "2012-10-17",
    "Id": "Policy1731203836002",
    "Statement": [
        {
            "Sid": "Stmt1731203829763",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::shsong97-vue-project/*"
        }
    ]
    }


