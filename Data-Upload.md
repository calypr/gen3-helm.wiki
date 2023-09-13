# Gen3 Upload Support

Fence
Update support for multipart uploads to non-AWS S3 endpoints #1115
https://github.com/uc-cdis/fence/pull/1115

gen3-client
(feat): Add bucket selection support for multi part upload #123
https://github.com/uc-cdis/cdis-data-client/pull/123

Gen3 SDK
https://github.com/uc-cdis/gen3sdk-python

## Upload Support

| Service     | Multipart | Singlepart |
| ----------- | --------- | ---------- |
| Fence       | ✅        | ✅         |
| gen3-client | ✅        | ✅         |
| Gen3 SDK    | ❌        | ✅         |

## Multipart Upload Storage Support

| Service     | AWS S3 | MinIO | Wasabi | Ceph |
| ----------- | ------ | ----- | ------ | ---- |
| Fence       | ✅     | ✅    | ✅     | ?    |
| gen3-client | ✅     | ✅    | ✅     | ?    |
| Gen3 SDK    | ❌     | ❌    | ❌     | ?    |

## Singlepart Upload Storage Support

| Service     | AWS S3 | MinIO | Wasabi | Ceph |
| ----------- | ------ | ----- | ------ | ---- |
| Fence       | ✅     | ✅    | ✅     | ?    |
| gen3-client | ✅     | ✅    | ✅     | ?    |
| Gen3 SDK    | ✅     | ✅    | ✅     | ?    |

