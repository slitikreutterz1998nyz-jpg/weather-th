# WeatherTH 🌤️

เว็บแอพพยากรณ์อากาศภาษาไทย/อังกฤษที่ดึงข้อมูลสภาพอากาศสดจาก [Open-Meteo API](https://open-meteo.com/) (ฟรี ไม่ต้องใช้ API Key) รองรับการอัพโหลดขึ้น GitHub และเปิดใช้งานผ่าน **GitHub Pages** ได้ทันที

## ฟีเจอร์หลัก
- ค้นหาจังหวัดหรือเมืองทั่วโลก (รองรับทั้งภาษาไทยและอังกฤษ) พร้อมระบบแนะนำชื่อเมือง
- ปุ่ม **ตำแหน่งของฉัน** ใช้พิกัด GPS จากเบราว์เซอร์
- เมืองยอดนิยมของไทย และบันทึกรายการโปรดลง `localStorage`
- สลับหน่วยอุณหภูมิ **°C / °F** และภาษา **TH / EN** ได้ทันที
- กราฟพยากรณ์รายชั่วโมง 24 ชม. (สลับดูอุณหภูมิ / โอกาสฝน) ด้วย Chart.js
- พยากรณ์ 7 วัน พร้อมแถบช่วงอุณหภูมิ และคลิกดูรายละเอียดแต่ละวันได้
- แสดงค่า PM2.5 เมื่อเชื่อมต่อ API คุณภาพอากาศได้
- โหมดข้อมูลตัวอย่างสำรองอัตโนมัติหากไม่สามารถเชื่อมต่ออินเทอร์เน็ตได้

## วิธีอัพขึ้น GitHub & เปิด GitHub Pages
1. สร้าง Repository ใหม่บน GitHub (เช่น `weather-th`)
2. อัพโหลดไฟล์ทั้งหมด (`index.html`, `README.md`, `LICENSE`) ขึ้นไปที่ Branch `main`
3. ไปที่ **Settings** → **Pages**
4. ตรงหัวข้อ **Build and deployment** → Source เลือก **Deploy from a branch**
5. เลือก Branch `main` และโฟลเดอร์ `/ (root)` แล้วกด **Save**
6. รอประมาณ 1–2 นาที เว็บจะพร้อมใช้งานที่ `https://<username>.github.io/<repo-name>/`

## โครงสร้างไฟล์
```
weather-app/
├── index.html   # ตัวแอพทั้งหมด (HTML + CSS + JS)
├── README.md    # คู่มือการใช้งานและการ Deploy
└── LICENSE      # MIT License
```

## แหล่งข้อมูล
- Weather Forecast, Geocoding & Air Quality API: [Open-Meteo](https://open-meteo.com/)
