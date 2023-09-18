# Gen3 Upload Support

## [Fence](https://github.com/uc-cdis/fence)

- Added multipart support with PR: [Update support for multipart uploads to non-AWS S3 endpoints #1115](https://github.com/uc-cdis/fence/pull/1115)
- Singlepart support with [/upload](https://github.com/ohsu-comp-bio/fence-multipart/blob/feat/multi_part_bucket_param/fence/blueprints/data/blueprint.py#L112-L115) endpoint

## [gen3-client](https://gen3.org/resources/user/gen3-client/)

- Added multipart support with PR: [(feat): Add bucket selection support for multi part upload #123](https://github.com/uc-cdis/cdis-data-client/pull/123)
- Singlepart support with [`upload`](https://github.com/uc-cdis/cdis-data-client/blob/master/gen3-client/g3cmd/upload.go#L22-L31) command

## [Gen3 SDK](https://github.com/uc-cdis/gen3sdk-python)

- No current multipart support
- Singlepart support with [upload_file](https://uc-cdis.github.io/gen3sdk-python/_build/html/file.html#gen3.file.Gen3File.upload_file) method

## Upload Support

| Service     | Multipart | Singlepart |
| ----------- | --------- | ---------- |
| Fence       | ✅        | ✅         |
| gen3-client | ✅        | ✅         |
| Gen3 SDK    | ❌        | ✅         |

## Multipart Upload Storage Support

| Service     | AWS S3 | OHSU MinIO | UCL MinIO | Wasabi | Ceph |
| ----------- | ------ | ---------- | --------- | ------ | ---- |
| Fence       | ✅     | ✅         | ❌        | ✅     | ?    |
| gen3-client | ✅     | ✅         | ❌        | ✅     | ?    |
| Gen3 SDK    | ❌     | ✅         | ❌        | ❌     | ?    |

## Singlepart Upload Storage Support

| Service     | AWS S3 | OHSU MinIO | UCL MinIO | Wasabi | Ceph |
| ----------- | ------ | ---------- | --------- | ------ | ---- |
| Fence       | ✅     | ✅         | ✅        | ✅     | ?    |
| gen3-client | ✅     | ✅         | ✅        | ✅     | ?    |
| Gen3 SDK    | ✅     | ✅         | ✅        | ✅     | ?    |

# ACED Upload Test Results

```
Upload Test Tue Sep 12 13:28:38 PDT 2023

aced-development-ohsu-data-bucket SINGLEPART
1.0M    0.51s
10M     0.87s
100M    3.46s
1000M   39.16s

aced-development-ohsu-data-bucket MULTIPART
1.0M    0.56s
10M     1.24s
100M    5.40s
1000M   32.19s

aced-ohsu-development SINGLEPART
1.0M    1.48s
10M     1.86s
100M    7.22s
1000M   62.53s

aced-ohsu-development MULTIPART
1.0M    1.39s
10M     4.94s
100M    7.33s
1000M   57.03s

aced-wasabi-development SINGLEPART
1.0M    0.98s
10M     0.81s
100M    4.97s
1000M   404.18s

aced-wasabi-development MULTIPART
1.0M    0.78s
10M     1.10s
100M    8.65s
1000M   188.53s
```
