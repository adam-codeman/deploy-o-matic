# Deploy-o-matic

Deploy-o-matic is a Terraform-based infrastructure project intended to provide
modular, close to like-for-like deployments across vSphere, Proxmox, Hyper-V,
AWS, GCP, Azure, and OCI.

The project should favor reusable modules, provider-specific adapters, explicit
variables, and automation-friendly workflows that can be driven by API calls or
Jenkins pipelines.

## Initial Layout

```text
.
├── automation/
│   ├── api/                 # API entrypoints, request schemas, and wrappers
│   └── jenkins/             # Jenkinsfiles and pipeline helpers
├── docs/                    # Architecture notes and operational guidance
├── environments/
│   ├── dev/                 # Development environment variable sets
│   ├── stage/               # Staging environment variable sets
│   └── prod/                # Production environment variable sets
├── modules/
│   ├── bootstrap/           # Shared initialization and baseline configuration
│   ├── compute/             # VM, instance, and host abstractions
│   ├── network/             # Network, subnet, VLAN, firewall, and routing logic
│   ├── security/            # IAM, secrets, keys, roles, and access controls
│   └── storage/             # Disks, volumes, datastores, buckets, and backups
├── providers/
│   ├── aws/                 # AWS-specific Terraform composition
│   ├── azure/               # Azure-specific Terraform composition
│   ├── gcp/                 # GCP-specific Terraform composition
│   ├── hyperv/              # Hyper-V-specific Terraform composition
│   ├── oci/                 # OCI-specific Terraform composition
│   ├── proxmox/             # Proxmox-specific Terraform composition
│   └── vsphere/             # vSphere-specific Terraform composition
├── scripts/                 # Local helper scripts for validation and tooling
├── stacks/
│   ├── examples/            # Example deployments and reference variable files
│   └── reference/           # Canonical cross-provider deployment patterns
└── tests/                   # Terraform validation, linting, and integration tests
```

## Conventions

- Keep provider-agnostic logic in `modules/`.
- Keep provider-specific implementation details in `providers/<provider>/`.
- Define behavior through variables rather than hard-coded values.
- Treat `stacks/reference/` as the source for like-for-like deployment patterns.
- Keep automation thin: API and Jenkins workflows should call the same Terraform
  entrypoints used locally.
- Add environment-specific values under `environments/`, keeping secrets outside
  the repository.
