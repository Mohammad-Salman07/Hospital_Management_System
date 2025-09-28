# 🏥 Hospital Management System  

A **web-based Hospital Management System** built using **Java (JDBC, Servlets, JSP)** and **MySQL** to manage **appointments, doctors, and patients** with **role-based access control** for **Admins, Doctors, and Patients**.  

## 💡 Project Overview  
This system facilitates efficient hospital operations by allowing:  
- 👨‍💼 **Admins** → Manage doctors and oversee patient activity  
- 🩺 **Doctors** → View & update patient information  
- 👤 **Patients (Users)** → Book and track appointments  

## 🛠️ Technologies Used  
- ☕ **Java** (Servlets, JSP, JDBC)  
- 🗄️ **MySQL** (Database)  
- 🌐 **Apache Tomcat** (Server)  
- 🎨 **HTML / CSS / Bootstrap** (Frontend UI)  
- 🔌 **JDBC Driver** for MySQL connection  

## 🔐 User Roles & Features  
### 👨‍⚕️ Admin  
- 🔑 Secure login via admin credentials  
- ➕ Add new doctors & provide login credentials  
- ✏️ View, edit, or delete doctor records  
- 📋 View list of registered patients & their appointments  

### 🩺 Doctor  
- 🔑 Login using credentials provided by admin  
- 📅 View list of patients & booked appointments  
- 🔄 Update appointment status (**Approved / Rejected / Completed**)  
- 📝 Edit profile (specialization, contact info, etc.)  

### 👤 Patient / User  
- 📝 Register with personal details  
- 🔑 Login to book doctor appointments  
- 📊 Track appointment status (**Pending / Approved / Completed**)  

## 📁 Project Structure  
Hospital_Management_System/
│── src/
│ ├── db/
│ ├── dao/
│ ├── entity/
│ ├── servlet/
│
│── WebContent/
│ ├── admin/
│ ├── components/
│ ├── doctor/
│ ├── img/
│ ├── login.jsp
│ ├── register.jsp
│ ├── index.jsp
│
│── lib/ # JDBC JAR files
└── README.md
## 📸 Screenshots

![ad-db](https://github.com/user-attachments/assets/d2b3e52a-9d50-48fd-86fb-8103cdf49e0e)
![ad-adoc](https://github.com/user-attachments/assets/0a1868e9-b18e-4dff-be96-9a56e99ac88a)
![user-log](https://github.com/user-attachments/assets/41d418ed-3d3a-4495-9b8b-4c63329eb048)
![user-db](https://github.com/user-attachments/assets/9dc73c55-79f4-4266-b3ae-de2661833914)
![user-chp](https://github.com/user-attachments/assets/7cbab08b-0b68-4604-8620-821093bd10a4)
![Home](https://github.com/user-attachments/assets/a9f4b99f-3a04-4686-a9d4-e57ccead9cf3)
![hom3](https://github.com/user-attachments/assets/e25c2975-3c2a-48c2-b8ec-a4e1a322fa41)
![hom2](https://github.com/user-attachments/assets/05e38d81-6415-4e12-b91c-0dc32e4aee69)
![doc-vpr-chp](https://github.com/user-attachments/assets/e1066857-30be-40c1-b346-d04814ced321)
![doc-pt-c](https://github.com/user-attachments/assets/c2f34a2f-8c3d-4a64-94b3-e17550ff8a03)
![doc-pt](https://github.com/user-attachments/assets/fd1828c0-f85e-4dcd-8f2e-ee5eb832a624)
![doc-log](https://github.com/user-attachments/assets/07d173e6-6d5e-438b-9375-34489b89dc8f)
![doc-db](https://github.com/user-attachments/assets/b7a60618-18e2-4ad6-a9f2-35be80a15420)
![book-apntmnt](https://github.com/user-attachments/assets/10f5ab50-211d-4605-82a1-01c9fd30d787)
![apnt-list](https://github.com/user-attachments/assets/8dfd6553-f1c9-4f13-aa49-c3665d1b1054)
![ad-vdoc](https://github.com/user-attachments/assets/a9426381-c964-47e1-87bc-4291242910b4)
![ad-pt](https://github.com/user-attachments/assets/755fd502-fa5d-4318-aeca-39116540a587)
![ad-log](https://github.com/user-attachments/assets/6d3bed17-76ac-4319-bf55-dd1dd2dd0d88)
![ad-edoc](https://github.com/user-attachments/assets/c136bb0e-eca9-4558-8346-e0ec4eb5354d)
## ✍️ Author
Mohammad Salman
Email-salmanarman432@gmail.com LinkedIn-https://www.linkedin.com/in/mohammad-salman07/

📃 License
This project is open-source and free to use for learning and educational purposes.

