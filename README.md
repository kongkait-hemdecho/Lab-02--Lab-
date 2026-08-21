# 🌐 Lab 02: Factory Network (Inter-VLAN, Dynamic DHCP & NAT Overload)

## 📌 Objective
Lab นี้เป็นการจำลองและออกแบบระบบเครือข่ายสำหรับโรงงานผลิต โดยมีการแบ่ง VLAN ตามแผนกงาน (Office, Production, Warehouse), ตั้งค่า Inter-VLAN Routing (Sub-Interfaces), แจก IP อัตโนมัติผ่าน DHCP Server และทำ NAT Overload (PAT) เพื่อให้อุปกรณ์ภายในออกสู่อินเทอร์เน็ตไปยัง Server-Cloud (`1.1.1.1`) ได้อย่างถูกต้องและปลอดภัย

---

## 📐 Network Topology & Addressing
<img width="960" height="1040" alt="สกรีนช็อต 2026-08-21 201057" src="https://github.com/user-attachments/assets/94c42b42-804a-45aa-aba3-53206d9a6111" />


### **VLAN & IP Addressing Table**
| Device / Network | VLAN ID | Subnet Network | Default Gateway | IP Range (DHCP) |
| :--- | :--- | :--- | :--- | :--- |
| **Office** | VLAN 10 | `10.10.10.0/24` | `10.10.10.1` | `10.10.10.11` - `.254` |
| **Production** | VLAN 20 | `10.10.20.0/24` | `10.10.20.1` | `10.10.20.11` - `.254` |
| **Warehouse** | VLAN 30 | `10.10.30.0/24` | `10.10.30.1` | `10.10.30.11` - `.254` |
| **WAN Link** | - | `190.1.1.0/30` | `190.1.1.2` (ISP) | Static (`190.1.1.1/30`) |
| **Server-Cloud**| - | `1.1.1.0/24` | `1.1.1.254` (ISP) | IP Server: `1.1.1.1` |

---

## ⚙️ Key Technical Implementations
1. **Switch Trunking & Access Ports:** ตั้งค่า 802.1Q Trunking บนพอร์ตที่ต่อระหว่าง Switch และ Router-HQ
2. **Router-on-a-Stick:** ตั้งค่า Sub-interfaces บน Router-HQ เพื่อทำ Inter-VLAN Routing
3. **DHCP Pools & Exclusions:** ตั้งค่าแจก IP อัตโนมัติแยกตาม VLAN พร้อมเว้นช่วง IP `.1 - .10` ไว้สำหรับ Static
4. **NAT Overload (PAT):** กำหนด `ip nat inside/outside` และผูก ACL เข้ากับพอร์ต WAN เพื่อแปลง Private IP เป็น Public IP ออกเน็ต

---

## ✅ Verification & Test Results
ทดสอบส่ง ICMP Traffic (Ping) จากคอมพิวเตอร์ฝั่ง **Warehouse (VLAN 30)** ข้ามวงเน็ตเวิร์กออกไปยัง **Server-Cloud (`1.1.1.1`)**

<img width="752" height="570" alt="สกรีนช็อต 2026-08-21 201117" src="https://github.com/user-attachments/assets/db70d9d0-6d33-4ae9-b58d-5bcb6e157f89" />

* **Status:** Success (100% Success Rate, Loss = 0%)
