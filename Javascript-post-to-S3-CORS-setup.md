Start with https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/s3-example-photo-album.html

The missing piece for me was:
1. After creating the role, load it: https://console.aws.amazon.com/iam/home#/roles
2. Copy the `Role ARN`
3. Use the policy generator: https://awspolicygen.s3.amazonaws.com/policygen.html
  * give PutObject and PutObjectAcl
ex:
```
{
    "Id": "Policy1596079366350",
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1596079361997",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::assets.postcardmailer.us/*",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::427399211077:role/Cognito_assetspostcardmailerusUnauth_Role"
                ]
            }
        }
    ]
}
```
### CORS policy
```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
<CORSRule>
    <AllowedOrigin>http://staging.postcardmailer.us</AllowedOrigin>
    <AllowedMethod>PUT</AllowedMethod>
    <AllowedMethod>HEAD</AllowedMethod>
    <ExposeHeader>ETag</ExposeHeader>
    <AllowedHeader>*</AllowedHeader>
</CORSRule>
</CORSConfiguration>
```