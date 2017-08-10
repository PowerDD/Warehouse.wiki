[![](https://drive.google.com/uc?export=view&id=0B8LoUjDHDQbIUkhKbDhGUGRMclE)](https://docs.google.com/uc?export=download&id=0B8LoUjDHDQbISFFrLUdlQVR1Tms)
----

Table : **Member** (ข้อมูลผู้ใช้งานในระบบ)

| ชนิด | ชื่อคอลัมน์ | ประเภทข้อมูล | ค่าเริ่มต้น | รายละเอียด |
|:-:|-|-|-|-|
| **PK** | **id** | nvarchar(10) | | รหัสสมาชิก |
| | firstname | nvarchar(50) | | ชื่อ |
| | lastname | nvarchar(50) | | นามสกุล |
| | nickname | nvarchar(20) | | ชื่อเล่น |
| | birthday | date | | วันเกิด |
| | gender | bit | | เพศ (1=ชาย, 0=หญิง) |
| | photo | bit | 0 | ภาพถ่าย (1=มี) |
| | email | nvarchar(50) | | อีเมล |
| | mobile | nvarchar(32) | | เบอร์โทรศัพท์มือถือ (ถ้ามีมากกว่า 1 ให้คั่นด้วยเครื่องหมาย ,) |
| | line | nvarchar(50) | | ไอดี Line |
| | facebook | nvarchar(50) | | บัญชี Facebook |
| | gmail | nvarchar(50) | | บัญชี Gmail (Google) |
| | active | bit | 1 | ใช้งานระบบได้ (1=ใช้ได้) |
| | selectedCompany | nvarchar(4) | '0001' | รหัสบริษัทที่ใช้งานระบบอยู่ |
| | selectedShop | nvarchar(10) | '88888888' | รหัสร้านค้าที่ใช้งานระบบอยู่ |
| | selectedMemberType | nvarchar(32) | 'member' | ประเภทสิทธิ์ของสมาชิกที่ใช้งานระบบอยู่ |
| | loginCount | nvarchar(8) | 1 | จำนวนครั้งที่เข้าระบบ |
| | loginDate | datetime |  | วันที่เข้าระบบล่าสุด |
----

ข้อมูลที่เกี่ยวข้อง
----
* MemberType
* MemberMapping
* MemberAddress
