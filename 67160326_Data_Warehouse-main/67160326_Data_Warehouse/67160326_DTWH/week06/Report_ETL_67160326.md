# ETL Lab Report

Student ID: 67160326  
Name: นายชัชชนม์ โทสวนจิตร

## 1. Overview
โครงการ ETL นี้มีวัตถุประสงค์เพื่อทำความสะอาด ข้อมูลต้นทาง และโหลดเข้าสู่ Data Warehouse ให้พร้อมใช้งานสำหรับการวิเคราะห์ยอดขาย และตรวจสอบคุณภาพข้อมูลก่อนนำไปใช้ต่อ

## 2. Data Quality Issues Found
- ข้อมูลซ้ำตาม Primary Key:
  - customers.csv ซ้ำ 2 รายการ
  - orders.csv ซ้ำ 3 รายการ
- รูปแบบวันที่ไม่สม่ำเสมอ: order_date มีหลายรูปแบบ เช่น YYYY/MM/DD, DD/MM/YYYY, YYYY-MM-DD, DD-Mon-YYYY
- ข้อความไม่เป็นมาตรฐาน:
  - province มีหลายรูปแบบ เช่น Bangkok, bkk, กรุงเทพ, ชลบุรี
  - status มีทั้งตัวพิมพ์เล็กและใหญ่ เช่น PAID, paid, completed
- ประเภทข้อมูลผิดรูปแบบ: price ใน products.json เป็น String มีเครื่องหมายจุลภาค เช่น "1,200.00"
- ค่าขาดหาย: email และ province ของข้อมูลลูกค้าเป็น Null / NaN
- ข้อมูลที่ผิดกฎธุรกิจ:
  - qty <= 0
  - unit_price <= 0
  - discount_pct > 100
  - order_date = 'not-a-date'

## 3. Data Cleaning and Transformation
- ลบข้อมูลซ้ำโดยใช้ customer_id และ order_id เป็นคีย์หลัก
- แปลงวันที่ทุกรูปแบบให้เป็น YYYY-MM-DD
- Normalized ชื่อจังหวัดให้สอดคล้องตาม Mapping Dictionary
- ปรับ status ให้เป็น lowercase และตัดช่องว่างส่วนเกิน
- เติมค่า default สำหรับข้อมูลที่หายไป:
  - email = unknown@example.com
  - province = Unknown
- ลบเครื่องหมาย comma ใน price แล้วแปลงเป็น float
- กรองข้อมูลผิดเงื่อนไขไปยัง rejects.csv
- คัดเลือกเฉพาะ order ที่มี status เป็น paid หรือ completed เพื่อคำนวณยอดขาย
- คำนวณค่า:
  - gross_amount = qty * unit_price
  - discount_amount = gross_amount * (discount_pct / 100)
  - sales_amount = gross_amount - discount_amount

## 4. Rejected Records
จำนวนข้อมูลที่ reject: 4 รายการ

- O0007: qty = -2 (จำนวนสั่งซื้อติดลบ)
- O0021: discount_pct = 150 (ส่วนลดเกิน 100%)
- O0034: order_date = 'not-a-date' (วันที่ไม่ถูกต้อง)
- O0091: unit_price = -100.0 (ราคาต่อหน่วยติดลบ)

## 5. ETL Validation Result
- Valid transformed rows: 100 รายการ
- Warehouse rows: 100 รายการ
- Duplicate order_id: 0 รายการ
- Source total sales: 192,074.66 บาท
- Warehouse total sales: 192,074.66 บาท
- สถานะ: ข้อมูลใน Warehouse ตรงกับข้อมูลที่ผ่านการ Transform แล้ว และยอดขายรวมสอดคล้องกัน

## 6. Idempotency Test
- fact_sales หลังรันครั้งที่ 1: 100 รายการ
- fact_sales หลังรันครั้งที่ 2: 100 รายการ

ผลลัพธ์แสดงว่า ETL pipeline มีคุณสมบัติ Idempotent เนื่องจากการรันซ้ำด้วยข้อมูลชุดเดิม ไม่สร้างข้อมูลซ้ำหรือเพิ่มยอดขายผิดปกติ จำนวนแถวและยอดขายรวมยังคงเท่าเดิมที่ 100 รายการ และ 192,074.66 บาท
