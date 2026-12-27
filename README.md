# Bài 4: Tích hợp CI/CD tự động Pull Image từ GHCR

**Học viên:** harry-leon  
**Môn học:** DevOps / Linux System Administration  
**Môi trường thực nghiệm:** GitHub Actions (`ubuntu-latest`), Docker Engine, GitHub Container Registry (`ghcr.io`)  

---

## 1. Bối cảnh thực tế (Real-world Context)

Trong quy trình CI/CD hiện đại, việc tách biệt giai đoạn **Build & Push Image** và giai đoạn **Pull & Deploy/Verify** giúp tối ưu hóa tốc độ triển khai, đảm bảo tính nhất quán (immutability) của artifact và giảm tải cho runner/server đích.  
Thay vì phải biên dịch lại mã nguồn từ đầu mỗi lần kiểm thử hoặc triển khai, hệ thống chỉ cần kéo (pull) container image đã được đóng gói sẵn từ **GitHub Container Registry (GHCR)** về và khởi chạy trong vài giây.

Tuy nhiên, trong thực tế triển khai GitHub Actions, kỹ sư DevOps thường gặp hai lỗi phổ biến:
1. **Lỗi xác thực (`unauthenticated` / `403 Forbidden`):** Quên khai báo khối `permissions` để cấp quyền `packages: read` cho `GITHUB_TOKEN`.
2. **Lỗi định dạng tên Image:** Tên repository trên GitHub có thể chứa chữ viết hoa (ví dụ: `harry-leon/Devops-Ss08-Ex04`), trong khi chuẩn OCI/Docker yêu cầu tên image phải viết thường hoàn toàn (`lowercase`).

---

## 2. Phân tích yêu cầu & Ràng buộc kỹ thuật

| Thành phần | Yêu cầu kỹ thuật |
| :--- | :--- |
| **File Workflow** | `.github/workflows/ci.yml` |
| **Xác thực GHCR** | Sử dụng `secrets.GITHUB_TOKEN` và `github.actor` (không dùng PAT cá nhân) |
| **Phân quyền (Least Privilege)** | Khai báo `permissions: { contents: read, packages: read }` |
| **Chuẩn hóa chuỗi** | Chuyển `${{ github.repository }}` sang chữ thường bằng `tr '[:upper:]' '[:lower:]'` |
| **Thực thi & Kiểm thử** | `docker pull` image từ `ghcr.io` và chạy container ở chế độ nền (`docker run -d`) |
| **Hiệu năng** | Thời gian chạy job ngắn (dưới 20 giây) |

---

## 3. Toàn văn mã nguồn Workflow (`.github/workflows/ci.yml`)

```yaml
name: CI - Pull and Verify Image from GHCR

on:
  push:
    branches:
      - master
      - main
  workflow_dispatch:

permissions:
  contents: read
  packages: read

jobs:
  pull-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Convert repository name to lowercase
        id: repo_lower
        run: |
          REPO_LOWER=$(echo "${{ github.repository }}" | tr '[:upper:]' '[:lower:]')
          echo "repo=${REPO_LOWER}" >> "$GITHUB_OUTPUT"
          echo "Lowercase repository: ${REPO_LOWER}"

      - name: Log in to GitHub Container Registry (GHCR)
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull image from GHCR
        run: |
          IMAGE_NAME="ghcr.io/${{ steps.repo_lower.outputs.repo }}:latest"
          echo "Pulling image: ${IMAGE_NAME}"
          docker pull "${IMAGE_NAME}"

      - name: Run container in detached mode and verify
        run: |
          IMAGE_NAME="ghcr.io/${{ steps.repo_lower.outputs.repo }}:latest"
          CONTAINER_NAME="verify-app"
          docker run -d --name "${CONTAINER_NAME}" -p 8080:80 "${IMAGE_NAME}"
          sleep 2
          docker ps --filter "name=${CONTAINER_NAME}" --format "table {{.ID}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
          docker rm -f "${CONTAINER_NAME}"
```

---

## 4. Giải thích cơ chế hoạt động

1. **`permissions: packages: read`**: Mặc định `GITHUB_TOKEN` có quyền hạn chế tùy theo thiết lập của repo/org. Khai báo tường minh `packages: read` đảm bảo nguyên tắc **Least Privilege** — chỉ cấp đúng quyền đọc package từ GHCR.
2. **`tr '[:upper:]' '[:lower:]'`**: Chuẩn hóa `${{ github.repository }}` (ví dụ `harry-leon/Devops-Ss08-Ex04` -> `harry-leon/devops-ss08-ex04`) trước khi ghép thành `ghcr.io/<owner>/<repo>:latest`.
3. **`docker/login-action@v3`**: Đăng nhập an toàn vào `ghcr.io` bằng `github.actor` và `secrets.GITHUB_TOKEN` do GitHub Actions tự động cấp phát cho mỗi lần chạy.
4. **`docker run -d`**: Khởi chạy container ở chế độ nền (detached), kiểm tra trạng thái bằng `docker ps`, sau đó dọn dẹp container bằng `docker rm -f`.

---

## 5. Kết quả kiểm thử (Verification)

- **Workflow file:** `.github/workflows/ci.yml` hợp lệ cú pháp YAML.
- **Trạng thái Actions:** Xanh (Success), đăng nhập GHCR thành công, pull image thành công và khởi chạy container verify thành công.
- **Thời gian thực thi:** Dưới 20 giây.
