# Wochentag-Trainer (Weekday Trainer)

A simple web application to practice calculating weekdays using the **Doomsday Algorithm**, created by John Conway.

## How the Algorithm Works

The Doomsday Algorithm is a mental calculation method to determine the day of the week for any date. This implementation uses a simplified version optimized for dates between 2000 and 2099.

### Core Concept

The algorithm is based on the fact that certain "doomsday" dates always fall on the same weekday in any given year:
- 4/4 (April 4th)
- 6/6 (June 6th)
- 8/8 (August 8th)
- 10/10 (October 10th)
- 12/12 (December 12th)
- Last day of February (28th or 29th)

### Formula Used

```
Weekday = (Day + MonthCode + Year + LeapYears + CenturyCode) mod 7
```

### Step-by-Step Calculation

1. **Day (Tag)**: The day of the month (1-31)

2. **Month Code (Monatscode)**: Each month has a fixed code:
   | Month | Code | Month | Code |
   |-------|------|-------|------|
   | Jan   | 0    | Jul   | 6    |
   | Feb   | 3    | Aug   | 2    |
   | Mar   | 3    | Sep   | 5    |
   | Apr   | 6    | Oct   | 0    |
   | May   | 1    | Nov   | 3    |
   | Jun   | 4    | Dec   | 5    |

3. **Year (Jahr)**: The last two digits of the year (e.g., 2024 → 24)

4. **Leap Years (Schaltjahre)**: Number of complete 4-year periods in the year:
   ```
   LeapYears = floor(Year / 4)
   ```
   For 2024: floor(24 / 4) = 6

5. **Century Code (Jh-Code)**: Fixed code for the century:
   - 2000-2099: **6**
   - 1900-1999: **0**
   - 1800-1899: **2**
   - 2100-2199: **4**

6. **Leap Year Correction (Schaltjahr-Korrektur)**: 
   - If the date is in **January or February** of a **leap year**, subtract 1
   - A leap year is divisible by 4 (except century years not divisible by 400)

### Weekday Result Mapping

The final result (0-6) maps to:
| Result | Weekday (English) | Weekday (German) |
|--------|-------------------|------------------|
| 0      | Sunday            | Sonntag          |
| 1      | Monday            | Montag           |
| 2      | Tuesday           | Dienstag         |
| 3      | Wednesday         | Mittwoch         |
| 4      | Thursday          | Donnerstag       |
| 5      | Friday            | Freitag          |
| 6      | Saturday          | Samstag          |

### Example Calculation

**Date: March 15, 2024**

1. Day: 15
2. Month Code (March): 3
3. Year: 24
4. Leap Years: floor(24/4) = 6
5. Century Code (2000s): 6
6. Leap Year Correction: 0 (March is after February)

```
Sum = 15 + 3 + 24 + 6 + 6 = 50
50 mod 7 = 1
Result: Monday (Montag)
```

**Date: January 15, 2024 (Leap Year)**

1. Day: 15
2. Month Code (January): 0
3. Year: 24
4. Leap Years: floor(24/4) = 6
5. Century Code (2000s): 6
6. Leap Year Correction: -1 (January in a leap year)

```
Sum = 15 + 0 + 24 + 6 + 6 - 1 = 50
50 mod 7 = 1
Result: Monday (Montag)
```

## Usage

1. Open `training.html` in a web browser
2. Click "Neues Datum" / "New Date" to generate a random date
3. Calculate the weekday mentally using the algorithm
4. Click "Lösung zeigen" / "Show solution" to see the answer and calculation steps

## Features

- **Multi-language Support**: Switch between German and English
- **Automatic Language Detection**: Detects browser language automatically
- **Persistent Preferences**: Your language choice is saved
- **Educational Display**: Shows all calculation steps for learning

## Browser Language Detection

- If browser language starts with "de" → German
- Otherwise → English
- User can manually override using the language switcher
