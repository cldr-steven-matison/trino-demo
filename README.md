# Trino Virtual Warehouse on CDP (cloudera.cloud)

I provision a Trino Virtual Warehouse on Cloudera Data Warehouse (CDW) with one idempotent Ansible
playbook. Trino VW support landed in `cloudera.cloud`'s `dw_virtual_warehouse` at commit
[`5ad1809`](https://github.com/cloudera-labs/cloudera.cloud/commit/5ad1809), which adds `type: trino`
and a Trino-only `connectors` full-sync list. The playbook is pinned at main
[`e7f1cea`](https://github.com/cloudera-labs/cloudera.cloud/commit/e7f1cea), where `dw_cluster`
uses direct API calls and takes `env` and `aws: {lb_subnets, worker_subnets}`.

`provision-trino-vw.yml` chains the whole stack against an existing CDP environment:

1. Activate a CDW cluster on the environment (`dw_cluster`).
2. Create a Database Catalog inside it (`dw_database_catalog`).
3. Create the Trino Virtual Warehouse (`dw_virtual_warehouse`, `type: trino`).

Auth comes from the default profile in `~/.cdp/credentials`, so the playbook holds no secrets. Every
module reconciles to `state: present`, so the playbook is safe to re-run.

## Built on

- [`cloudera-labs/cloudera.cloud`](https://github.com/cloudera-labs/cloudera.cloud), the Ansible collection, pinned at `e7f1cea`.
- [`cloudera-labs/cdpy`](https://github.com/cloudera-labs/cdpy), the SDK that `dw_database_catalog` needs.
- [`cloudera-labs/cdp-tf-quickstarts`](https://github.com/cloudera-labs/cdp-tf-quickstarts), which builds the `semi-private` environment this runs on.

[`iceberg-rest-catalog-demo`](https://github.com/cldr-steven-matison/iceberg-rest-catalog-demo) runs this playbook in its weekly rebuild.

## The environment has to be CDW-capable

CDW/EKS activation needs private worker subnets and CDW-ready IAM and subnet tagging. A
public-subnet-only environment cannot activate CDW. The create is accepted, then EKS bring-up
flips to `Error` at about 6 minutes with no reason surfaced by the API. Build the target environment
with private worker subnets (on the [cdp-tf-quickstarts](https://github.com/cloudera-labs/cdp-tf-quickstarts)
this is the `semi-private` deployment template) before running this playbook.

## Environment setup

```bash
python3 -m venv ~/.venvs/clouderacloud
source ~/.venvs/clouderacloud/bin/activate
pip install ansible

# Pin the collection (main e7f1cea; Trino VW support landed at 5ad1809) into the venv's own
# collections dir, and point ANSIBLE_COLLECTIONS_PATH at it
ansible-galaxy collection install \
  git+https://github.com/cloudera-labs/cloudera.cloud.git,e7f1cea --force \
  -p ~/.venvs/clouderacloud/collections

# dw_database_catalog still uses the legacy cdpy SDK (dw_virtual_warehouse and dw_cluster moved
# to cdp_client). Install the cloudera-labs cdpy from git, not the unrelated PyPI package that
# is also named "cdpy".
pip install git+https://github.com/cloudera-labs/cdpy.git
```

## Configure and run

`env_crn` and the private subnet IDs change on every environment rebuild, so the playbook takes
them as extra-vars instead of hardcoding them. Pull both from the live environment:

```bash
ENV_CRN=$(cdp environments describe-environment --environment-name <your-env> | jq -r '.environment.crn')
SUBNETS=$(aws ec2 describe-subnets --filters "Name=tag:Name,Values=<env-prefix>-net-private-*" \
           --query 'Subnets[].SubnetId' --output json | jq -c .)
```

Then run it:

```bash
source ~/.venvs/clouderacloud/bin/activate
ansible-playbook provision-trino-vw.yml -v \
  -e "$(jq -n --arg crn "$ENV_CRN" --argjson subs "$SUBNETS" '{env_crn:$crn, private_subnets:$subs}')"
```

The playbook waits up to 3600s for each step, first the CDW cluster, then the Database Catalog,
then the Trino VW, each to `AVAILABLE`. At the end it prints the Trino coordinator, JDBC and Hue
endpoints on the VW.

## CDW activation config that works

On a private-subnet (`semi-private`) environment, CDW activates with a private load balancer on
the private subnets:

| `dw_cluster` var | value | why |
|---|---|---|
| `private_load_balancer` | `true` | A public LB on a private-subnet env is rejected at intake. |
| `aws.lb_subnets` | the private subnets | Required, and must be explicit. |
| `aws.worker_subnets` | the same private subnets | Workers run on private subnets. |
| `public_worker_node` | `false` | Workers on private subnets. |
| `overlay` | `true` | Private Pod IP range, which conserves VPC IPs in a shared tenant. |

Because the LB is private, the Trino coordinator endpoint is reachable inside the CDP/VPC network
path and not from the public internet. Public access needs a VPN or a bastion into the VPC.

## What NOT to do

- Do not activate CDW with a public LB (`private_load_balancer: false`) on a private-subnet
  environment. CDW intake accepts the request, then flips to `Error` at about 6 minutes with
  `statusReason: null`, and neither the CLI, the UI nor the audit log says why. The LB type is the trap.
- Do not omit the subnets. `awsOptions: null` does not work via CLI or Ansible even though a
  UI-created cluster shows it. Omitting subnets fails immediately with
  `missing AWS activation parameters`, so always pass `aws.lb_subnets` and `aws.worker_subnets`.
- Do not run `cdp environments initialize-aws-compute-cluster`. It is not part of the CDW path.
  It creates a "default" externalized compute cluster that cannot be deleted on its own
  (`default Compute Cluster cannot be deleted by end user`), wedging the environment in
  `COMPUTE_CLUSTER_CREATION_IN_PROGRESS`. Classic CDW (`dw_cluster`) provisions its own EKS.
- Do not `pip install cdpy` from PyPI. That is a different, unrelated package, so install the
  cloudera-labs fork from git.

## License

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
