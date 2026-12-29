# Prometheus-Grafana-Setup

#### Update & Install Prometheus
```bash
sudo apt update
sudo apt install -y prometheus
sudo systemctl start prometheus
sudo systemctl enable prometheus
```
>Check-
```bash
sudo systemctl status prometheus
```
>Browser-
```text
http://localhost:9090/
```
---

#### Grafana Installation
```bash
sudo apt install -y wget gpg
wget -q -O - https://packages.grafana.com/gpg.key | gpg --dearmor | sudo tee /usr/share/keyrings/grafana-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/grafana-archive-keyring.gpg] https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install -y grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```
>Browser-
```text
http://localhost:3000/
```
<img width="566" height="557" alt="image" src="https://github.com/user-attachments/assets/9ce1dd4e-22d3-4a8d-86e1-6ed30103ebea" />

<img width="524" height="596" alt="image" src="https://github.com/user-attachments/assets/40103e9e-a0cd-4f83-bff0-68b91e6fd53d" />

<img width="1535" height="802" alt="image" src="https://github.com/user-attachments/assets/fe2b7285-b77e-491f-abbf-6ab7c4ff2cfe" />

---

#### Create new nest js app
```bash
nest new nest-monitoring -p npm
```
```bash
cd nest-monitoring
```
```bash
npm install prom-client @willsoto/nestjs-prometheus
```
```bash
code .
```
---

#### `main.ts`
```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(process.env.PORT ?? 3001);
}
bootstrap();
```
---

#### `app.module.ts`
```bash
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { PrometheusModule, makeCounterProvider } from '@willsoto/nestjs-prometheus';

@Module({
  imports: [
    PrometheusModule.register(),
  ],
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
---

#### `app.controller.ts`
```bash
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
---

####
```bash
npm run start
```
```text
http://localhost:3001/metrics
```
<img width="741" height="852" alt="image" src="https://github.com/user-attachments/assets/24ca54f4-c34f-4636-a4f4-0d26319caa53" />

---

#### edit config file
```bash
sudo nano /etc/prometheus/prometheus.yml
```
> keyboard e arrow sign chepe ekdom niche eshe nicher picture er moto line na thakle banaw then Ctrl+s diye save koro. Ctrl+x diye ber hoye jaw.
<img width="801" height="253" alt="image" src="https://github.com/user-attachments/assets/daa5acf3-b915-424b-83ef-ce058dba808d" />

---

#### Restart Prometheus Service
```bash
sudo systemctl restart prometheus
```
---

#### 
```text
http://localhost:3000/
```
> click: Connections ---> Data sources ---> Add data source ---> select & click: Prometheus
> 
> Prometheus server URL *
```text
http://localhost:9090
```
<img width="1209" height="535" alt="image" src="https://github.com/user-attachments/assets/a13fa390-f5cd-430b-b389-2f654eba6b93" />

> scroll kore niche eshe Save & test click koro.
<img width="411" height="97" alt="image" src="https://github.com/user-attachments/assets/3bad7734-8f45-4fc3-955d-90dca12a86ed" />

> click: Dashboards ---> click: New ---> click: New dashboard
<img width="1542" height="434" alt="image" src="https://github.com/user-attachments/assets/3bcf1dbe-1b44-41c9-8279-51b40a52151a" />

> click: + icon
<img width="313" height="218" alt="image" src="https://github.com/user-attachments/assets/4bbad8a8-28a4-4c05-accf-4d87424100cd" />

> title e daw: NestApp ---> click: Save
<img width="496" height="295" alt="image" src="https://github.com/user-attachments/assets/047f3c58-9b74-46f5-88b3-eeb353428f73" />

<img width="771" height="403" alt="image" src="https://github.com/user-attachments/assets/e4ad1507-9243-486e-80e1-9df603970292" />

> click: Edit
<img width="1223" height="419" alt="image" src="https://github.com/user-attachments/assets/09c9a51f-c8bd-4a4f-94f3-2d9e05fc578f" />

> click: Configur visualization
<img width="1150" height="385" alt="image" src="https://github.com/user-attachments/assets/6989635d-390d-4776-8268-3d611cd90a1e" />

> select: Code ---> Metrics browser e value daw then save koro.
<img width="515" height="70" alt="image" src="https://github.com/user-attachments/assets/75ab33a6-e063-40c1-b2b3-81663328a28e" />

<img width="767" height="325" alt="image" src="https://github.com/user-attachments/assets/b1b6e88d-77e4-42e8-8d1c-cf16b4a1d979" />

> Refresh korlei monitoring hobe.
<img width="1226" height="797" alt="image" src="https://github.com/user-attachments/assets/35e6989f-0b1a-4785-8704-e6eb1086c45a" />

> Note: faka url er prometheus rakha jabe na rakhle error dibe
---
