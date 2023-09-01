# Secret Management

AWS Secrets Manager
- Not version controlled

SOPS
- Encryption/Decryption
- Not a secret manager
- Requires AWS KMS key
- Encrypted files can be checked into version control

AWS Key Management Service (KMS)
- Centralized Key
- One key for each deployment environment (development, staging)

Gopass
- Decentralized keys, creates one PGP key per developer
- Encrypted files can be checked into version control

helm-secrets
- Helm plugin


values.yaml + Secrets/values.yaml = build/values.yaml

```sh
.
├── build
│   └── values.yaml  # The complete values file (merge of the other two files)
│
├── Secrets
│   └── values.yaml  # Only contains sensitive values
│
└── values.yaml      # Contains non-sensitive values (OK to version control)
```

# fence-config.yaml

```yaml
fence:
  FENCE_CONFIG:
    ENCRYPTION_KEY: foo
```

# user.yaml

```yaml
fence:
    USER_YAML: |
        <contents of user.yaml>
```

# values.yaml

```yaml
portal:
  gitops:
    json: |
      <contents of gitops.json>
```

```yaml
global:
  revproxyArn:
  postgres:
    master:
        host: foo
        username: bar
        password: baz
        port: 5432

postgresql:
  auth:
    postgresPassword: foo

aws-es-proxy:
  esEndpoint: foo
  secrets:
    awsAccessKeyId: bar
    awsSecretAccessKey: baz

arborist:
  postgres:
    password: foo
audit:
  postgres:
    password: bar
fence:
  postgres:
    password: baz
indexd:
  postgres:
    password: bat
metadata:
  postgres:
    password: foo
peregrine:
  postgres:
    password: bar
requestor:
  postgres:
    password: baz
sheepdog:
  postgres:
    password: bat
wts:
  postgres:
    password: foo
```