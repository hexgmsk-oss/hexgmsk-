# ESP32 增量（§六）

SKILL.md §四 的形态全部沿用，这里只写 ESP32 特有的东西，不重复模板。

## 对象差异（§六.1）

| 对象 | ESP32 的特点 | 写法 |
| --- | --- | --- |
| `esp_err_t` | 0 = `ESP_OK`，非 0 是具体错误码 | 一句锚定 + 必须判 |
| `ESP_ERROR_CHECK` | 出错直接 abort，不是返回错误 | 一行 |
| `nvs_handle_t` | 32 位整数，不是指针 | 一句锚定 |
| `wifi_config_t` | `sta` / `ap` 是联合体，只能用一个 | 字段表 + 一条 `// !` |
| `IRAM_ATTR` | 标 ISR 放 IRAM，否则 flash 关时崩 | 一行 |

## 序列：WiFi 启动（§六.2）

```c
// WiFi 启动六步，顺序不能换 —— 先办证，再请人，最后开门
nvs_flash_init();                                  // 打开配置仓库 —— 存过的东西掉电还在
esp_netif_init(); esp_event_loop_create_default(); // 装网络栈 + 设前台 —— 少了拿不到 IP
esp_wifi_init(&cfg);                               // 请网管，起驱动 —— 真正干活的人到位
esp_wifi_set_mode(WIFI_MODE_STA);                  // 当客人，不当热点 —— 决定身份
esp_wifi_set_config(WIFI_IF_STA, &wc);             // 写 SSID 和密码 —— 报店名
esp_wifi_start();                                  // 开门，开始连
// ! esp_wifi_start 返回 ≠ 已连上：连接是异步的，要等 IP_EVENT_STA_GOT_IP
// ! 漏 esp_netif_init：连上 WiFi 也拿不到 IP，表现为"有信号没网"
```

判据：3~6 步；组头一句；每步带 `——`；`// !` ≤2 条。

## 固定 `// !`：五条，各一行（§六.3）

命中才写：

```c
// ! ISR 必须加 IRAM_ATTR：放 flash 里的函数，flash 一关就崩
// ! ISR 里别 printf、别 malloc、别等信号量：中断上下文不能阻塞
// ! xTaskCreate 的栈大小单位是字节，给小了溢出重启
// ! NVS 写完必须 nvs_commit：只 set 不 commit，掉电就丢
// ! Arduino 的 millis() 49.7 天回绕：写 millis() - last >= interval，别写 millis() >= last + interval
```

判据：五条各一行；只写命中的；不解释原理。

## 两条元规则（§六.4）

- **标 IDF 版本**：v4 / v5 的 API 有变（I2C、LEDC 都改过），注释里写明版本。
- **标 IDF 还是 Arduino**：同一外设不能两套 API 混用，注释里写清这段属于哪套。
