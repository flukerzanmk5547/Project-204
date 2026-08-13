# System Architecture — Sport Store

> เอกสารสถาปัตยกรรมระบบสำหรับ Portfolio · โปรเจกต์ **Sport Store** (E-commerce ร้านค้าอุปกรณ์กีฬาออนไลน์)

## ภาพรวมระบบ

Full-stack e-commerce แบบแยก **Frontend / Backend API / Database** ปรับใช้งานด้วย **Docker + Nginx บน AWS EC2**
ออกแบบเป็น **Layered Architecture** (Controller → Service → Repository) พร้อมระบบสิทธิ์แบบลำดับชั้น (RBAC 4 ระดับ)
รองรับการชำระเงินจริงผ่าน **PromptPay QR** และยืนยันสลิปอัตโนมัติผ่าน **LINE Messaging API**

## Tech Stack

| ชั้น | เทคโนโลยี |
| --- | --- |
| **Frontend** | Next.js 15 (App Router) · React · TypeScript · Tailwind CSS |
| **Backend** | Fastify · TypeScript · Zod (validation) · Pino (logging) |
| **Database / Auth** | Supabase — PostgreSQL (31 ตาราง) + Supabase Auth |
| **Security** | JWT (Supabase) · Helmet · Rate Limit · CORS |
| **External** | PromptPay (QR Payment) · LINE Messaging API |
| **DevOps** | Docker · Nginx (Reverse Proxy / SSL) · AWS EC2 · GitHub |

## จุดเด่นด้านสถาปัตยกรรม (Architecture Highlights)

- 🧱 **Layered / Modular** — แยกเป็น 20 โมดูล แต่ละโมดูลใช้รูปแบบ `Routes → Controller → Service → Repository` แยกความรับผิดชอบชัดเจน ดูแล/ต่อยอดง่าย
- 🔐 **RBAC แบบลำดับชั้น** — 4 บทบาท `customer (0) → reseller (1) → manager (2) → superadmin (3)` สิทธิ์สูงกว่าครอบคลุมสิทธิ์ต่ำกว่าอัตโนมัติ ผ่าน `requireRole()` guard
- 🛡️ **Security หลายชั้น** — ตรวจ Bearer Token ผ่าน Supabase Auth, validate ทุก request ด้วย Zod, Helmet + Rate Limit + CORS ที่ระดับ API
- 💳 **Payment Integration จริง** — สร้าง PromptPay QR แล้วยืนยันการชำระอัตโนมัติด้วย LINE bot ที่อ่านสลิป/ข้อความธนาคาร
- ☁️ **Containerized Deployment** — Frontend/Backend เป็น Docker container หลัง Nginx reverse proxy บน AWS EC2

## System Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENT["👤 Client Layer"]
        direction LR
        C1["ลูกค้า<br/>Storefront"]
        C2["พนักงาน / ผู้ดูแล<br/>Backoffice"]
    end

    subgraph CLOUD["☁️ AWS EC2 · Docker Compose"]
        NGINX["Nginx<br/>Reverse Proxy · SSL / HTTPS"]

        subgraph FEC["Frontend Container"]
            FE["Next.js 15 · React · TypeScript · Tailwind<br/>: 3000"]
        end

        subgraph BEC["Backend Container — Fastify API : 4000"]
            direction TB
            SEC["Security Middleware<br/>Helmet · Rate Limit · CORS · Zod"]
            RBAC["RBAC Guard<br/>customer → reseller → manager → superadmin"]
            MOD["20 Modules (Layered)<br/>Routes → Controller → Service → Repository"]
            SEC --> RBAC --> MOD
        end
    end

    subgraph DATA["🗄️ Supabase (BaaS)"]
        AUTH["Supabase Auth<br/>Bearer Token"]
        PG[("PostgreSQL<br/>31 ตาราง")]
    end

    subgraph EXT["🔌 External Services"]
        PP["PromptPay<br/>QR Payment"]
        LINE["LINE Messaging API<br/>อ่านสลิป · แจ้งเตือน"]
    end

    C1 -->|HTTPS| NGINX
    C2 -->|HTTPS| NGINX
    NGINX -->|route /| FE
    NGINX -->|route /api/v1| SEC
    FE -->|REST JSON| SEC
    MOD -->|supabase-js| PG
    SEC -. verify token .-> AUTH
    AUTH --- PG
    MOD -. สร้าง QR / ตรวจชำระ .-> PP
    MOD -. notify / อ่านสลิป .-> LINE
```

> รูป PNG: [`diagrams/portfolio-architecture.png`](diagrams/portfolio-architecture.png)

## โมดูลหลัก (Backend — 20 modules)

`auth` · `product` · `category` · `cart` · `order` · `payment` · `address` · `favorite` · `review` · `feedback` · `notification` · `dashboard` · `analytics` · `superadmin` · `banner` · `homepage` · `promotion` · `bundle` · `attribute` · `recommendation`

---

*Sport Store · Full-stack E-commerce · Next.js + Fastify + Supabase · Docker/Nginx บน AWS EC2*
