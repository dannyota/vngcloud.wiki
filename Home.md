# vngcloud

Documentation for `danny.vn/vngcloud`, an unofficial Go SDK and command-line
tool for GreenNode. This is a personal project under the Apache 2.0 license,
not affiliated with GreenNode. GreenNode was called VNG Cloud until its
rename; the module keeps the `vngcloud` name.

## SDK

- [Getting Started](Getting-Started): install, create a client, list
  resources.
- [Authentication](Authentication): IAM User and service-account login,
  TOTP, static tokens, and custom credential providers.
- [Configuration](Configuration): regions, projects, and endpoints.
- [Errors](Errors): `APIError`, `LoginError`, and debug logging.
- [Services](Services): service overview, SDK method examples, and links
  to detailed guides.
- [Backup](Backup): Backup Center backends and policies in `hcm-3` and `han-1`.
- [Billing and Pricing](Billing-and-Pricing): budgets, cost, balances, and
  price quotes.
- [Price Quotes](Price-Quotes): price quotes, vServer prices, and
  discovery metadata.
- [CDN](CDN): published GreenNode CDN IP ranges, vCDN certificate and API
  key reads, Web Accelerator reads and writes, and traffic analytics.
- [Compute](Compute): vServer instances, images, and SSH keys, including
  importing and creating them.
- [Container Registry](Container-Registry): repositories and users,
  including writes and secret handling.
- [Database](Database): vDB catalogs and instances, and the guarded create
  and delete of a private MySQL 8.0 instance.
- [DNS](DNS): hosted zones and records, including writes and waits.
- [IAM](IAM): service account writes, and their self-change and
  privileged-change guards.
- [Load Balancer](LoadBalancer): load balancers, pools, listeners, and L7
  policies, including the price guard, writes, and waits.
- [Monitor](Monitor): vMonitor synthetic checks, and pausing and resuming
  them.
- [Monitor Alerts](Monitor-Alerts): notification channels, log projects,
  and alarms.
- [Monitor Quotas](Monitor-Quotas): check alarm state, transition history,
  quota reads, status, notification orders, and auto-renew.
- [Monitor Synthetic Quota](Monitor-Synthetic-Quota): free create,
  recovery, renewal, unattended ensure, CI outcomes, and deletion effects.
- [Monitor Log Alarms](Monitor-Log-Alarms): creating, updating, and
  deleting log alarms.
- [Storage](Storage): vStorage regions, projects, buckets, S3 keys, and
  bucket settings, including bucket and key writes.
- [Storage Workload Access](Storage-Workload-Access): application identities,
  bucket grants, private key handoff, rotation, and network prerequisites for
  vServer and VKS.
- [Storage Objects](Storage-Objects): native SDK and CLI binary object
  uploads and downloads, one-page listing, HEAD metadata, current-name
  deletion with `--yes`, and server-side copy with `--replace --yes`.
- [Storage Object Copy](Storage-Objects-Copy): replacement consent,
  retained source, metadata limits, and ambiguous-result recovery.
- [Storage: Projects](Storage-Projects): package price discovery, purchase,
  deletion, and auto-renew state and updates.
- [Storage: Bucket Policy](Storage-Bucket-Policy): the per-bucket key
  policy, its template, and the rules.
- [Storage: Bucket Settings](Storage-Bucket-Settings): bucket versioning
  and encryption, plus CORS rules.
- [Network](Network): security groups and their rules, VPCs, subnets,
  and Private DNS, including writes and waits.
- [Public NAT](Network-NAT): inventory, zone and package catalogs, quotes,
  and guarded create and delete operations; paid writes require IAM-user
  login in `han-1`.
- [Private endpoints](Network-Endpoints): quote, create, and delete
  Gateway endpoints from your catalog in `hcm-3`.
- [Site-to-site VPN](Network-VPN): VPN inventory with sites and tunnels.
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
  [CLI: Storage](CLI-Storage), [CLI: VKS](CLI-VKS),
  [CLI: Database](CLI-Database), and [CLI: Backup](CLI-Backup): every operation, its flags, and an example.

## Source

The Wiki mirrors reviewed documentation in
[`docs/wiki/`](https://github.com/dannyota/vngcloud/tree/master/docs/wiki) in
the repository. Submit documentation changes there for review. Changes made
only in the Wiki web UI can be overwritten by a later sync.
