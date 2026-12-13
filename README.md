# OneClickGitops — nguồn sự thật cho mọi thứ chạy TRONG cụm

Hạ tầng (VPC, GKE, ArgoCD) nằm ở repo [OneClickPlatform](https://github.com/sHarleye/OneClickPlatform).
Terraform bên đó cài ArgoCD và tạo một **app gốc** (`root`) trỏ tới thư mục `apps/` của repo này.
Mỗi file `*.yaml` trong `apps/` là một `Application` con; ArgoCD tự sync chúng (app-of-apps).

```text
OneClickGitops/
├── apps/                         # app gốc đọc thư mục này (recurse)
│   ├── sample-app.yaml           # Application -> workloads/sample-app/overlays/dev
│   └── grafana.yaml.disabled     # (tùy chọn) đổi đuôi thành .yaml để bật Grafana
└── workloads/
    └── sample-app/
        ├── base/                 # manifest dùng chung mọi env
        └── overlays/dev/         # khác biệt riêng env dev (replicas, image tag...)
```

## Quy tắc

Không `kubectl apply` tay. Muốn đổi gì trong cụm → sửa file ở đây → PR → merge vào `main` → ArgoCD sync
(mặc định ArgoCD hỏi Git mỗi ~3 phút; `selfHeal` đưa cụm về đúng như Git nếu ai đó sửa tay).

## Thêm một ứng dụng mới

1. Tạo `workloads/<ten-app>/base/` (Deployment, Service, kustomization.yaml) và `overlays/dev/`.
2. Tạo `apps/<ten-app>.yaml` — copy `apps/sample-app.yaml`, đổi `metadata.name`, `spec.source.path`,
   `spec.destination.namespace`.
3. Merge vào `main`. App gốc thấy file mới → tạo Application con → ArgoCD dựng app.

Repo này đang **public** nên ArgoCD đọc được mà không cần credential.
Nếu chuyển sang private: thêm Secret repository cho ArgoCD (xem TODO trong `terraform/argocd.tf` bên Platform).
