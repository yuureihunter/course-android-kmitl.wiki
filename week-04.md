## INTENT  
รูปแบบการสื่อสารจาก MainActivity >> SecondActivity ของ App Android  
StartActivity(intent) : เริ่มทำ intent  
finish(); จบการทำงานของ Activity  
intent.putExtra("key", value) : ส่งค่าExtra  
int x = getIntent().getIntExtra("key", value) : รับค่าExtra ที่Intentมาเป็นint valueเป็นค่าที่จะกำหนดเองหากไม่มีค่าส่งมา  

## Serializable  
วิธีการการ copy ข้อมูลแล้วเปลี่ยนรูปแบบข้อมูลให้ส่งได้แล้วนำไปประกอบกลับ  
[number:000] >copy> [number:000] >intent> [number:000]

## Parcelable  
วิธีการการ ส่ง object ข้าม Activity คล้ายกับ Serializable แต่ว่าการส่งข้อมูลจะนำมาแต่ข้อมูลแล้วเอาไปใส่ในอีกที่ที่รอรองรับข้อมูล  
[number:000] >> [000] --> [number:null] >> [number:000]