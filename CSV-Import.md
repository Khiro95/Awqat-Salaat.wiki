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

