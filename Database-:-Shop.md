Table : **Shop** (ข้อมูลร้านค้า)

| ชนิด | ชื่อคอลัมน์ | ประเภท | ค่าเริ่มต้น | รายละเอียด |
|:-:|-|-|-|-|
| **PK,FK** | [**company**](./Database-:-Company) | nvarchar(4) | '0001' | รหัสบริษัทที่ใช้งานระบบอยู่ |
| **PK** | **id** | nvarchar(8) | | รหัสร้าน |
| | name | nvarchar(50) | | ชื่อร้าน |
| | levelOrder | nvarchar(4) | '0' | ลำดับความสำคัญ |
| | active | bit | 1 | ใช้งานระบบได้ (1=ใช้ได้) |
| | addDate | smalldatetime | GETDATE() | วันที่เพิ่มข้อมูลเข้าระบบ  |
| | addBy | nvarchar(10) |  | รหัสสมาชิกที่ทำการเพิ่มข้อมูล |
| | updateDate | smalldatetime |  | วันที่แก้ไขข้อมูลล่าสุด |
| | updateBy | nvarchar(10) |  | รหัสสมาชิกที่ทำการแก้ไขข้อมูล |
----

ข้อมูลที่เกี่ยวข้อง
----
* [Company](./Database-:-Company)