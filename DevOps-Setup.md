# DevOps Setup Guide

## Tổng quan

Hướng dẫn setup repository protection, security compliance và GitFlow workflow cho DevOps team.

---

# I. DevOps

- Mặc định các repo sẽ luôn có các branch sau:

![GitFlow Workflow](images/image18.png)

```tsx
main → sản phẩm chạy prod

develop → tích hợp dev

staging -> tích hợp staging

feature/<tên> → nhánh tính năng của dev (tạo từ develop)

release/<version> → nhánh đóng gói, chuẩn bị lên prod (tạo từ develop)

hotfix/<tên> → sửa lỗi khẩn cấp trên prod (tạo từ main, merge ngược về develop)
```

## 1. Setup Repository Protection

**B1: Tạo Branch Protection Rules**

Khi tạo repo, ta tiến hành vào:

1. **Settings** (tab trên repository)
2. **Rules (Rulesets)**
3. **New ruleset**
4. **New Branch ruleset**

→ Mục đích: Tạo các rule bảo vệ cho branch quan trọng

**B2: Cấu hình Ruleset**

- **Ruleset Name**: Nhập tên rule (ví dụ: "Critical Branches Protection")
- **Enforcement Status**: Chọn **Active** (để rule có hiệu lực ngay)
- **Description**: Có thể thêm mô tả rule này làm gì

![image.png](images/image.png)

**B3: Chọn Target Branches**

1. **Target branches** → **Add target** → **Include by pattern**

![image.png](images/image%201.png)

2. Nhập pattern các branch muốn bảo vệ:
   - `develop` → match chính xác branch develop
   - `release/*` → match release/v1.0, release/hotfix
   - `release/**` → match release/v1.0/patch hoặc nested paths
   - `main` → match branch main/master

![image.png](images/image%202.png)

**B4: Cấu hình Protection Rules**

Các settings quan trọng cần bật:

1. **✅ Require signed commits** - Bắt buộc commit có DCO signature
2. **✅ Require a pull request before merging** - Không được push trực tiếp
3. **Required approvals**: 1-2 người (tùy team size)
4. **✅ Dismiss stale reviews** - Reset approval khi có commit mới
5. **✅ Require conversation resolution** - Phải resolve hết comments

**Lưu ý**: Số required approvals tùy thuộc team:

- Team nhỏ (2-3 người): 1 approval
- Team lớn (5+ người): 2 approvals

![image.png](images/image%203.png)

![image.png](images/image%204.png)

![image.png](images/image%205.png)

→ Save changes, nếu thấy như này thì thành công

![image.png](images/image%206.png)

B5: Tại repo đã setup, tạo `.github/CODEOWNERS`, nơi này sẽ chứa các user hoặc group có quyền thao tác review code và approve pull-request merge code vào target branch

**Cách hoạt động:**

- File này định nghĩa ai có quyền review/approve code cho từng thư mục
- Khi có PR, GitHub sẽ tự động request review từ CODEOWNERS

**Ví dụ cho develop branch:**

```tsx
# Workflows chỉ DevOps team được review
.github/workflows/* @vtnghidevops @devops-teams

# Frontend code cho frontend team
frontend/* @frontend-team

# Mọi thứ khác cần approval từ lead
* @vtnghidevops
```

**Format:** `<đường_dẫn> @<username hoặc @team>`

**Kết quả:**

- Khi dev tạo PR thay đổi frontend/, GitHub sẽ auto assign @frontend-team
- PR chỉ được merge khi có approval từ người được assign

B6: Khi setup xong CODEOWNERS, ta tiến hành config signed-off

- Tiến hành tạo `.github/workflows/signed-off-check.yml`, paste đoạn này vào

```tsx
name: DCO Sign-off

on:
  pull_request_target:
    branches:
      - main
      - develop
      - staging
      - release/**
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write
jobs:
  check:
    name: Check DCO Signed-off-by
    runs-on: ubuntu-latest
    steps:
      - uses: live627/check-pr-signoff-action@v1
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
```

**Mục đích:**

- Kiểm tra xem có DCO Signed-off trong commit không, nếu không có sẽ skip và chặn merge
- Đây là hàng rào bảo mật thứ nhất
- Với `permissions.pull-requests: write`, cho phép AI Bot của github recommend cách sửa lỗi Signed-off

**Một commit được accept sẽ có dạng:**

![image.png](images/image%207.png)

B7: Với những repo quan trọng như production → Settings của repo đó → Environment → Environment của Production → Tích chọn như bên dưới, với số 2 add username của người có thẩm quyền, để review khi workflow CI chay ở env prod được chắn chắc không có thay đổi ảnh hưởng tới code → Bảo vệ ở mức workflow

![image.png](images/image%208.png)

## 2. Pull Request Workflow

- Sẽ có notification về người có thẩm quyền cho branch đó với quyền được config trong CODEOWNERS
- VIệc của người đó là reviews và comment approve merge request, lúc này các workflow sẽ run CI để tự động hóa quá trình build, push, test ( nếu có cho env đó )

![image.png](images/image%209.png)

![image.png](images/image%2010.png)

→ Sau đó merge code là xong
