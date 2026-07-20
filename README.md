# 🌱 Smart Greenhouse Monitoring & Irrigation System

پروژه‌ی کامل با Arduino Uno — از صفر تا آماده برای رزومه و گیت‌هاب

---

## ۱. هدف پروژه

ساخت یک سیستم گلخانه‌ی هوشمند که به‌صورت خودکار:

- دمای محیط را با **LM35** اندازه می‌گیرد
- دما و رطوبت هوا را با **DHT11** اندازه می‌گیرد
- رطوبت خاک را با سنسور **YL-69** اندازه می‌گیرد
- تمام اطلاعات را روی **LCD 16x2** نمایش می‌دهد
- بر اساس رطوبت خاک، **پمپ آبیاری** را از طریق **رله** به‌صورت خودکار روشن/خاموش می‌کند

هدف نهایی: ساخت یک پروژه‌ی Embedded واقعی (نه صرفاً یک تمرین سنسورخوانی) که منطق کنترلی، مستندسازی و کیفیت کد آن در حد ارائه در رزومه و گیت‌هاب باشد.

---

## ۲. لیست قطعات

| قطعه | تعداد | توضیح |
|---|---|---|
| Arduino Uno | ۱ | برد اصلی پردازش |
| LM35 | ۱ | سنسور دمای آنالوگ |
| DHT11 | ۱ | سنسور دما و رطوبت هوا |
| YL-69 + ماژول مقایسه‌گر | ۱ | سنسور رطوبت خاک (خروجی آنالوگ) |
| ماژول رله ۵ ولت تک‌کاناله | ۱ | کلید کنترل پمپ |
| پمپ آب DC ۵ ولت (۲ سیمه) | ۱ | آبیاری |
| LCD 1602 (بدون I2C، ۱۶ پایه) | ۱ | نمایش اطلاعات |
| پتانسیومتر ۱۰ کیلو‌اهم | ۱ | تنظیم کنتراست LCD |
| مقاومت ۲۲۰ اهم | ۱ | محافظت LED پس‌زمینه LCD |
| منبع تغذیه خارجی ۵ ولت | ۱ | تغذیه‌ی مستقل پمپ (توصیه‌شده) |
| برد بورد + سیم جامپر | - | اتصالات |

> ⚠️ **نکته مهم:** پمپ را مستقیم از پین ۵ ولت آردوینو تغذیه نکن. جریان پمپ می‌تواند از ظرفیت رگولاتور آردوینو بیشتر باشد. بهتر است پمپ از یک منبع ۵ ولت خارجی (یا باتری) تغذیه شود و فقط از طریق رله سوییچ شود. GND منبع خارجی باید به GND آردوینو مشترک (Common Ground) باشد.

---

## ۳. معماری سیستم

```
        ┌─────────────┐
        │   LM35      │──A0──┐
        └─────────────┘      │
        ┌─────────────┐      │
        │   DHT11     │──D7──┤
        └─────────────┘      │      ┌──────────────┐      ┌─────────┐
        ┌─────────────┐      ├─────▶│  Arduino Uno │─────▶│  LCD1602 │
        │   YL-69     │──A1──┤      │  (پردازش و    │      └─────────┘
        └─────────────┘      │      │  منطق کنترل)  │
                              │      └──────┬───────┘
                              │             │D8
                              │             ▼
                              │      ┌──────────────┐      ┌─────────┐
                              └─────▶│  Relay Module│─────▶│  Pump    │
                                     └──────────────┘      └─────────┘
```

جریان کار:
1. سنسورها خوانده می‌شوند
2. مقادیر روی LCD نمایش داده می‌شوند
3. الگوریتم هیسترزیس تصمیم می‌گیرد پمپ روشن/خاموش شود یا خیر
4. رله بر اساس تصمیم، پمپ را کنترل می‌کند

**📷 عکس ۱ — نمای کلی کل پروژه**

![نمای کلی پروژه](./images/01-overview.jpg)

*نمای کلی از کل سیستم: آردوینو و مدار روی برد بورد (سمت چپ)، LCD در حال نمایش داده‌ی زنده، ماژول رله روی جعبه‌ی مقوایی، سطل آب حاوی پمپ غوطه‌ور، و گلدان گیاه واقعی با سنسور YL-69 نصب‌شده در خاک (سمت راست). این عکس تمام اجزای پروژه به‌جز لپ‌تاپ را در یک قاب نشان می‌دهد.*

> 📌 با توجه به تعداد زیاد سیم‌ها روی برد بورد، دنبال‌کردن مسیر هر سیم فقط از روی این عکس ممکن است دشوار باشد. برای مرجع دقیق و قابل‌اعتماد اتصالات، به **جدول کامل اتصالات در بخش ۴** مراجعه کنید؛ این عکس بیشتر برای نمایش کلیت و مقیاس واقعی پروژه است، نه برای ردیابی سیم‌به‌سیم.

---

## ۴. جدول کامل اتصالات

### ۴.۱ LCD 1602 (مدل بدون I2C)

| پایه LCD | اتصال به |
|---|---|
| VSS | GND |
| VDD | 5V |
| V0 | پایه وسط پتانسیومتر |
| RS | D12 |
| RW | GND |
| E | D11 |
| D0–D3 | استفاده نمی‌شود (Mode 4-bit) |
| D4 | D5 |
| D5 | D4 |
| D6 | D3 |
| D7 | D6 |
| A (Anode) | 5V (از طریق مقاومت ۲۲۰ اهم) |
| K (Cathode) | GND |

پتانسیومتر: دو پایه‌ی کناری به ۵V و GND، پایه‌ی وسط به V0.

### ۴.۲ LM35

| پایه | اتصال |
|---|---|
| VCC | 5V |
| GND | GND |
| OUT | A0 |

### ۴.۳ DHT11

| پایه | اتصال |
|---|---|
| VCC | 5V |
| GND | GND |
| DATA | D7 |

### ۴.۴ YL-69 + ماژول مقایسه‌گر

| پایه | اتصال |
|---|---|
| VCC | 5V |
| GND | GND |
| AO (آنالوگ) | A1 |

### ۴.۵ ماژول رله

| پایه | اتصال |
|---|---|
| VCC | 5V |
| GND | GND |
| IN | D8 |
| COM | سیم مثبت خط پمپ |
| NO | مثبت منبع تغذیه خارجی ۵V |

### ۴.۶ پمپ (۲ سیمه، قرمز/مشکی)

| سیم | اتصال |
|---|---|
| قرمز (+) | از طریق رله (به NO رله) |
| مشکی (−) | GND مشترک با منبع تغذیه خارجی و آردوینو |

**📷 عکس ۲ — نمای نزدیک از سیم‌کشی LCD و سنسورها**
`![سیم‌کشی نزدیک](./images/02-wiring-closeup.jpg)`
*(یک عکس نزدیک از سیم‌های وصل‌شده به LCD، LM35، DHT11 و YL-69 بگذار تا اتصالات جدول بالا قابل تطبیق با عکس واقعی باشد.)*

### خلاصه پین‌های آردوینو مصرف‌شده

| پین آردوینو | مصرف |
|---|---|
| A0 | LM35 |
| A1 | YL-69 |
| D3 | LCD D6 |
| D4 | LCD D5 |
| D5 | LCD D4 |
| D6 | LCD D7 |
| D7 | DHT11 |
| D8 | رله (پمپ) |
| D11 | LCD Enable |
| D12 | LCD RS |

---

## ۵. منطق کنترل آبیاری (هیسترزیس)

برای جلوگیری از روشن/خاموش شدن مکرر پمپ (Chattering)، از دو آستانه جدا استفاده می‌شود:

- اگر رطوبت خاک **کمتر از ۳۵٪** شود → پمپ روشن می‌شود
- پمپ روشن می‌ماند تا رطوبت خاک به **۵۵٪ یا بیشتر** برسد
- سپس پمپ خاموش می‌شود

این یعنی سیستم فقط با یک آستانه‌ی ساده کار نمی‌کند، بلکه یک بازه (Dead-band) دارد که از نوسان مداوم رله جلوگیری می‌کند — دقیقاً مثل ترموستات‌های واقعی.

---

## ۶. کد کامل Arduino

```cpp
/*
  Smart Greenhouse Monitoring & Irrigation System
  ------------------------------------------------
  Sensors : LM35 (temperature), DHT11 (temp/humidity), YL-69 (soil moisture)
  Output  : LCD 1602 (parallel mode), Relay + Water Pump
  Author  : [Your Name]
  Board   : Arduino Uno
*/

#include <LiquidCrystal.h>
#include <DHT.h>

// ---------- Pin Definitions ----------
const int LM35_PIN   = A0;
const int SOIL_PIN   = A1;
const int DHT_PIN    = 7;
const int RELAY_PIN  = 8;

#define DHTTYPE DHT11
DHT dht(DHT_PIN, DHTTYPE);

// LCD(rs, en, d4, d5, d6, d7) -> using Arduino pins wired to LCD D4..D7
LiquidCrystal lcd(12, 11, 5, 4, 3, 6);

// ---------- Soil Calibration ----------
// Raw ADC values from a dry sensor in air and a fully wet sensor in water.
// Calibrate these two values for your specific sensor before real use.
const int SOIL_DRY_RAW = 600;   // reading in dry soil / air
const int SOIL_WET_RAW = 280;   // reading in water

// ---------- Irrigation Thresholds (Hysteresis) ----------
const int SOIL_LOW_THRESHOLD  = 35; // turn pump ON below this
const int SOIL_HIGH_THRESHOLD = 55; // turn pump OFF above this

// ---------- Timing ----------
unsigned long lastSensorRead = 0;
const unsigned long SENSOR_INTERVAL = 2000; // read sensors every 2s

unsigned long lastDisplaySwitch = 0;
const unsigned long DISPLAY_INTERVAL = 3000; // switch LCD screen every 3s
int displayPage = 0;

// ---------- Sensor Values ----------
float lm35Temp   = 0;
float dhtTemp    = 0;
float dhtHum     = 0;
int   soilPercent = 0;
bool  pumpOn     = false;

void setup() {
  Serial.begin(9600);

  lcd.begin(16, 2);
  dht.begin();

  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, LOW); // pump off at start

  lcd.setCursor(0, 0);
  lcd.print("Greenhouse Sys");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
  delay(2000);
  lcd.clear();
}

void loop() {
  unsigned long now = millis();

  if (now - lastSensorRead >= SENSOR_INTERVAL) {
    lastSensorRead = now;
    readLM35();
    readDHT11();
    readSoilMoisture();
    controlPump();
    printToSerial();
  }

  if (now - lastDisplaySwitch >= DISPLAY_INTERVAL) {
    lastDisplaySwitch = now;
    displayPage = (displayPage + 1) % 2;
  }

  updateLCD();
}

// ---------- Sensor Reading Functions ----------

void readLM35() {
  int raw = analogRead(LM35_PIN);
  float voltage = raw * (5.0 / 1023.0);
  lm35Temp = voltage * 100.0; // 10mV per degree C
}

void readDHT11() {
  float h = dht.readHumidity();
  float t = dht.readTemperature();

  if (isnan(h) || isnan(t)) {
    // keep last valid reading if sensor read fails
    return;
  }
  dhtTemp = t;
  dhtHum  = h;
}

void readSoilMoisture() {
  int raw = analogRead(SOIL_PIN);
  // map raw ADC to percentage (0% = dry, 100% = wet)
  int percent = map(raw, SOIL_DRY_RAW, SOIL_WET_RAW, 0, 100);
  percent = constrain(percent, 0, 100);
  soilPercent = percent;
}

// ---------- Control Logic ----------

void controlPump() {
  if (!pumpOn && soilPercent < SOIL_LOW_THRESHOLD) {
    pumpOn = true;
  } else if (pumpOn && soilPercent >= SOIL_HIGH_THRESHOLD) {
    pumpOn = false;
  }
  digitalWrite(RELAY_PIN, pumpOn ? HIGH : LOW);
}

// ---------- Display ----------

void updateLCD() {
  lcd.setCursor(0, 0);
  if (displayPage == 0) {
    lcd.print("T:");
    lcd.print(lm35Temp, 1);
    lcd.print((char)223);
    lcd.print("C H:");
    lcd.print(dhtHum, 0);
    lcd.print("%   ");

    lcd.setCursor(0, 1);
    lcd.print("Soil:");
    lcd.print(soilPercent);
    lcd.print("%      ");
  } else {
    lcd.print("Air T:");
    lcd.print(dhtTemp, 1);
    lcd.print((char)223);
    lcd.print("C    ");

    lcd.setCursor(0, 1);
    lcd.print("Pump: ");
    lcd.print(pumpOn ? "ON " : "OFF");
    lcd.print("      ");
  }
}

// ---------- Debug ----------

void printToSerial() {
  Serial.print("LM35 Temp: ");
  Serial.print(lm35Temp);
  Serial.print(" C | DHT Temp: ");
  Serial.print(dhtTemp);
  Serial.print(" C | Humidity: ");
  Serial.print(dhtHum);
  Serial.print(" % | Soil: ");
  Serial.print(soilPercent);
  Serial.print(" % | Pump: ");
  Serial.println(pumpOn ? "ON" : "OFF");
}
```

### توضیح توابع (خط‌به‌خط به‌صورت خلاصه)

| تابع | وظیفه |
|---|---|
| `readLM35()` | مقدار آنالوگ را به ولتاژ و سپس به دمای سانتی‌گراد تبدیل می‌کند (هر ۱۰mV معادل ۱ درجه است) |
| `readDHT11()` | دما و رطوبت هوا را می‌خواند؛ اگر خواندن ناموفق بود (nan)، مقدار قبلی حفظ می‌شود |
| `readSoilMoisture()` | مقدار خام ADC خاک را با `map()` به درصد رطوبت تبدیل می‌کند |
| `controlPump()` | منطق هیسترزیس؛ پمپ را بر اساس دو آستانه روشن/خاموش می‌کند |
| `updateLCD()` | دو صفحه‌ی نمایشی را به‌نوبت روی LCD نشان می‌دهد (بدون `delay`، بر پایه `millis`) |
| `printToSerial()` | مقادیر را برای دیباگ در Serial Monitor چاپ می‌کند |

نکته‌ی فنی مهم: کد از `millis()` به‌جای `delay()` استفاده می‌کند تا سیستم non-blocking بماند — یعنی همزمان می‌تواند سنسور بخواند، نمایش بدهد و به شرایط واکنش نشان دهد، بدون قفل شدن اجرای برنامه.

---

**📷 عکس ۳ — نمایشگر LCD در حال نمایش داده‌های زنده**

![نمایشگر LCD](./images/03-lcd-display.jpg)

*در این تست، LCD مقادیر `T:30.3°C H:0% Soil:46%` را نشان می‌دهد.*

> ⚠️ **نکته‌ی فنی درباره‌ی این عکس:** مقدار `H:0%` طبیعی نیست و احتمالاً نشان‌دهنده‌ی یک مشکل در خواندن DHT11 است، نه اینکه رطوبت هوا واقعاً صفر باشد. علت محتمل: در تابع `readDHT11()` وقتی خواندن سنسور fail شود (`isnan`)، مقدار قبلی حفظ می‌شود — اما چون مقدار اولیه‌ی `dhtHum` در ابتدای برنامه `0` تعریف شده، اگر همان اولین خواندن‌ها fail شوند، مقدار `0%` روی صفحه می‌ماند. علل رایج: سیم DATA شل است، فاصله‌ی خواندن کمتر از حداقل زمان بین دو نمونه‌گیری DHT11 (حدود ۱ ثانیه) رعایت نشده، یا مقاومت پول‌آپ داخلی ماژول ایراد دارد. برای رفع: اتصال DATA را چک کن و از طریق Serial Monitor مقدار `dht.readHumidity()` را جدا از بقیه‌ی کد تست کن.

## ۷. نحوه تست

1. **تست جداگانه هر سنسور** قبل از اتصال کامل:
   - LM35 را تنها وصل کن و مقدار `analogRead(A0)` را در Serial Monitor چک کن.
   - DHT11 را با یک اسکچ نمونه از کتابخانه تست کن.
   - YL-69 را در هوا و سپس در آب فرو کن و دو مقدار خام را یادداشت کن (برای کالیبراسیون `SOIL_DRY_RAW` و `SOIL_WET_RAW`).
2. **تست LCD** به‌تنهایی با پتانسیومتر تا کنتراست را تنظیم کنی.
3. **تست رله** با یک LED به‌جای پمپ، تا از درست‌کار‌کردن منطق کنترل مطمئن شوی.
4. **تست یکپارچه‌ی نهایی** با پمپ واقعی در آخرین مرحله.

### ۷.۱ نتایج تست عملی و نکات کالیبراسیون

سیستم در دو مرحله با پمپ واقعی تست شد:

- **تست اول:** عملکرد کاملاً مطابق انتظار بود؛ به‌محض رسیدن رطوبت خاک به آستانه‌ی بالا (`SOIL_HIGH_THRESHOLD`)، پمپ بلافاصله خاموش شد.
🎥 ویدیوی تست اول: [`videos/test-01.mp4`](./videos/test-01.mp4)

- **تست دوم:** پمپ در نهایت به‌درستی خاموش شد، اما با کمی **overshoot** — یعنی سطح آب در خاک تا حدود نیمه‌ی بدنه‌ی سنسور YL-69 بالا آمد پیش از توقف پمپ.
🎥 ویدیوی تست دوم: [`videos/test-02.mp4`](./videos/test-02.mp4)


**علت فنی:** بین لحظه‌ای که خاک اطراف نوک سنسور به رطوبت هدف می‌رسد تا لحظه‌ای که رطوبت به‌طور یکنواخت در کل عمق سنسور پخش شود، یک تأخیر فیزیکی وجود دارد (نفوذ آب در خاک زمان می‌برد). چون کد هر ۲ ثانیه یک‌بار سنسور را می‌خواند و بلافاصله بر اساس همان مقدار لحظه‌ای تصمیم می‌گیرد، ممکن است در فاصله‌ی بین دو خواندن، آب کمی بیشتر از حد لازم بالا بیاید — مخصوصاً اگر فشار آب پمپ نسبتاً بالا باشد.

این رفتار یک باگ نرم‌افزاری نیست، بلکه یک **محدودیت طبیعی سیستم‌های کنترل با فیدبک تأخیردار (delayed-feedback control)** است؛ نمونه‌ی مشابهش را در ترموستات‌ها و سیستم‌های کنترل دما هم می‌بینیم. با این حال چند راه برای کم‌کردن این overshoot وجود دارد:

- **کاهش `SOIL_HIGH_THRESHOLD`** (مثلاً از ۵۵٪ به ۵۰٪) تا پمپ کمی زودتر خاموش شود و فرصت کافی برای پخش‌شدن رطوبت باقی بماند.
- **افزودن یک وقفه‌ی کوتاه (settling time)** بعد از خاموش‌شدن پمپ، پیش از خواندن مجدد سنسور، تا مقدار خوانده‌شده واقعی‌تر باشد.
- **کاهش فاصله‌ی زمانی خواندن سنسور** در نزدیکی آستانه (مثلاً از ۲ ثانیه به ۱ ثانیه) برای واکنش سریع‌تر.

این مشاهده در نسخه‌ی فعلی کد اصلاح نشده تا رفتار واقعی سیستم مستند بماند، اما به‌عنوان یک بهبود در بخش «پیشنهاد توسعه پروژه» ذکر شده است.

**📷 عکس ۴ — تست عملی پمپ و آبیاری خاک**
`![تست پمپ](./images/04-pump-test.jpg)`
*(یک فریم از ویدیوی تست دوم که سطح آب در خاک و سنسور YL-69 داخل آن دیده می‌شود؛ می‌تواند مستقیماً مکمل توضیح overshoot بالا باشد.)*

---

## ۸. عیب‌یابی رایج

| مشکل | علت احتمالی | راه‌حل |
|---|---|---|
| LCD چیزی نشان نمی‌دهد | کنتراست تنظیم نیست | پتانسیومتر را بچرخان |
| LCD کاراکترهای عجیب نشان می‌دهد | اتصال اشتباه D4-D7 یا RS/E | جدول اتصالات را دوباره چک کن |
| DHT11 مقدار nan می‌دهد | سیم DATA شل است یا تأخیر کم بین خواندن‌ها | فاصله خواندن حداقل ۲ ثانیه باشد |
| پمپ روشن نمی‌شود ولی LED رله روشن است | تغذیه پمپ قطع یا اتصال NO/COM اشتباه | ولتاژ روی ترمینال رله را مولتی‌متر بزن |
| رطوبت خاک همیشه ۰٪ یا ۱۰۰٪ نشان می‌دهد | مقادیر کالیبراسیون اشتباه‌اند | `SOIL_DRY_RAW`/`SOIL_WET_RAW` را با مقدار واقعی سنسورت جایگزین کن |

---

## ۹. README.md پیشنهادی برای گیت‌هاب

```markdown
# Smart Greenhouse Monitoring & Irrigation System

An automated greenhouse monitoring and irrigation system built with Arduino Uno.
The system reads ambient temperature (LM35), air temperature/humidity (DHT11),
and soil moisture (YL-69), displays live data on an LCD, and automatically
controls a water pump via a relay using a hysteresis-based control algorithm.

## Features
- Real-time environmental monitoring (temperature, humidity, soil moisture)
- Automatic irrigation with hysteresis control to prevent relay chattering
- Non-blocking sensor reading and display update (millis-based)
- LCD dashboard with rotating info screens

## Hardware
- Arduino Uno
- LM35 temperature sensor
- DHT11 temperature/humidity sensor
- YL-69 soil moisture sensor
- 5V single-channel relay module
- DC water pump (5V)
- 16x2 LCD (parallel interface)

## Wiring
See `wiring.md` (or the wiring table in the project documentation) for full pin mapping.

## How it works
1. Sensors are read every 2 seconds.
2. Data is displayed on the LCD, alternating between two info screens.
3. If soil moisture drops below 35%, the pump turns on.
4. The pump stays on until soil moisture reaches 55%, then turns off.

## Getting Started
1. Wire the components according to the wiring table.
2. Install the `DHT sensor library` (by Adafruit) and `LiquidCrystal` library.
3. Upload `smart_greenhouse.ino` to your Arduino Uno.
4. Open Serial Monitor at 9600 baud to view live sensor data.

## Future Improvements
- Add I2C LCD support to reduce wiring
- Log data to an SD card or send to a cloud dashboard
- Add a soil moisture threshold configuration via buttons
- Migrate control logic to STM32 for a lower-power, more professional build
```

---

## ۱۰. متن پیشنهادی برای رزومه

**Smart Greenhouse Monitoring & Irrigation System** — *Personal Embedded Systems Project*

طراحی و پیاده‌سازی یک سیستم پایش و آبیاری خودکار گلخانه با Arduino Uno؛ شامل خواندن هم‌زمان سه سنسور (دما، دما/رطوبت هوا، رطوبت خاک)، نمایش داده روی LCD، و کنترل پمپ آب از طریق رله با الگوریتم هیسترزیس برای جلوگیری از سوییچینگ مکرر. کد به‌صورت ماژولار و non-blocking (مبتنی بر millis) نوشته شده و مستندسازی کامل (شماتیک، README، راهنمای عیب‌یابی) برای انتشار در گیت‌هاب آماده شده است.

**مهارت‌های به‌کاررفته:** Embedded C/C++، طراحی مدار آنالوگ/دیجیتال، کنترل رله و اکچویتور، کالیبراسیون سنسور، طراحی الگوریتم کنترلی (Hysteresis Control)، مستندسازی فنی.

---

## ۱۱. پیشنهاد توسعه پروژه

- انتقال LCD به نسخه‌ی I2C برای کاهش تعداد سیم‌ها
- پیاده‌سازی همین پروژه روی **STM32 Blue Pill** (همان‌طور که پیشتر پیشنهاد شده بود) برای نشان‌دادن توانایی کار با میکروکنترلرهای حرفه‌ای‌تر
- افزودن حسگر نور (LDR) برای کنترل روشنایی مصنوعی گلخانه
- ثبت داده روی کارت SD یا ارسال به یک داشبورد آنلاین (مثلاً از طریق ماژول ESP8266 برای اتصال Wi-Fi)
- افزودن دکمه/پتانسیومتر برای تنظیم دستی آستانه‌های آبیاری بدون نیاز به آپلود مجدد کد
- کاهش overshoot مشاهده‌شده در تست عملی (بخش ۷.۱) با تنظیم دقیق‌تر آستانه‌ی بالا یا افزودن وقفه‌ی settling time پس از خاموش‌شدن پمپ

---

*این سند به‌صورت کامل و یکجا تهیه شده تا مستقیماً قابل استفاده در گیت‌هاب و رزومه باشد.*
