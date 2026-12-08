# Yi Medicine Rare Books Digital Resource Library (彝医药珍善本古籍数字资源库)

[English](#english) | [中文说明](#中文说明)

---

<a id="english"></a>
## Overview (English)

A full-stack digital preservation and retrieval platform built for Yi ethnomedicine and traditional Chinese medical rare books. It converts scattered paper manuscripts and scanned images into a searchable, structured digital archive (`V1.0`).

### Key Features

- **Authentication & Role Management**: JWT-based login and route access control.
- **Metadata & Catalog Management**: Multi-category classification, structured metadata CRUD, and statistical summaries.
- **Multi-Field Search & Image Ordering**: Fast multi-criteria filtering, detailed folio inspection, and ordered scan-image upload management.

### Tech Stack

- **Backend**: Java 17, Spring Boot, Spring Data JPA, H2 (embedded) / MySQL 8
- **Frontend**: Vue 3, Vite (`ymed-ui/`)

### Quick Start

```bash
# Backend (H2 embedded mode)
./mvnw spring-boot:run

# Frontend
cd ymed-ui
npm install
npm run dev
```

---

<a id="中文说明"></a>
## 中文说明

**彝医药珍善本古籍数字资源库** 是一套面向民族医药与中医药古籍文献数字化保存、分类编目与检索利用的前后端分离系统（V1.0 交付版）。

- **核心功能**：JWT 用户认证、古籍元数据录入与编辑、分类目录统计、多字段组合检索、详情浏览与古籍图页上传排序管理。
- **技术栈**：Java 17 + Spring Boot + JPA + H2 / MySQL + Vue 3 (`ymed-ui/`)。
