 پروژه SQLAlchemy

📄 فایل اول: app (5).py — تمرین پایه‌ای CRUD با SQLAlchemy

این فایل یک دفترچه تمرین برای یادگیری عملیات اصلی SQLAlchemy هست. کدهای اجرایی تقریباً همه کامنت شدن و فقط بخش آخر (حذف) فعاله.

کاری که انجام می‌ده:

1. اتصال به دیتابیس StudentData.db با SQLite
2. تعریف مدل Student با سه ستون: id, name, score
3. ایجاد جدول با Base.metadata.create_all()
4. ساخت Session برای ارتباط با دیتابیس
5. بخش‌های کامنت‌شده شامل نمونه‌های آموزشی هستن:
    Create: اضافه کردن ۷ دانش‌آموز با add_all() + commit()
    Read: گرفتن همه رکوردها با query().all()
    Read با شرط: filter_by(id=1), filter(score > 17), like('S%')
    Update: تغییر نام و نمره و commit()
    Delete: حذف رکورد (این بخش فعاله و دانش‌آموز با id=2 رو حذف می‌کنه)

🎯 هدف: آشنایی با Query API و الگوی add → commit → query → filter → delete.



📄 فایل دوم: app1 (1).py — پیاده‌سازی تابعی CRUD

این فایل همون تمرین قبلیه، ولی به شکل حرفه‌ای‌تر با توابع قابل استفاده مجدد.

ساختار:

تابع کار
create_student(name, score) افزودن دانش‌آموز جدید
read_students() نمایش لیست کامل دانش‌آموزان
update_student(id, new_name, new_score) به‌روزرسانی نام/نمره
delete_student(id) حذف بر اساس id

ویژگی‌ها:

· 📌 استفاده از SQLite به‌صورت فایلی (StudentData_Tap.db)
· 📌 پیام‌های فارسی برای کاربر
· 📌 بررسی وجود رکورد قبل از حذف/آپدیت (if student is None)
· 📌 استفاده از حالت main — یعنی کد فقط وقتی فایل مستقیم اجرا بشه اجرا می‌شه (مناسب برای import شدن در جاهای دیگه)
· 📌 sessionLocal.close() در پایان برای آزادسازی منابع

🎯 هدف: تبدیل تمرین‌های پراکنده به یک ماژول تمیز و قابل استفاده.


📄 فایل سوم: app2 (1).py — رابطه یک‌به‌چند (One-to-Many)

این فایل مفهوم رابطه بین جداول رو با relationship نشون می‌ده.

ساختار دیتابیس:

Student (1) ──────< (N) Course
   id                    id
   name                  title
                         unit
                         student_id (ForeignKey)
· Student: هر دانشجو می‌تونه چند تا درس داشته باشه
· Course: هر درس به یک دانشجو تعلق داره
· ForeignKey('students.id') → کلید خارجی
· relationship(...) با back_populates → دسترسی دوطرفه (مثلاً student.courses و course.student)

بخش فعال کد:

student1 = sessionLocal.query(Student).filter_by(id=1).first()
print(f"Student: {student1.name}")
for course in student1.courses:        # ← دسترسی به دروس دانشجو
    print(course.title, '-', course.unit, 'units')

course1 = sessionLocal.query(Course).filter_by(id=1).first()
print("Student:", course1.student.name)  # ← دسترسی به دانشجوی درس
خروجی نمونه:

Student: Sara Zamani
Python - 3 units
Database - 4 units
Course: Python
Student: Sara Zamani
🎯 هدف: یادگیری ERD و چگونگی تعریف و استفاده از relationship در SQLAlchemy.



🗂️ خلاصه کلی پروژه

فایل سطح موضوع
app (5).py مقدماتی تمرین خام CRUD
app1 (1).py متوسط CRUD به‌صورت تابعی و تمیز
app2 (1).py پیشرفته رابطه One-to-Many با ForeignKey

تکنولوژی‌ها:
· Python 3
· SQLAlchemy (Core + ORM)
· SQLite

 نحوه اجرا:

pip install sqlalchemy
python "app1 (1).py"    # یا هر فایل دیگه‌ای
