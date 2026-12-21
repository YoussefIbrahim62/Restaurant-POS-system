# Restaurant POS System (Offline Desktop)

An offline, single-user Windows Forms Point of Sale (POS) desktop application built with **C#**, **SunnyUI**, **ADO.NET**, and **SQL Server Express LocalDB**, packaged with an automated **Inno Setup** installer.

## Key Features
- **Order Management:** Dine-in, Takeaway, and Delivery workflows with VAT, service fees, and delivery fees.
- **Customer & Delivery Management:** Phone lookup, multiple addresses, and courier management.
- **Menu & Categories:** Category filtering, barcode/name search, soft delete, and image support.
- **Orders History & Reporting:** Paginated search (`SP_SearchOrdersPaged`), filtering, export, and summary reports.
- **Hardware-Locked Licensing:** Machine hardware ID validation paired with Windows Registry activation.
- **Automated Deployment:** Single-file installer (`Setup.exe`) that handles `SqlLocalDB.msi` and database initialization (`Rest POS DB script.sql`).

## Architecture
- **Presentation Layer:** Windows Forms + SunnyUI controls.
- **Business Logic Layer:** Domain models and validation (`clsCustomer`, etc.).
- **Data Access Layer:** Asynchronous ADO.NET (`using` blocks, stored procedures, DTOs).
- **Database:** SQL Server LocalDB (`(localdb)\MSSQLLocalDB`) with views (`vw_OrdersList`) and stored procedures.

## Performance Snapshot (Verified)
- **Idle Memory:** ~130 MB
- **Peak Memory (under load):** ~250 MB
- **Peak CPU:** ~11%

## Installation (Client Machine)
1. Download the latest `Setup.exe` from **Releases** (https://github.com/YoussefIbrahim62/Restaurant-POS-system/releases).
2. Run the installer (`Next` -> `Next` -> `Install`).
3. Launch the app from the Desktop shortcut and complete initial activation/login.

## Database Backup & Restore
- **Backup (`.bak`):** Run `BackupDB.bat` or use `BACKUP DATABASE [RestaurantPOSDB] TO DISK = ...` into a dedicated folder (e.g., `C:\POS_Backups`).
- **Restore:** Restore the latest `.bak` file via `sqlcmd` or SSMS before resuming operations.

## Preview
<img width="996" height="852" alt="image" src="https://github.com/user-attachments/assets/a368c071-d188-4363-a756-23f420bc4a7e" />
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/acba06c6-ed45-4033-8aac-5e594edc8f08" />
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/6e3adc5a-ae95-418d-8572-abaf381f237f" />
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/20d32fd0-02af-4942-8010-e405c431e09b" />
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/539ee915-1511-4fc9-9339-3d8cae5746c3" />
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/0b9ccf8e-c5bd-4b9c-852e-64d9d84a740c" />




## Demo Video
[video link](https://drive.google.com/file/d/1EnKhfE9xJBPWONyQ31hyBSugalZoV67i/view?usp=drive_link)

## Author
- **Youssef Ibrahim Hassan** —  LinkedIn: (www.linkedin.com/in/youssef-ibrahim-hassan-23b9831ba)
