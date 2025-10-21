# 🧱 ERPNext Multi‑Environment (Dev / Stg / Prod) Setup

This repository provides a **multi‑environment ERPNext deployment** using Docker Compose, with separate **Development**, **Staging**, and **Production** environments.  
It also includes shared **MariaDB** and **Traefik (No SSL)** services.

> This configuration is based on the ["Single‑server example"](https://github.com/frappe/frappe_docker/blob/main/docs/single-server-example.md) from the official Frappe Docker documentation.

---

## 🚀 Starting the Services

Use the following commands to start all services using the YAML files under main folder:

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

## 🏗️ Site Creation

After all services are up, create a new ERPNext site for each environment:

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

## 🌐 Access URLs

| Environment | Site URL                      | Project Name   | Description         |
|--------------|------------------------------|----------------|---------------------|
| Development  | http://dev.127.0.0.1.sslip.io | `erpnext-dev`  | Local dev instance  |
| Staging      | http://stg.127.0.0.1.sslip.io | `erpnext-stg`  | Test / QA instance  |
| Production   | http://erpnext.127.0.0.1.sslip.io | `erpnext-prod` | Live instance       |

---

## 🔍 Useful Commands

```bash
# View logs
docker compose -p erpnext-dev logs -f backend

# Restart services
docker compose -p erpnext-dev restart

# Check system status
docker ps --format "table {{.Names}}	{{.Status}}	{{.Ports}}"
```

---

## 🧰 Notes

- `changeit` passwords are placeholders — use strong passwords in production.
- `sslip.io` resolves local IPs as domains — no extra DNS setup needed.

---

💡 **Tip:**  
Recommended start order: `traefik` → `mariadb` → `erpnext-dev` → `erpnext-stg` → `erpnext-prod`.

---

> Authored by **Ufuk Karamallı**  
> ERPNext Multi‑Bench Deployment — v1.0