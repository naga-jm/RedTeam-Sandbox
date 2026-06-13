# Lab 3 – OSINT Reconnaissance with Recon-ng

## Objective
Use Recon-ng modules to perform passive reconnaissance against `github.com` and `ucmo.edu`: discovering sensitive files, resolving hostnames to IPs, profiling, and querying a search engine for domain hosts.

## 1. Discover Interesting Files (github.com)
Started Recon-ng and loaded the file-discovery module:

```
[recon-ng][default] > modules load discovery/info_disclosure/interesting_files
[recon-ng][default] > info
[recon-ng][default] > options set SOURCE github.com
[recon-ng][default] > options set PROTOCOL https
[recon-ng][default] > options set PORT 443
[recon-ng][default] > run
```

**Result:** Recon-ng identified two interesting files exposed on github.com:
- `https://github.com/robots.txt`
- `https://github.com/crossdomain.xml`

![Step 1](screenshots/step01.png)
![Step 2](screenshots/step02.png)
![Step 3](screenshots/step03.png)
![Step 4](screenshots/step04.png)

## 2. Resolve Hostnames to IP Addresses (ucmo.edu)
After enumerating hostnames for `ucmo.edu`, the corresponding IP addresses were resolved:

```
modules load recon/hosts-hosts/resolve
run
```

![Step 5](screenshots/step05.png)
![Step 6](screenshots/step06.png)

## 3. Profiler Module
Ran the profiler module using the analyst's name as the source to discover associated social profiles:

```
modules load recon/profiles-profiles/profiler
options set SOURCE <your_name>
info
run
```

**Result:** Two profiles were found matching the configured source name, with a summary returned.

![Step 7](screenshots/step07.png)

## 4. Bing Domain-to-Host Discovery (github.com)
Set up the workspace database and ran the Bing-based host discovery module against `github.com`:

```
db schema
db insert companies
show companies
db insert domains
show domains
modules load recon/domains-hosts/bing_domain_web
run
```

![Step 8](screenshots/step08.png)
![Step 9](screenshots/step09.png)
![Step 10](screenshots/step10.png)
![Step 11](screenshots/step11.png)
![Step 12](screenshots/step12.png)
![Step 13](screenshots/step13.png)

## Key Takeaways
- Recon-ng's modular framework makes OSINT collection (file discovery, host resolution, profiling, search-engine enumeration) fast and repeatable.
- Exposed files like `robots.txt` and `crossdomain.xml` can reveal information about a site's structure and cross-domain policies.
- Search-engine-based modules (e.g., `bing_domain_web`) can passively enumerate subdomains/hosts associated with a target domain.
