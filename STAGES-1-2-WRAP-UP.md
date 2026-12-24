# Stages 1 and 2: wrap-up

> Stages 1 and 2 are the **basic foundation** of RedeemALL: one web server, then a private database behind it.
> They are finished and stay as they are. The serious, real-world work (security, AIOps, scale) starts in Stages 3 and 4.

## What exists now
```
Internet
   │  HTTP :80 (anyone)          SSH :22 (my IP only)
   ▼
NSG ── Web VM: Ubuntu 24.04, Apache2 + PHP        WebSUB 10.0.1.0/24
   │
   │  MySQL :3306 and SSH :22, allowed only from WebSUB
   ▼
NSG ── DB VM redeemall-db: MySQL 8, NO public IP   DbSUB 10.0.2.0/24

Resource group RedeemALL · VNet RedeemALL_vnet 10.0.0.0/16 · Canada Central
```

| Stage | What it delivered | Details |
|---|---|---|
| 1 | A locked-down Linux web server on Azure serving the RedeemALL offers page | [stage-1-azure-vm](stage-1-azure-vm/) |
| 2 | Offers moved into MySQL on a second VM that has no public IP and only talks to the web subnet | [stage-2-database-vm](stage-2-database-vm/) |

## Tools and services used
| Area | Tools | Used for |
|---|---|---|
| Azure networking | Resource group, VNet, two subnets, two NSGs | Separating the web tier and the database tier, and controlling who can reach each |
| Azure compute | 2 × Ubuntu 24.04 VMs (web VM with a public IP, DB VM with none) | Hosting the website and the database |
| Web server | Apache2, PHP, `libapache2-mod-php`, `php-mysql` | Serving the offers page and connecting it to MySQL |
| Database | MySQL 8 (`REDEEMALL` database, `cards` and `offers` tables, foreign key) | Storing cards and offers permanently |
| Access and file transfer | SSH (direct to the web VM, jump through it to the DB VM), WinSCP | Managing both servers and copying the app files |
| Linux admin | `apt`, `systemctl`, `chown`, `chmod`, `find`, `nano`, Apache error log | Installing packages, running services, permissions, troubleshooting |
| Source control | Git and GitHub, `.gitignore`, `db.example.php` template | Publishing the work without publishing the database password |
| Building the code | AI-assisted "vibe coding", then reviewed, deployed and tested by me | Writing the PHP page and SQL |

## What I learned
**Networking and security**
- How a VNet, its subnets and NSGs fit together to control traffic to each VM.
- Allowing SSH only from my own IP keeps port 22 closed to the rest of the internet.
- A database VM with **no public IP** can't be seen from the internet, and can still be managed by jumping through the web VM.
- Defence in depth: the NSG only lets WebSUB reach port 3306, *and* the MySQL user `redeemuser@'10.0.1.%'` only works from that subnet.
- A *private subnet* in Azure has no default outbound internet, so a VM there can't run `apt install` until that is changed or another outbound path is added.
- Secrets stay out of a public repo: the real `db.php` lives only on the server.

**Linux and the app**
- Linux is case-sensitive everywhere: the `IMAGES` folder, and MySQL database names (`REDEEMALL` is not `RedeemALL`).
- Apache serves files as `www-data`, so ownership and 755/644 permissions matter.
- If the browser shows PHP code, Apache's PHP module isn't active.
- `/var/log/apache2/error.log` turns a blank "HTTP 500" into the real error.
- Moving data from code into a database (one-to-many `cards` → `offers`) makes changes like "Mark as used" permanent.

## Problems I solved
| Stage | Problem | Fix |
|---|---|---|
| 1 | Browser showed PHP code instead of the page | Installed `libapache2-mod-php` and started Apache |
| 2 | DB VM couldn't download MySQL | Turned off "private subnet" on `DbSUB` |
| 2 | HTTP 500: *Access denied ... to database 'RedeemALL'* | Matched the case `REDEEMALL` in `db.php` and the `GRANT` |
| 2 | Page loaded with no styling | Built the styles into `index.php` |

## Known gaps carried into Stages 3 and 4
These are deliberate shortcuts of a basic setup, and the later stages fix them:
- VMs sign in with passwords, not SSH keys.
- The site is HTTP only, with no HTTPS certificate.
- The DB VM's outbound internet was opened by turning off "private subnet" instead of adding a controlled outbound path such as a NAT gateway.
- The database password sits in a file on the web VM instead of a secrets store.
- Images live on one VM's disk, and there is a single web server with no load balancing or monitoring.

Next: [Stage 3](stage-3-storage-account/) and [Stage 4](stage-4-scale-set-load-balancer/).
