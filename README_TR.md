# 🧱 ERPNext Multi‑Environment (Dev / Stg / Prod) Setup

Bu repo, **Docker Compose** kullanarak 3 farklı ERPNext ortamını (Development, Staging, Production) kurmak için yapılandırılmıştır.  
Ayrıca paylaşılan **MariaDB** ve **Traefik (No SSL)** servisleri de dahil edilmiştir.

> Bu yapılandırma, Frappe Docker projesinin ["Single‑server example"](https://github.com/frappe/frappe_docker/blob/main/docs/single-server-example.md) dokümanından referans alınarak hazırlanmıştır.

---

## 🚀 Servislerin Oluşturulması

Aşağıdaki komutlarla ana dizin altında oluşturulmuş YAML dosyalarını kullanarak servisleri ayağa kaldırın:

```bash
# Traefik (No SSL)
docker compose -p traefik-no-ssl -f traefik-no-ssl.yaml up -d

# Shared MariaDB
docker compose -p mariadb -f mariadb.yaml up -d

# ERPNext Environments
docker compose -p erpnext-dev  -f erpnext-dev-no-ssl.yaml up -d
docker compose -p erpnext-stg  -f erpnext-stg-no-ssl.yaml up -d
docker compose -p erpnext-prod -f erpnext-prod-no-ssl.yaml up -d
```

---

## 🏗️ Site Kurulumları

Servisler ayağa kalktıktan sonra, her ortam için ERPNext site’larını oluşturun:

### **Development**
```bash
docker compose --project-name erpnext-dev exec backend   bench new-site --mariadb-user-host-login-scope=%   --db-root-password changeit   --install-app erpnext   --admin-password changeit   dev.127.0.0.1.sslip.io
```

### **Staging**
```bash
docker compose --project-name erpnext-stg exec backend   bench new-site --mariadb-user-host-login-scope=%   --db-root-password changeit   --install-app erpnext   --admin-password changeit   stg.127.0.0.1.sslip.io
```

### **Production**
```bash
docker compose --project-name erpnext-prod exec backend   bench new-site --mariadb-user-host-login-scope=%   --db-root-password changeit   --install-app erpnext   --admin-password changeit   erpnext.127.0.0.1.sslip.io
```

---

## 🌐 Erişim Adresleri

| Ortam       | Site URL                      | Project Name     | Açıklama             |
|-------------|-------------------------------|------------------|----------------------|
| Development | http://dev.127.0.0.1.sslip.io | `erpnext-dev`    | Geliştirme ortamı    |
| Staging     | http://stg.127.0.0.1.sslip.io | `erpnext-stg`    | Test / QA ortamı     |
| Production  | http://erpnext.127.0.0.1.sslip.io | `erpnext-prod` | Canlı ortam          |

---

## 🔍 Faydalı Komutlar

```bash
# Servis loglarını izleme
docker compose -p erpnext-dev logs -f backend

# Servisleri yeniden başlatma
docker compose -p erpnext-dev restart

# Sistem genel durum kontrolü
docker ps --format "table {{.Names}}	{{.Status}}	{{.Ports}}"
```

---

## 🧰 Notlar

- `changeit` parolaları yalnızca örnektir. Gerçek kullanımda güçlü bir şifre belirleyin.
- `sslip.io` DNS çözümlemesi sayesinde “custom domain” gibi davranır; ek DNS yapılandırması gerekmez.

---

💡 **İpucu:**  
İlk çalıştırmada sıralama önerisi: `traefik` → `mariadb` → `erpnext-dev` → `erpnext-stg` → `erpnext-prod`. Böylece bağımlılıklar sırasıyla kurulmuş olur.

---

> Hazırlayan: **Ufuk Karamallı**  
> ERPNext Multi‑Bench Deployment — v1.0