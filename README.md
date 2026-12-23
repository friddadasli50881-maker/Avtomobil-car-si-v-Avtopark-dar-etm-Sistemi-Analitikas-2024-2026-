# 🚗 Avtomobil İcarəsi və Avtopark İdarəetmə Sistemi Analitikası (2024–2026)
### Car Rental Fleet & Revenue Intelligence

**Universitet:** Bakı Biznes Universiteti  
**Fənn:** Verilənlərin strukturu və alqoritmlər  
**Müəllim:** Ramin Kazımov  

---

## 📌 Layihə Haqqında

Bu layihə 2024–2026-cı illəri əhatə edən **11,162 sətirlik** Avtomobil İcarəsi və Avtopark İdarəetmə Sistemi verilənlər bazasını **6 əlaqəli cədvəl** strukturunda modelləşdirərək **Python (`pandas`, `numpy`, `matplotlib`)** və **Power BI** vasitəsilə gəlir, satış kanalları, müştəri seqmentasiyası və avtopark əməliyyat analitikasına çevirir.

> *Qeyd: Analiz akademik və portfolio məqsədilə real bazar qanunauyğunluqları əsasında yaradılmış simulyasiya verilənlər toplusuna əsaslanır.*

---

## 📂 Layihənin Qovluq Strukturu

```text
car-rental-fleet-analytics/
├── README.md
├── car_rental_fleet_analytics.ipynb
├── assets/
│   ├── dashboard_page1_revenue_seasonality.png
│   ├── dashboard_page2_customers_channels.png
│   └── dashboard_page3_fleet_operations.png
├── docs/
│   ├── car_rental_fleet_analytics_report.pdf
│   └── defense_script_and_linkedin.md
├── data/
│   ├── car_rental_fleet_dataset_2024_2026.xlsx
│   ├── fact_rentals.csv
│   ├── fact_add_ons.csv
│   ├── dim_vehicles.csv
│   ├── dim_customers.csv
│   ├── dim_channels.csv
│   ├── dim_date.csv
│   └── executive_summary.csv
└── powerbi/
    ├── car_rental_fleet_dashboard.pbix        # Öz Power BI faylınızı buraya yerləşdirin
    ├── executive_mobility_powerbi_theme.json
    └── dax_measures.txt
```

---

## 🗄️ Verilənlər Bazasının Strukturu (6 Əlaqəli Cədvəl)

| Cədvəl Adı | Tip | Sətir Sayı | Təsviri |
| :--- | :--- | :---: | :--- |
| **`Fact_Rentals`** | Əməliyyat | 5,200 | İcarə müqavilələri, gün sayı, yürüş (km), tarif, endirim, komissiya, status və reytinq |
| **`Fact_AddOns`** | Əməliyyat | 3,200 | Tam sığorta (KASKO), əlavə sürücü, uşaq oturacağı, GPS, Wi-Fi və transfer xidmətləri |
| **`Dim_Vehicles`** | Kataloq | 60 | Marka, model, dövlət qeydiyyat nişanı, kateqoriya, yanacaq növü (*Benzin/Hibrid/Elektrik*) |
| **`Dim_Customers`** | Kataloq | 1,600 | Müştəri ölkəsi, loyallıq səviyyəsi (*Bronze–Platinum*), yaş qrupu və seqment (*İstirahət / Korporativ*) |
| **`Dim_Channels`** | Kataloq | 6 | Satış kanalları (*DiscoverCars, Vebsayt, Mobil Tətbiq* və s.) və komissiya dərəcələri |
| **`Dim_Date`** | Kataloq | 1,096 | 2024–2026 təqvim günləri, il, rüb, ay, həftəsonu və mövsüm təsnifatı |

---

## 📊 Əsas Analitik Göstəricilər (KPI İcmalı)

* **💰 Ümumi Gəlir:** **2,221,089.79 AZN** (`2,078,933.91 AZN` icarə [93.6%] + `142,155.88 AZN` əlavə xidmət [6.4%])
* **📈 İllik Artım:** 2024: `667.5K AZN` → 2025: `726.2K AZN` → 2026: `827.4K AZN` (**+24.0%**)
* **🏷️ Orta Günlük Tarif (ADR):** **113.93 AZN** (Yay: `127.76 AZN`, Qış: `95.18 AZN` — **+34.2%**)
* **🛣️ Əməliyyat Həcmi:** **18,136** tamamlanmış icarə günü | **2,558,883 km** yürüş | `84.4%` tamamlanma, `12.3%` ləğvetmə
* **📅 Mövsümi Dinamika:** İyul (`335,573 AZN`) və Avqust (`346,941 AZN`) ayları illik icarə gəlirinin **32.8%-ni** formalaşdırır
* **🌐 Satış Kanalları:** **DiscoverCars** həcm lideridir (`29.2%`, komissiya: `97,254 AZN`). **Vebsayt + Mobil Tətbiq** (`36.0%`) **0%** komissiyada ən yüksək xalis marja gətirir (ümumi komissiya: `131,603.44 AZN`)
* **⚡ Yaşıl Avtopark:** **Hibrid** (`44.1%`) + **Elektrik** (`4.4%`) = **48.4%**
* **⭐ Orta Müştəri Reytinqi:** **4.37 / 5.00**

---

## 🖥️ Dashboard Vizualları (3 Səhifə)

### Səhifə 1 — Ümumi Gəlir və Mövsümülük
![Ümumi Gəlir və Mövsümülük](assets/dashboard_page1_revenue_seasonality.png)

### Səhifə 2 — Müştəri Profili və Satış Kanalları
![Müştəri Profili və Satış Kanalları](assets/dashboard_page2_customers_channels.png)

### Səhifə 3 — Avtopark Əməliyyatları və Xidmət Keyfiyyəti
![Avtopark Əməliyyatları və Xidmət Keyfiyyəti](assets/dashboard_page3_fleet_operations.png)

---

## 🚀 Necə İstifadə Etməli?

### 1. Python / Jupyter / Google Colab
```bash
pip install pandas numpy matplotlib openpyxl jupyter
jupyter notebook car_rental_fleet_analytics.ipynb
```
*(Google Colab-da: `car_rental_fleet_analytics.ipynb` faylını yükləyin, sol qovluq panelinə `data/car_rental_fleet_dataset_2024_2026.xlsx` faylını əlavə edin və **Runtime → Run all** seçin.)*

### 2. Power BI Desktop
1. `data/car_rental_fleet_dataset_2024_2026.xlsx` faylındakı 6 cədvəli **Power BI Desktop**-a yükləyin.
2. **Design → Themes → Browse for themes** menyusundan `powerbi/executive_mobility_powerbi_theme.json` temasını seçin.
3. `powerbi/dax_measures.txt` faylındakı 11 DAX düsturunu **New measure** ilə əlavə edin.
4. `assets/` qovluğundakı 3 PNG şəkli (və ya öz qrafiklərinizi) səhifələrə yerləşdirib faylı `powerbi/car_rental_fleet_dashboard.pbix` adı ilə yadda saxlayın.
