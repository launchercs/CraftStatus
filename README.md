# CraftStatus

وضعیت سرورهای ماینکرفت **Java** و **Bedrock** را با یک API ساده و یک صفحه‌ی وب بررسی می‌کند.
بدون هیچ پکیج خارجی (zero-dependency)، فقط Node.js 18 یا بالاتر.

- بررسی Java (TCP + SRV) و Bedrock (UDP / RakNet) و تشخیص خودکار نسخه
- نتیجه‌ی JSON: وضعیت، پینگ، نسخه، MOTD، بازیکنان، favicon
- چک گروهی (batch)، بررسی DNS/SRV و badge SVG برای README و دیسکورد
- تاریخچه‌ی آپتایم و بازیکنان با ذخیره در فایل و پایش پیوسته‌ی سرورهای خودت
- کش هوشمند، محدودیت نرخ، سقف چک هم‌زمان و محافظت در برابر SSRF
- صفحه‌ی وب فارسی (RTL) با تم تاریک و روشن، نمودار پینگ و تب مستندات API

## اجرا

```bash
node server.js
```

سپس `http://127.0.0.1:3000` را باز کن.

### ساختار پروژه

```
craftstatus/
├── server.js        سرور و API
├── package.json
├── public/
│   ├── index.html   صفحه‌ی وب و مستندات
│   ├── style.css
│   └── app.js
└── data/            (خودکار ساخته می‌شود) history.json
```

پوشه‌ی `public/` باید کنار `server.js` باشد. اگر نباشد، API کار می‌کند ولی صفحه‌ی وب سرو نمی‌شود.

### Termux

```bash
pkg install nodejs unzip -y
termux-setup-storage
cd ~
cp ~/storage/downloads/craftstatus-X.Y.Z.zip .
unzip -o craftstatus-X.Y.Z.zip
cd minecraft
node server.js
```

اگر SRV در Termux جواب نداد:

```bash
DNS_SERVERS=1.1.1.1,8.8.8.8 node server.js
```

برای اینکه با خاموش شدن صفحه، سرور متوقف نشود از `termux-wake-lock` استفاده کن.

### Render (یا هر هاست پشت reverse proxy)

- Build command: خالی (نیازی به نصب نیست)
- Start command: `node server.js`
- متغیر محیطی: `TRUST_PROXY=1` (برای خواندن IP واقعی کاربر در rate limit)
- پیشنهاد برای سرویس عمومی: `STRICT_PRIVATE=1`

دیسک پلن رایگان Render موقتی است؛ فایل تاریخچه با هر دیپلوی پاک می‌شود. برای تاریخچه‌ی ماندگار از دیسک دائمی (Persistent Disk) استفاده کن و `DATA_DIR` را روی آن بگذار.

## API

همه‌ی مسیرها `GET` هستند و کلید API لازم ندارند. CORS به‌صورت پیش‌فرض باز است.

| مسیر | توضیح |
|---|---|
| `/api/status?host=HOST` | وضعیت یک سرور |
| `/api/status/java`، `/api/status/bedrock`، `/api/status/both` | میان‌بر برای نسخه |
| `/api/status/batch?hosts=a,b,c` | حداکثر ۱۰ سرور |
| `/api/history?host=HOST&range=24h` | تاریخچه‌ی آپتایم و بازیکنان (`24h` یا `7d` یا `30d`) |
| `/api/dns?host=HOST` | رکوردهای SRV و A |
| `/api/badge?host=HOST` | نشان SVG |
| `/api/health` | سلامت سرویس |
| `/api/metrics` | آمار درخواست، کش، بار و تاریخچه |

پارامترهای `/api/status`:

| پارامتر | توضیح |
|---|---|
| `host` | اجباری. دامنه یا IPv4، با یا بدون `:port` |
| `port` | اختیاری، ۱ تا ۶۵۵۳۵ |
| `edition` | `auto` (پیش‌فرض)، `java`، `bedrock`، `both` |
| `prefer` | فقط برای auto: `java` یا `bedrock` |
| `timeout` | ۱۰۰۰ تا ۱۰۰۰۰ میلی‌ثانیه (پیش‌فرض ۵۰۰۰) |
| `refresh` | `1` یعنی کش دور زده شود (حداقل ۵ ثانیه بین دو چک تازه) |

نمونه:

```bash
curl "http://127.0.0.1:3000/api/status?host=play.example.com"
```

```json
{
  "success": true,
  "online": true,
  "edition": "java",
  "host": "play.example.com",
  "port": 25565,
  "version": { "name": "Paper 1.21.11", "protocol": 774 },
  "motd": "Welcome",
  "players": { "online": 12, "max": 100, "sample": [] },
  "ping": 48
}
```

سرور آفلاین خطای HTTP نیست: پاسخ `200` با `"online": false` و فیلد `error` برمی‌گردد.
مستندات کامل (همه‌ی فیلدها، کدهای خطا، نمونه کد) در تب «مستندات API» خود صفحه‌ی وب هست.

### Badge

```markdown
![Server](https://YOUR-SITE/api/badge?host=play.example.com&label=My%20Server)
```

## تاریخچه‌ی آپتایم و بازیکنان

هر چک واقعی (حداکثر دقیقه‌ای یک‌بار برای هر سرور) یک نمونه در تاریخچه ثبت می‌کند.
نمونه‌های دقیقه‌ای ۲۴ ساعت اخیر و تجمیع ساعتی تا ۳۰ روز نگه‌داری می‌شود و در `data/history.json` ذخیره می‌شود.

- سری فقط بعد از اولین نتیجه‌ی **آنلاین** ساخته می‌شود؛ آدرس‌های اشتباه چیزی ذخیره نمی‌کنند.
- حداکثر `HISTORY_MAX_HOSTS` سرور (پیش‌فرض ۵۰) نگه‌داری می‌شود و قدیمی‌ترین سری غیر-WATCH حذف می‌شود.
- برای آپتایم دقیق سرور خودت، آن را در `WATCH` تعریف کن تا سرور هر ۶۰ ثانیه خودش چک کند:

```bash
WATCH="play.example.com,geo.example.com:19132@bedrock" node server.js
```

قالب هر مورد: `host[:port][@edition]`.

## تنظیمات (متغیرهای محیطی)

| متغیر | پیش‌فرض | توضیح |
|---|---|---|
| `PORT` | `3000` | پورت اجرا |
| `BIND` | `0.0.0.0` | آدرس گوش‌دادن (`127.0.0.1` برای فقط-محلی) |
| `ALLOW_ORIGIN` | `*` | مقدار هدر CORS |
| `CACHE_TTL` | `15000` | مدت کش به میلی‌ثانیه |
| `REFRESH_MIN_MS` | `5000` | حداقل فاصله‌ی `refresh=1` برای هر سرور |
| `MAX_CONCURRENT_CHECKS` | `60` | سقف چک‌های واقعی هم‌زمان (بیشتر از آن `503`) |
| `TRUST_PROXY` | خاموش | `1` یعنی IP کاربر از `X-Forwarded-For` خوانده شود |
| `TRUST_PROXY_HOPS` | `0` | تعداد proxyهای مورد اعتماد (IP از انتهای هدر خوانده می‌شود) |
| `STRICT_PRIVATE` | خاموش | `1` یعنی `10.x` و `100.64/10` هم بلاک شوند |
| `DNS_SERVERS` | سیستم | مثلاً `1.1.1.1,8.8.8.8` |
| `WATCH` | خالی | سرورهای پایش پیوسته |
| `WATCH_INTERVAL` | `60` | ثانیه، حداقل ۳۰ |
| `DATA_DIR` | `./data` | پوشه‌ی ذخیره‌ی تاریخچه |
| `HISTORY` | روشن | `0` یعنی تاریخچه خاموش |
| `HISTORY_MAX_HOSTS` | `50` | حداکثر سری تاریخچه (۵ تا ۵۰۰) |

## امنیت و محدودیت‌ها

- **Rate limit:** ۱۲۰ درخواست در دقیقه برای هر IP؛ هر هاست در batch یک واحد حساب می‌شود.
- **SSRF:** آدرس‌های `localhost`، `127.x`، `192.168.x`، `172.16-31.x`، `169.254.x`، `0.x`، multicast و رزرو بلاک هستند. آدرس بعد از resolve هم دوباره بررسی می‌شود و اتصال روی همان IP تأییدشده برقرار می‌شود (DNS pinning).
- **10.x و 100.x** به‌صورت پیش‌فرض مجازند. روی سرویس عمومی `STRICT_PRIVATE=1` بگذار.
- **IPv6** به‌طور کامل بلاک است؛ فقط IPv4 و دامنه‌های دارای رکورد A.
- کش، rate limiter و چک‌های در حال اجرا در حافظه‌اند و با ری‌استارت پاک می‌شوند. فقط تاریخچه روی دیسک ذخیره می‌شود.
- فقط یک instance را اجرا کن؛ کش و تاریخچه بین چند instance هماهنگ نیستند.

## عیب‌یابی

| نشانه | علت و راه‌حل |
|---|---|
| `DNS_LOOKUP_FAILED` | دامنه وجود ندارد یا فقط رکورد IPv6 دارد. با `/api/dns?host=...` بررسی کن |
| `PRIVATE_ADDRESS` | آدرس داخلی است و عمداً بلاک شده |
| `IPV6_NOT_ALLOWED` | آدرس IPv6 پشتیبانی نمی‌شود |
| `CONNECTION_FAILED` / `TIMEOUT` | سرور خاموش است، پورت اشتباه است یا فایروال/محافظ DDoS اجازه نمی‌دهد |
| `429` | تعداد درخواست زیاد است؛ هدر `Retry-After` را ببین |
| `503` | سرور شلوغ است (سقف چک هم‌زمان)؛ چند ثانیه بعد دوباره بزن |
| صفحه‌ی وب نمی‌آید | پوشه‌ی `public/` کنار `server.js` نیست |
| تاریخچه ذخیره نمی‌شود | `DATA_DIR` قابل نوشتن نیست؛ هشدار در کنسول چاپ می‌شود |

## لایسنس

MIT
