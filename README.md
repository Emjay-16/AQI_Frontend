# 🌬️ AQI Project - RMUTI

โปรเจกต์สำหรับตรวจวัดคุณภาพอากาศ จากเซนเซอร์ฝุ่นและ CO2 โดยใช้ LILYGO T-A7670E 4G
มีการวัดค่าจากเซนเซอร์ SCD41 และ SPS30 แล้วส่งข้อมูลผ่าน 4G

## 📦 โครงสร้างโปรเจกต์
- `Hardware/` - โค้ดฝั่ง LILYGO T-A7670E 4G และ เซนเซอร์ สำหรับเชื่อมต่อเซนเซอร์ และการส่งข้อมูลผ่าน 4G
- `Frontend/` - เว็บแดชบอร์ดจะใช้ Next.js สำหรับแสดงข้อมูล
- `Backend/` - FastAPI API สำหรับรับข้อมูลจาก ESP32

### 🔧 อุปกรณ์ที่ใช้
- LILYGO T-A7670E 4G
- เซนเซอร์ SCD4x (CO2, Temp, Humidity)
- เซนเซอร์ SPS30 (PM1.0, PM2.5, PM4, PM10)

#### 🔧 ซอฟแวร์ที่ใช้
- InfluxDB และ PostgreSQL


#### 🚀 ฟีเจอร์
- แสดงข้อมูลแบบ real-time ผ่านแดชบอร์ด
- สมาชิกสามารถล็อกอินเพื่อดูข้อมูลย้อนหลัง
- ระบบยืนยันอีเมลกันสแปม

# AQI Project

เว็บแอปสำหรับแสดงและจัดการข้อมูลคุณภาพอากาศ (Air Quality Index: AQI) มีส่วนติดต่อผู้ใช้ภาษาไทยสำหรับแดชบอร์ด การจัดการโหนดและผู้ใช้ รวมถึงหน้าสมัครสมาชิกและเข้าสู่ระบบ

## เทคโนโลยี

ไอคอนเทคโนโลยีหลัก:

[![Next.js, React, TypeScript, ESLint, and Tailwind CSS](https://skillicons.dev/icons?i=nextjs,react,ts,eslint,tailwind&perline=5)](https://skillicons.dev)

- [Next.js 15](https://nextjs.org/) และ [React 19](https://react.dev/) — เว็บแอปและระบบ routing แบบ App Router
- [TypeScript](https://www.typescriptlang.org/) — ภาษาและ type checking
- [ESLint](https://eslint.org/) — ตรวจรูปแบบและปัญหาในโค้ด
- [Tailwind CSS 4](https://tailwindcss.com/) ผ่าน PostCSS — เครื่องมือ CSS ที่ตั้งค่าไว้ในโปรเจกต์; หน้าปัจจุบันใช้ CSS แยกใน `src/styles/` เป็นหลัก

ไลบรารีเพิ่มเติม:

- [Axios](https://axios-http.com/) — เรียก API
- [Lucide React](https://lucide.dev/) — ไอคอน
- [React Hot Toast](https://react-hot-toast.com/) — แจ้งเตือนใน UI
- [Nodemailer](https://nodemailer.com/) — dependency สำหรับส่งอีเมล
