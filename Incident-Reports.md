# CBDS Project and Program Metadata Loss (April 2024)

- Incident occurred: Thurs April 4, 2024 6:36 PM
- Incident noticed: Thurs April 25, 2024
- Incident resolved: Ongoing as of April 29, 2024 

## Overview ❌

The CBDS system suffered a catastrophic data loss resulting in a loss of Program and Project metadata on the CBDS system. Actual data files were not affected as they were stored in external databases. The Gen3 Programs and Projects to which they belonged were lost due to the following events:
- Loss of Disk Space on the CBDS instance resulted in pods being evicted by the Kubernetes system as part of [Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/).
- One of these pods was the locally running PostgreSQL pod containing the Gen3 Program and Project metadata.
- The `persistence` value for this PostgreSQL pod was not enabled prior to the pod being evicted, resulting in the total loss of existing databases. This value would store the database contents in a [Persistent Volume](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) that would keep the data independent of the PostgreSQL pod's lifecycle.
- Disk space was quickly reclaimed and the evicted pods were restarted. However by then the databases were lost.

Disk space was initially lost due to running Bridge2AI image builds on the CBDS instance (first red flag :triangular_flag_on_post:) which began the disk space issue and led to pods being evicted by Kubernetes. While it's possible that this Node Pressure Eviction could eventually occur on the CBDS instance, the image build absolutely accelerated the issue. 

Both the PostgreSQL and ElasticSearch pods were part of the evicted pods, and while the ElasticSearch pod had a Persistent Volume enabled and was able to restart with data intact, the PostgreSQL pod didn’t have any such volume (second red flag :triangular_flag_on_post:) resulting in the loss of all database contents (including Indexd and Sheepdog databases).

## Resolving the Issue

### Short Term Actions:
- Enable persistence in the PostgreSQL Pod in order to use Persistent Volumes

```yaml
postgresql:
  primary:
    persistence:
      # -- (bool) Option to persist the dbs data.
      enabled: false    <--- Set to false (should have been set to true to enable persistence)
```

- Re-upload and re-index projects and data files

### Long Term Actions:
- Add automated Postgres backups for database recoveries
- Add external Postgres database for database redundancy
- Add Secret Server script for managing values files in Helm. The current "ad-hoc" approach to managing Helm values files contributed to the `persistence` flag being incorrectly set to `false`. A more centralized management of these files would help catch similar errors in the future before they have a chance to be deployed.

## Lessons Learned :white_check_mark:

- Keep production environments as "clean" as possible. Don't rush to the nearest available instances when running time sensitive builds or  workflows. Instead slow down and set up a dedicated build host separate from the production environment to minimize chances of interfering and disrupting any production environment.
- Verify and test that a given database has a backup/redundancy system in place before uploading user data. Fortunately the impact on "external" users was low as this was an internal system, but future impacts to live Gen3 systems could absolutely impact other collaborators and institutions leading to unrecoverable loss of data and research. The importance of data integrity cannot be understated in this environment.

## Additional Resources :books:

- [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/8.1/backup.html)
- [PostgreSQL Automated Backup on Linux](https://wiki.postgresql.org/wiki/Automated_Backup_on_Linux)
- [pg_dumpall](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
- [Automate backups for Amazon RDS for PostgreSQL DB instances by using AWS Batch](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/automate-backups-for-amazon-rds-for-postgresql-db-instances-by-using-aws-batch.html)

---

# ACED Production Down (October 18, 2023)

- Incident occurred: Weds October 18, 2023 1:20PM
- Incident noticed: Weds October 18, 2023 1:20PM
- Incident resolved: Weds October 18, 2023 1:47 PM 

## Overview ❌

- Deployed a values.yaml file into production with an invalid certificate. The ‘global.revproxyArn’ pointed to an [AWS-issued certificate](https://us-west-2.console.aws.amazon.com/acm/home?region=us-west-2#/certificates/7c7b8efd-fd7e-42bb-b177-0cfebd1f06be) with only the wildcard domain ‘*.aced-idp.org’ that is compatible with [development.aced-idp.org](http://development.aced-idp.org/), [staging.aced-idp.org](http://staging.aced-idp.org/), but not [aced-idp.org](http://aced-idp.org/) (the root domain).

- The correct (and previous) ‘global.revproxyArn’ certificate in production was overwritten when updating the values.yaml file “from scratch” by copying the entire file from the latest development/staging values.yaml file and plugging in the production values as opposed to keeping the production values.yaml file in place and only updating the new components.

  - The first “from scratch” method may be quicker but runs the risk of introducing incorrect values during deployment (as seen here) while the recommended later approach keeps the number of potential changes to a minimum.

- This allowed for the staging development to work while the production deployment failed.

<img width="80%" title="production-certificates" src="https://github.com/ACED-IDP/gen3-helm/assets/15309567/b9ec138e-aed4-4cf4-ac8d-400143c8f009" />

## Lessons Learned :white_check_mark:

For upgrading the values.yaml file in production (and for any of the deployments), do the following:

- Run a diff against the current state and updated state. This would have likely caught the erroneous ‘global.revproxyArn’ value.
Listing out the changes and updates prior to deployment can help minimize the risk of outages.

- Don’t rush to update the deployments by copying the values files from previous deployments. Keep them as they are and only update each component at a time.

- Don’t rush to bring down the deployment and install from scratch. This would not have resolved the issue and would have only prolonged the downtime.

- DNS records didn’t change between deployments and were not the cause of the issue. The biggest clue to the cause of the issue was the Common Name field in the production certificate included the “*” prefix, where it should only have the root domain (see attached image for comparison). This is in line with the error shown in Chrome (“NET::ERR_CERT_COMMON_NAME_INVALID”). Firefox did not connect and showed a more generic error (“We can’t connect to the server at aced-idp.org.“).

## Additional Resources :books:
- [Amazon Issued certificate containing both the root domain and wildcards](https://us-west-2.console.aws.amazon.com/acm/home?region=us-west-2#/certificates/6a35ca1b-5afd-45c4-a8b9-58cfdbf06df7)
- [AWS Certificate Manager](https://us-west-2.console.aws.amazon.com/acm/home?region=us-west-2#/certificates/list)


