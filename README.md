# SonarQube-projects
This is test project for SonarQube
# SonarQube Practice — Day 1 Notes

## Goal for the day
Get SonarQube running on an EC2 instance and successfully scan a real Java project (Spring PetClinic), understanding each tool along the way — not just running commands blindly.

---

## What we did, step by step

### 1. Launched EC2 and installed Docker
- Spun up a t3.medium EC2 instance (Ubuntu).
- Installed Docker, enabled it as a service, added our user to the `docker` group so we don't need `sudo` for every command.

### 2. Ran SonarQube in a container
- Set `vm.max_map_count=262144` — a kernel setting SonarQube's search engine (Elasticsearch) requires to start at all. Without this, SonarQube won't boot.
- Ran `docker run -d --name sonarqube -p 9000:9000 sonarqube:community`.
- Opened port 9000 in the EC2 Security Group so the browser could reach it.
- Logged into the SonarQube web UI and changed the default password.

**Learning:** SonarQube is just a web app in a container — Elasticsearch under the hood is what actually needs care (memory, kernel settings).

### 3. Ran out of disk space
- Installing `default-jdk` pulled in a huge desktop/GUI dependency chain (fonts, GTK, graphics drivers) that a headless server doesn't need — this filled up the default 8GB root volume completely.
- **Fix:** Resized the EBS volume to 30GB in AWS Console, then grew the partition and filesystem on the OS side:
  ```
  sudo growpart /dev/nvme0n1 1
  sudo resize2fs /dev/nvme0n1p1
  ```

**Learning:** Cloud servers don't come with much disk by default. Always check `df -h` before/after installing anything heavy. Prefer `-headless` package variants on servers — they skip GUI dependencies entirely.

### 4. Fixed a broken package (dpkg error)
- The disk running out mid-install left a package (`libibus-1.0-5`, a GUI input tool we didn't even need) in a broken, half-installed state, which blocked all future `apt install` commands.
- **Fix:** Force-removed the broken package instead of trying to repair it, since it wasn't actually needed:
  ```
  sudo dpkg --remove --force-remove-reinstreq libibus-1.0-5
  sudo apt autoremove -y
  ```

**Learning:** A single broken package can block ALL future installs until it's resolved. `dpkg --configure -a` is the first thing to try; if that fails, decide whether to fix or remove the offending package.

### 5. Installed Java + Maven properly
- Installed `openjdk-17-jdk-headless` and `maven` — the lean, server-appropriate versions (no GUI baggage).
- Confirmed with `java -version` and `mvn -version`.

### 6. Ran the actual SonarQube scan
- Cloned `spring-petclinic` (a sample Java project) to have something real to analyze.
- Used the exact Maven command SonarQube's UI generated, with our project's token and host URL.
- Hit a few build blockers along the way (see below) — all normal, all fixable.

### 7. Multi-line commands broke when pasted
- Copy-pasting a command with `\` line continuations into the browser terminal silently broke it apart, so parts of the command ran as separate (invalid) commands.
- **Fix:** Wrote the whole command into a script file (`run-sonar.sh`) as one single line instead of pasting multi-line commands directly.

**Learning:** For anything more than a one-liner, save it to a script file first. It's more reliable than pasting into a terminal, and you can reuse it.

### 8. Checkstyle flagged our own script
- PetClinic has a built-in "NoHttp" rule that scans every file in the repo folder for `http://` links — including our `run-sonar.sh`, if it sat inside the repo folder.
- **Fix:** Moved the script one level up, outside the git repo, and pointed Maven at the repo with `-f spring-petclinic/pom.xml`.

**Learning:** Some projects have their own strict code-quality rules baked in (this is Checkstyle, a code-style checker — similar spirit to SonarQube but simpler, runs earlier in the build). Keep helper scripts outside the actual project folder.

### 9. Two flaky tests failing the build
- `PostgresIntegrationTests` needs Docker-in-Docker access to spin up a real Postgres container — not viable in our current setup.
- **Fix:** Excluded just those tests: `-Dtest='!PostgresIntegrationTests' -DfailIfNoTests=false`. The other 69 tests still ran normally.

**Learning:** Not every failing test means your setup is wrong — some tests have infra requirements of their own. Knowing how to selectively exclude tests is a normal, useful skill.

### 10. SonarQube kept crashing mid-scan (the big one)
- Symptom: SonarQube container would exit right when the scan reached the "upload to Sonar" step.
- Diagnosed using `docker logs sonarqube --tail 100` → found:
  ```
  ERROR: Elasticsearch exited unexpectedly, with exit code 137
  ```
- **Exit code 137 = the Linux kernel forcibly killed the process (OOM killer)** — memory ran out.
- Root cause: SonarQube + Elasticsearch + Maven's build JVM + the Sonar scanner's own JVM were all competing for the same ~4GB of RAM at once.
- **Fix:** Added a 2GB swap file — gives the system breathing room during short memory spikes instead of crashing:
  ```
  sudo fallocate -l 2G /swapfile
  sudo chmod 600 /swapfile
  sudo mkswap /swapfile
  sudo swapon /swapfile
  echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
  ```

**Learning:** Exit code 137 = OOM kill, basically always. `docker logs` and `dmesg` are your first stops when a container mysteriously dies. Swap is a cheap, real fix for small servers running memory-hungry tools like SonarQube — not a hack, a legitimate mitigation.

### 11. Success
- Re-ran the scan. Build succeeded, all 69 relevant tests passed, coverage data was collected via JaCoCo, and the analysis uploaded successfully:
  ```
  ANALYSIS SUCCESSFUL, you can find the results at: http://<ec2-ip>:9000/dashboard?id=test-project
  BUILD SUCCESS
  ```
- Confirmed SonarQube stayed alive afterward (`docker ps` showed "Up", not restarted).

---

## Skills you now have real hands-on experience with
- Docker basics: running containers, reading logs, checking status
- EC2 disk management: resizing EBS volumes, growing partitions/filesystems
- Recovering from a broken `dpkg`/`apt` state
- Installing lean, server-appropriate packages (`-headless` variants)
- Maven build lifecycle (`clean`, `verify`) and plugin goals (`sonar:sonar`)
- Excluding specific tests from a Maven build
- Diagnosing an OOM kill from exit code 137, `docker logs`, and `dmesg`
- Fixing memory pressure with swap space
- Why scripts should live outside the repo they operate on
- Reading SonarQube's own analysis output end-to-end

---

## What's next (planned)
1. **GitHub Actions** — automate the scan to run automatically on every `git push`, without needing Jenkins. (SonarQube itself has no built-in "watch my repo" feature — something has to trigger it. GitHub Actions is the simplest way, since GitHub's own servers run the build, sidestepping our EC2's RAM limits entirely.)
2. **Kubernetes practice** — using `kind` or `minikube`, likely on a separate small EC2, to get comfortable with Pods, Deployments, Services, and YAML before wiring it into the full pipeline.
3. Eventually: integrate everything into one Jenkins multi-branch pipeline — Git push → Jenkins build → unit tests → SonarQube scan → Docker build → deploy to Kubernetes via Ansible/kubectl.

---

## Practical reminders for next time
- **Stop the EC2 instance** when not practicing — you're billed hourly for compute even if you're not touching it.
- **Rotate your SonarQube token** if it's ever been shared/pasted somewhere (like a screenshot or chat) — do this via SonarQube → My Account → Security.
- Public EC2 IP can change if the instance is stopped/started (unless you attach an Elastic IP) — double check the IP before reusing old scripts.
