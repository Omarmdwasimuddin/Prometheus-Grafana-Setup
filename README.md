# Prometheus + Grafana দিয়ে NestJS Monitoring

এই গাইডে একটি NestJS app থেকে **metric** বের করবো, **Prometheus** দিয়ে সেটি জমা করবো, আর **Grafana**-তে graph আকারে দেখবো।

---

## ১. পুরো ব্যাপারটা এক নজরে

```text
NestJS (:3001/metrics) <──নিয়মিত data টানে── Prometheus (:9090) <──query── Grafana (:3000)
```

| নাম | সহজ কাজ |
|---|---|
| **prom-client** | App-এর ভেতরে সংখ্যা গোনে |
| **/metrics** | যে URL-এ সংখ্যাগুলো দেখা যায় |
| **Prometheus** | কিছুক্ষণ পরপর `/metrics` থেকে data নিয়ে জমা রাখে |
| **Grafana** | সেই data দিয়ে dashboard বানায় |
| **Counter** | শুধু বাড়ে এমন সংখ্যা, যেমন মোট request |

> 💡 WSL ব্যবহার করলে `systemctl` চালাতে **systemd** চালু থাকতে হবে।

---

## ২. Prometheus install

```bash
sudo apt update
sudo apt install -y prometheus
sudo systemctl start prometheus
sudo systemctl enable prometheus
```

যাচাই করো:

```bash
sudo systemctl status prometheus
```

Browser-এ: `http://localhost:9090/`

---

## ৩. Grafana install

```bash
sudo apt-get install -y apt-transport-https wget gnupg
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install -y grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

Browser-এ: `http://localhost:3000/`

প্রথমবার username ও password দুটোই `admin`। এরপর নতুন password সেট করো।

<img width="566" height="557" alt="Grafana login" src="https://github.com/user-attachments/assets/9ce1dd4e-22d3-4a8d-86e1-6ed30103ebea" />

<img width="524" height="596" alt="নতুন password" src="https://github.com/user-attachments/assets/40103e9e-a0cd-4f83-bff0-68b91e6fd53d" />

<img width="1535" height="802" alt="Grafana home" src="https://github.com/user-attachments/assets/fe2b7285-b77e-491f-abbf-6ab7c4ff2cfe" />

---

## ৪. NestJS app বানানো

```bash
npm i -g @nestjs/cli    # nest command না থাকলে
nest new nest-monitoring -p npm
cd nest-monitoring
npm install prom-client @willsoto/nestjs-prometheus
code .
```

### `src/main.ts`

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(process.env.PORT ?? 3001);
}
bootstrap();
```

Grafana `3000` port ব্যবহার করে, তাই app চলবে `3001`-এ।

### `src/app.module.ts`

```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import {
  PrometheusModule,
  makeCounterProvider,
} from '@willsoto/nestjs-prometheus';

@Module({
  imports: [PrometheusModule.register()],
  controllers: [AppController],
  providers: [
    makeCounterProvider({
      name: 'nestjs_http_requests_total',
      help: 'Total HTTP Request Count',
    }),
  ],
})
export class AppModule {}
```

| অংশ | কাজ |
|---|---|
| `PrometheusModule.register()` | `/metrics` route তৈরি করে |
| `makeCounterProvider` | একটি counter বানায় |

### `src/app.controller.ts`

```ts
import { Controller, Get } from '@nestjs/common';
import { InjectMetric } from '@willsoto/nestjs-prometheus';
import { Counter } from 'prom-client';

@Controller()
export class AppController {
  constructor(
    @InjectMetric('nestjs_http_requests_total')
    private readonly requestCounter: Counter<string>,
  ) {}

  @Get()
  getHello(): string {
    this.requestCounter.inc();
    return 'Hello World! NestJS App Monitoring';
  }
}
```

> নাম `http_requests_total` হলেও এটি শুধু `/` route-এর request গোনে, কারণ `inc()` শুধু সেখানেই আছে।

### Run

```bash
npm run start
```

`http://localhost:3001/` কয়েকবার refresh করো, তারপর `http://localhost:3001/metrics` খুলে `nestjs_http_requests_total` খোঁজো।

<img width="741" height="852" alt="/metrics output" src="https://github.com/user-attachments/assets/24ca54f4-c34f-4636-a4f4-0d26319caa53" />

---

## ৫. Prometheus-কে app চিনিয়ে দেওয়া

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Arrow key দিয়ে একদম নিচে যাও। `scrape_configs:`-এর ভেতরে নিচের অংশটি না থাকলে যোগ করো:

```yaml
  - job_name: 'nestjs-app'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:3001']
```

`Ctrl+S` দিয়ে save, `Ctrl+X` দিয়ে বের হও।

<img width="801" height="253" alt="prometheus.yml" src="https://github.com/user-attachments/assets/daa5acf3-b915-424b-83ef-ce058dba808d" />

> ⚠️ YAML-এ **space** গুরুত্বপূর্ণ। অন্য `job_name`-গুলোর সাথে সমান indentation রাখো, Tab ব্যবহার করবে না।

Config যাচাই করে restart দাও:

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

`http://localhost:9090/targets`-এ `nestjs-app` **UP** দেখালে সব ঠিক আছে ✅

---

## ৬. Grafana-তে data source যোগ

`http://localhost:3000/` → **Connections** → **Data sources** → **Add data source** → **Prometheus**

**Prometheus server URL**-এ দাও:

```text
http://localhost:9090
```

<img width="1209" height="535" alt="Data source URL" src="https://github.com/user-attachments/assets/a13fa390-f5cd-430b-b389-2f654eba6b93" />

নিচে scroll করে **Save & test** click করো।

<img width="411" height="97" alt="Save and test" src="https://github.com/user-attachments/assets/3bad7734-8f45-4fc3-955d-90dca12a86ed" />

> ⚠️ URL ফাঁকা রেখে Prometheus data source রাখবে না, error দেবে।

---

## ৭. Dashboard বানানো

**ধাপ ১:** **Dashboards** → **New** → **New dashboard**

<img width="1542" height="434" alt="New dashboard" src="https://github.com/user-attachments/assets/3bcf1dbe-1b44-41c9-8279-51b40a52151a" />

**ধাপ ২:** `+` icon click করো।

<img width="313" height="218" alt="+ icon" src="https://github.com/user-attachments/assets/4bbad8a8-28a4-4c05-accf-4d87424100cd" />

**ধাপ ৩:** Title-এ `NestApp` দিয়ে **Save** করো।

<img width="496" height="295" alt="Title" src="https://github.com/user-attachments/assets/047f3c58-9b74-46f5-88b3-eeb353428f73" />

<img width="771" height="403" alt="Save" src="https://github.com/user-attachments/assets/e4ad1507-9243-486e-80e1-9df603970292" />

**ধাপ ৪:** **Edit** click করো।

<img width="1223" height="419" alt="Edit" src="https://github.com/user-attachments/assets/09c9a51f-c8bd-4a4f-94f3-2d9e05fc578f" />

**ধাপ ৫:** **Configure visualization** click করো।

<img width="1150" height="385" alt="Configure visualization" src="https://github.com/user-attachments/assets/6989635d-390d-4776-8268-3d611cd90a1e" />

**ধাপ ৬:** **Code** select করে **Metrics browser**-এ query লিখে save করো:

```promql
nestjs_http_requests_total
```

<img width="515" height="70" alt="Code mode" src="https://github.com/user-attachments/assets/75ab33a6-e063-40c1-b2b3-81663328a28e" />

<img width="767" height="325" alt="Query" src="https://github.com/user-attachments/assets/b1b6e88d-77e4-42e8-8d1c-cf16b4a1d979" />

**ধাপ ৭:** App-এ কয়েকবার request পাঠিয়ে dashboard refresh করো।

<img width="1226" height="797" alt="Monitoring dashboard" src="https://github.com/user-attachments/assets/35e6989f-0b1a-4785-8704-e6eb1086c45a" />

> 💡 প্রতি সেকেন্ডে কত request আসছে দেখতে: `rate(nestjs_http_requests_total[1m])`

---

## ৮. সমস্যা হলে

| সমস্যা | কী দেখবে |
|---|---|
| Target **DOWN** | NestJS app `3001`-এ চালু আছে কিনা |
| Prometheus চালু হচ্ছে না | `promtool check config` দিয়ে YAML যাচাই করো |
| Graph-এ "No data" | Query-র নাম ঠিক কিনা, time range, target UP কিনা |
| App restart-এর পর count `0` | স্বাভাবিক, counter app-এর memory-তে থাকে |

---

## ৯. Production-এ সতর্কতা

- `/metrics` public রাখবে না, firewall বা authentication দাও।
- Grafana-র default `admin` password অবশ্যই বদলাবে।
