Fixed a race in the shared AWS control-plane HTTP client where a stale pooled connection could be
handed out for low-frequency credential and region calls (STS `AssumeRole`/`AssumeRoleWithWebIdentity`,
IMDS, ECS container credentials, and region resolution). Because these calls occur only on credential
cache miss/near-expiry — often less than once an hour — a pooled connection would sit idle past the
idle-close window of NLBs/ALBs and metadata proxies, and hyper's pool checkout would hand out a
connection the remote had already closed. This surfaced as `connection closed before message completed`
(`hyper::Error(IncompleteMessage)`) or `Connection reset by peer (os error 104)` errors on the
credentials path.

Connection pooling is now disabled for this low-volume control-plane client so a fresh connection is
established per call. The pooled data-plane SDK clients (e.g. `aws_s3`, `aws_cloudwatch_logs`,
`aws_kinesis_streams`, `aws_sqs`) are unaffected and continue to reuse connections.

authors: kevintindall-n26
