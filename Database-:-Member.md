[![](https://drive.google.com/uc?export=view&id=0B8LoUjDHDQbIUkhKbDhGUGRMclE)](https://docs.google.com/uc?export=download&id=0B8LoUjDHDQbISFFrLUdlQVR1Tms)
----

Table : **Member** (ข้อมูลผู้ใช้งานในระบบ)

| Key | Column Name | Data Type | Default Value | Description |
|:-:|-|-|-|-|
| **PK** | **id** | nvarchar(10) | | รหัสสมาชิก |
| | firstname | nvarchar(50) | | ชื่อ |
| | lastname | nvarchar(50) | | นามสกุล |
| | nickname | nvarchar(20) | | ชื่อเล่น |
| | birthday | date | | วันเกิด |
| | gender | bit | | เพศ (1=ชาย, 0=หญิง) |
| | photo | bit | 0 | ภาพถ่าย (1=มี) |
| | email | nvarchar(50) | | อีเมล |
| | mobile | nvarchar(32) | | เบอร์โทรศัพท์มือถือ (ถ้ามีมากกว่า 1 ให้คั่นด้วยเครื่องหมาย ,)|
----

ข้อมูลที่เกี่ยวข้อง
----
* MemberType
* MemberMapping
* MemberAddress
