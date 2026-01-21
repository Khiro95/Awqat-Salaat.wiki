This page shows how to import a CSV file into the Awqat Salaat widget.

> [!note]
> Actually, the widget supports importing times from CSV files based on the Gregorian calendar. Hijri-based CSV files may be supported in the future.

## File layout

The most important requirement is having a column for each time individually. Thus, the minimal CSV file structure should look like the following example:

```csv
...,...,...,...,...,...,
06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,
```
|...|...|...|...|...|...|
|---|---|---|---|---|---|
|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|

In the previous example, the 1st column represents _Fajr_ time, the 2nd column represents _Shuruq_ time, the 3rd column represents _Dhuhr_ time, and so on. Although this order is the standard, it's not mandatory. So the columns' order can be random as long as all rows respect the same order.

> [!note]
> It's totally fine if the CSV file has additional columns, even if the widget will not use them.

CSV files usually have a header (the 1st row) to provide a name/label to each column. When present, the widget uses this header to help the user map the columns in the CSV file to their corresponding prayer time. A CSV file with a header looks like the following example:

```csv
Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,
06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,
```
|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|
|...|...|...|...|...|...|
|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|

The data in a CSV file is represented as a row that contains individual values for each column. In the context of prayer times, a row represents a _day_.
The CSV file may contain a column for the date to specify explicitly the day represented by the row. Here is an example of such a case:

```csv
Date,Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,...,
21/01/2026,06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,...,
```
|Date|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|---|
|...|...|...|...|...|...|...|
|21/01/2026|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|...|

> [!note]
> The date column may or may not include the year

Another way to represent the date in a CSV file is to decompose it into multiple parts, where each part has its own column. For instance, the widget supports CSV files with dates split into two columns: a day column and a month column. This case is illustrated in the following example:

```csv
Day,Month,Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,...,...,
21,01,06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,...,...,
```
|Day|Month|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|---|---|
|...|...|...|...|...|...|...|...|
|21|01|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|...|...|

> [!note]
> If the year column is present, it will be ignored.

> [!tip]
> The above CSV examples have a header, which is optional. If a CSV has a similar layout without a header, it will still be valid.

## Steps to import a CSV file into Awqat Salaat

Go to **Service** tab and follow the following steps:

### 1. Select the *CSV File* service
This page shows how to import a CSV file into the Awqat Salaat widget.

> [!note]
> Actually, the widget supports importing times from CSV files based on the Gregorian calendar. Hijri-based CSV files may be supported in the future.

## File layout

The most important requirement is having a column for each time individually. Thus, the minimal CSV file structure should look like the following example:

```csv
...,...,...,...,...,...,
06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,
```
|...|...|...|...|...|...|
|---|---|---|---|---|---|
|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|

In the previous example, the 1st column represents _Fajr_ time, the 2nd column represents _Shuruq_ time, the 3rd column represents _Dhuhr_ time, and so on. Although this order is the standard, it's not mandatory. So the columns' order can be random as long as all rows respect the same order.

> [!note]
> It's totally fine if the CSV file has additional columns, even if the widget will not use them.

CSV files usually have a header (the 1st row) to provide a name/label to each column. When present, the widget uses this header to help the user map the columns in the CSV file to their corresponding prayer time. A CSV file with a header looks like the following example:

```csv
Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,
06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,
```
|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|
|...|...|...|...|...|...|
|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|

The data in a CSV file is represented as a row that contains individual values for each column. In the context of prayer times, a row represents a _day_.
The CSV file may contain a column for the date to specify explicitly the day represented by the row. Here is an example of such a case:

```csv
Date,Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,...,
21/01/2026,06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,...,
```
|Date|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|---|
|...|...|...|...|...|...|...|
|21/01/2026|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|...|

> [!note]
> The date column may or may not include the year

Another way to represent the date in a CSV file is to decompose it into multiple parts, where each part has its own column. For instance, the widget supports CSV files with dates split into two columns: a day column and a month column. This case is illustrated in the following example:

```csv
Day,Month,Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,...,...,
21,01,06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,...,...,
```
|Day|Month|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|---|---|
|...|...|...|...|...|...|...|...|
|21|01|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|...|...|

> [!note]
> If the year column is present, it will be ignored.

> [!tip]
> The above CSV examples have a header, which is optional. If a CSV has a similar layout without a header, it will still be valid.

## Steps to import a CSV file into Awqat Salaat
This page shows how to import a CSV file into the Awqat Salaat widget.

> [!note]
> Actually, the widget supports importing times from CSV files based on the Gregorian calendar. Hijri-based CSV files may be supported in the future.

## File layout

The most important requirement is having a column for each time individually. Thus, the minimal CSV file structure should look like the following example:

```csv
...,...,...,...,...,...,
06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,
```
|...|...|...|...|...|...|
|---|---|---|---|---|---|
|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|

In the previous example, the 1st column represents _Fajr_ time, the 2nd column represents _Shuruq_ time, the 3rd column represents _Dhuhr_ time, and so on. Although this order is the standard, it's not mandatory. So the columns' order can be random as long as all rows respect the same order.

> [!note]
> It's totally fine if the CSV file has additional columns, even if the widget will not use them.

CSV files usually have a header (the 1st row) to provide a name/label to each column. When present, the widget uses this header to help the user map the columns in the CSV file to their corresponding prayer time. A CSV file with a header looks like the following example:

```csv
Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,
06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,
```
|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|
|...|...|...|...|...|...|
|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|

The data in a CSV file is represented as a row that contains individual values for each column. In the context of prayer times, a row represents a _day_.
The CSV file may contain a column for the date to specify explicitly the day represented by the row. Here is an example of such a case:

```csv
Date,Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,...,
21/01/2026,06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,...,
```
|Date|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|---|
|...|...|...|...|...|...|...|
|21/01/2026|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|...|

> [!note]
> The date column may or may not include the year

Another way to represent the date in a CSV file is to decompose it into multiple parts, where each part has its own column. For instance, the widget supports CSV files with dates split into two columns: a day column and a month column. This case is illustrated in the following example:

```csv
Day,Month,Fajr,Shuruq,Dhuhr,Asr,Maghrib,Isha,
...,...,...,...,...,...,...,...,
21,01,06:15,07:45,12:30,15:40,18:10,19:50,
...,...,...,...,...,...,...,...,
```
|Day|Month|Fajr|Shuruq|Dhuhr|Asr|Maghrib|Isha|
|---|---|---|---|---|---|---|---|
|...|...|...|...|...|...|...|...|
|21|01|06:15|07:45|12:30|15:40|18:10|19:50|
|...|...|...|...|...|...|...|...|

> [!note]
> If the year column is present, it will be ignored.

> [!tip]
> The above CSV examples have a header, which is optional. If a CSV has a similar layout without a header, it will still be valid.

## Steps to import a CSV file into Awqat Salaat

Go to the **Service** tab and follow the following steps:

### 1. Select *CSV File* service

<img width="600" height="109" alt="image" src="https://github.com/user-attachments/assets/c2c21f56-fd10-4876-9369-4aaa3a395bfe" />

### 2. Enter the location

Although the location is irrelevant for CSV data, it will be used to show the location in the widget panel.
<img width="600" height="96" alt="image" src="https://github.com/user-attachments/assets/b0925fcc-01a4-4955-8269-9dc47e0f63f9" />

### 3. Set the full path to the CSV file (or use Browse)

<img width="600" height="94" alt="image" src="https://github.com/user-attachments/assets/7f3c6cf4-6dfb-4917-99d1-d6dd2a6e677c" />

### 4. Specify if the header is present

This is required to make sure the first row is processed correctly.

<img width="600" height="93" alt="image" src="https://github.com/user-attachments/assets/e8329d43-7ceb-42c0-adf1-eb6835b30875" />

### 5. Specify if the CSV contains date column(s)

This is optional since the widget can process the rows sequentially in increasing date order.

If used, you also need to specify whether the date is assigned to a single column or if each part of the date has its own column.

<img width="600" height="193" alt="image" src="https://github.com/user-attachments/assets/fd09c43b-1314-434a-bd53-cee6ae03cddc" />

### 6. Specify the time range

Usually, CSV files contain prayer times for the whole year. However, the widget supports the case where only a single month date is present in the CSV file.

<img width="600" height="97" alt="image" src="https://github.com/user-attachments/assets/8e10475f-4f2e-4488-a361-c65e5b907bce" />

### 7. Load the CSV file

At this stage, we need to read the file to figure out its layout. Click on **Load**.

<img width="210" height="67" alt="image" src="https://github.com/user-attachments/assets/a27eb513-ef70-434b-8cba-840b20bd5806" />

### 8. Map each time to its corresponding column in the CSV file

Once the file is loaded, you can start assigning columns to their corresponding times. The screenshot shows the selection of the column that corresponds to _Fajr_ time.

<img width="600" height="383" alt="image" src="https://github.com/user-attachments/assets/6a4b073e-8c26-478e-af5d-0c9dde642735" />

At the end, you should have all the necessary columns assigned.

<img width="695" height="215" alt="image" src="https://github.com/user-attachments/assets/1c3882a2-9a25-4e21-9ff4-6dcee71035e9" />

### 9. Save settings

Once you save the settings, you should see the widget displaying the times obtained from the CSV file.

<img width="212" height="364" alt="image" src="https://github.com/user-attachments/assets/c7f30f12-dd59-4a29-9908-afa653b3db52" />
