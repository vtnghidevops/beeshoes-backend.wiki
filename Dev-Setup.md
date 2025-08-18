# Developer Setup Guide

## Tổng quan

Hướng dẫn setup development environment, SSH keys và signed commits cho Developer team.

---

# II. Dev

## 1. Setup Development Environment

**B1: Fork Repository**

1. Vào repository chính được DevOps setup
2. Click nút **Fork** (góc phải trên)
3. **Quan trọng:** Bỏ tích **"Copy the main branch only"**

   **Lý do:** Để có tất cả branches (develop, staging...) cho development

![image.png](images/image%2011.png)

B2: Sau khi fork repo về, tiến hành kiểm tra

- B2.1: Ở tại máy local, kiểm tra version git

```tsx
git --version
```

→ Nếu version > 2.34 → Tiến hành bước 3, nếu không tiếp hành upgrade version lên mới nhất

→ Với window: [https://git-scm.com/downloads](https://git-scm.com/downloads) → Rồi install để lên version mới nhất

→ Với Linux, chạy các command sau:

```tsx
sudo add-apt-repository ppa:git-core/ppa -y
sudo apt update
sudo apt install git
git --version
```

**B3: Tạo SSH Key**

SSH Key dùng để:

- Authenticate với GitHub không cần password
- Sign commits để verify identity

**Windows (PowerShell) - Run as Administrator:**

```tsx
ssh-keygen -t ed25519 -C "your-email-account" -f $env:USERPROFILE\.ssh\id_ed25519_<name-key>
```

→ Xem public key để copy:

```tsx
cat $env:USERPROFILE\.ssh\id_ed25519_<name-key>.pub
```

**Lưu ý:** Copy toàn bộ output (từ ssh-ed25519 đến email)

→ Vào GitHub → **Settings** (avatar góc phải)

![image.png](images/image%2012.png)

→ **SSH and GPG keys** → **New SSH Key**

**Cần thêm 2 lần với 2 mục đích khác nhau:**

1. **Type: Authentication Key**

   - Title: "My Dev Machine - Auth"
   - Paste public key vào

2. **Type: Signing Key**
   - Title: "My Dev Machine - Signing"
   - Paste cùng public key vào

**Lý do:** Authentication cho git operations, Signing cho verify commits

![image.png](images/image%2013.png)

- Linux:

```tsx
ssh-keygen -t ed25519 -C "you@company.com" -f ~/.ssh/id_ed25519_<key-name>
cat ~/.ssh/id_ed25519_<key-name>.pub
```

→ Sau đó làm các bước như window

B4: Quay về máy, chạy các lệnh

- Window trên powershell

```tsx
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519_<key-name>
ssh-add -l  # thấy fingerprint là ok

Sau đó nano C:\Users\<you>\.ssh\config thêm vào cuối file, làm tương tự cho linux
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_<key-name>
  IdentitiesOnly yes
```

- Linux

```tsx
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_<key-name>
ssh-add -l
```

B5: Sau khi setup các bước trên thành công, tiến hành clone repo đã fork về máy với mod SSH

```tsx
git clone git@github.com:TanNghi029/beeshoes-backend.git
git branch
```

**Quan trọng:** Luôn tạo feature branch từ develop, không từ main

**Workflow đúng:**

```tsx
# 1. Checkout develop branch
git checkout develop

# 2. Pull latest changes
git pull origin develop

# 3. Tạo feature branch
git checkout -b feature/login
```

**Branch naming convention:**

- `feature/tên-tính-năng`
- `bugfix/tên-bug`
- `hotfix/tên-hotfix`

B6: Cấu hình signing và verify commit, chạy tại repo đã clone, nếu muốn config cho tất cả repo về sau add thêm `—global` như cách linux làm

- Window:

```tsx
git config gpg.format ssh
git config user.signingkey "$env:USERPROFILE\.ssh\id_ed25519_<key-name>"
git config commit.gpgsign true
```

- Linux

```tsx
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519_<key-name>
git config --global commit.gpgsign true
```

- Sau khi config xong, ở repo này chạy tiến các lệnh sau lần lượt, nếu win không có chmod thì mở git bash khi cài đặt git và cd tới thư mục đó là được

```tsx
mkdir .githooks
----
- Tại đây có thể mở trình editor như nano paste từ bin/sh -> fi hoặc chạy lệnh dưới
----
cat >.githooks/prepare-commit-msg <<'SH'
#!/bin/sh
# Bỏ qua commit merge để đỡ rác message
case "$2" in
  merge) exit 0 ;;
esac
# Thêm DCO nếu chưa có
if ! grep -qi '^Signed-off-by: ' "$1"; then
  name=$(git config user.name)
  email=$(git config user.email)
  printf '\nSigned-off-by: %s <%s>\n' "$name" "$email" >> "$1"
fi
SH
----
chmod +x .githooks/prepare-commit-msg
git config core.hooksPath .githooks
```

- Kiểm tra sau khi đã config hết, thử git add + commit một file như cách thường làm

```tsx
git add .
git commit -m "feat: add login page"
```

→ Chạy lệnh

```tsx
git log -1 --pretty=%B | findstr /i "Signed-off-by:" # win

git log -1 --pretty=%B | sed -n '/^Signed-off-by:/Ip' # Linux
```

→ Nếu ra kết quả như này là thành công

![image.png](images/image%2014.png)

- Thử Push lên 1 branch test, nếu thấy commit như này là đạt tiêu chuẩn

![image.png](images/image%2015.png)

- Nếu muốn unset các config trên run các command bên dưới, lúc này có thể hoạt động theo cách thông thường, nhưng nếu muốn làm việc với các repo chính project thì sẽ bị block

```tsx
git config --unset core.hooksPath
git config --unset commit.gpgsign
git config --unset gpg.format
git config --unset user.signingkey
```

B7: Khi làm việc tới mức độ nào đó, phía dev tạo pull request từ repo fork về lại repo gốc bằng cách tạo pull request như cách thông thường, rồi chờ đợi người có thẩm quyền accept pull-request để merge vào branch env tương ứng

![image.png](images/image%2016.png)

![image.png](images/image%2017.png)

→ Trường hợp nếu signed-off thiếu trong trường hợp miss config bên trên, sẽ có AI recommed fix lỗi này, sau đó tạo lại pull-request

B8: Để đồng bộ repo gốc với repo của đã fork, có thể add 1 git remote thêm và kết hợp với git pull để đồng bộ, và tiếp tục làm việc như cũ

```tsx
git remote add upstream https://github.com/vtnghidevops/beeshoes-backend.git
git pull upstream <branch>
```
