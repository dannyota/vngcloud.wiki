# vngcloud

Documentation for `danny.vn/vngcloud`, an unofficial Go SDK and command-line
tool for GreenNode. This is a personal project under the Apache 2.0 license,
not affiliated with GreenNode. GreenNode was called VNG Cloud until its
rename; the module keeps the `vngcloud` name.

## SDK

- [Getting Started](Getting-Started): install, create a client, list
  resources.
- [Authentication](Authentication): IAM User login, TOTP, and static tokens.
- [Configuration](Configuration): regions, projects, and endpoints.
- [Errors](Errors): `APIError`, `LoginError`, and debug logging.
- [Services](Services): every service client and its methods.
- [Backup](Backup): Backup Center backends and policies in `hcm-3`.
- [Billing and Pricing](Billing-and-Pricing): budgets, cost, balances, and
  price quotes.
- [CDN](CDN): the published GreenNode CDN IP ranges, plus the vCDN API key,
  certificate, and API key reads.
- [Compute](Compute): vServer instances, images, and SSH keys, including
  importing and creating them.
- [Container Registry](Container-Registry): repositories and users,
  including writes and secret handling.
- [DNS](DNS): hosted zones and records, including writes and waits.
- [IAM](IAM): service account writes, and their self-change and
  privileged-change guards.
- [Load Balancer](LoadBalancer): load balancers, pools, listeners, and L7
  policies, including the price guard, writes, and waits.
- [Monitor](Monitor): vMonitor synthetic checks, and pausing and resuming
  them.
- [Monitor Alerts](Monitor-Alerts): notification channels, log projects,
  and alarms.
- [Monitor Log Alarms](Monitor-Log-Alarms): creating, updating, and
  deleting log alarms.
- [Storage](Storage): vStorage regions, projects, buckets, and S3 keys,
  including bucket and key create and delete.
- [Storage: Projects](Storage-Projects): regional package prices, purchase,
  and deletion.
- [Storage: Bucket Policy](Storage-Bucket-Policy): the per-bucket key
  policy, its template, and the rules.
- [Storage: Bucket Settings](Storage-Bucket-Settings): bucket versioning
  and CORS rules.
- [Network](Network): security groups and their rules, VPCs, subnets,
  and Private DNS, including writes and waits.
- [Network Route Tables](Network-RouteTables): route tables and routes.
- [Network ACLs](Network-ACLs): ACLs, rules, and subnet associations.
- [Network DHCP Options](Network-DHCPOptions): DHCP options sets and the
  set a VPC uses.
- [Network Virtual IPs](Network-VirtualIPs): private virtual IP writes.
- [Tagging](Tagging): reading and writing resource tags.
- [VKS](VKS): Kubernetes cluster inventory, versions, and quota.
- [Security](Security): what is safe by default, and cannot be turned off.
- [Limitations](Limitations): GreenNode server behaviors the SDK works
  around but cannot fix.

## CLI

- [CLI](CLI): commands, global flags, output, exit codes, and error
  classes.
- [IDs for Create Server](IDs-for-Create-Server): the command or call that
  finds each ID a server quote or create takes.
- [CLI: Billing](CLI-Billing), [CLI: Pricing](CLI-Pricing),
  [CLI: Compute](CLI-Compute), [CLI: IAM](CLI-IAM),
  [CLI: Network](CLI-Network), [CLI: DNS](CLI-DNS),
  [CLI: CDN](CLI-CDN), [CLI: Monitor](CLI-Monitor),
  [CLI: Storage](CLI-Storage), [CLI: VKS](CLI-VKS), and
  [CLI: Backup](CLI-Backup): every operation, its flags, and an example.

## Source

These pages are published from
[`docs/wiki/`](https://github.com/dannyota/vngcloud/tree/master/docs/wiki) in
the repository. Edit them there; changes made in the wiki web UI are overwritten
on the next sync.
