# `#include` 注释（§七）

格式：行尾一句，专业在前、通俗在后，不加「专业：」「通俗：」标签。

```c
#include <stdint.h> //定宽整数：uint8_t 1 字节、uint32_t 4 字节；缺它 uint32_t 不认，编不过 给数字定死尺寸，换块芯片也不变
#include <stdio.h> //声明 printf/fwrite/fflush；缺它 printf 没声明，编译报警告或报错 程序往外说话的那张嘴

#include "freertos/FreeRTOS.h" //核心定义：任务、队列、tick 类型；缺它整个 RTOS 层编不过 多任务那本书的目录页
#include "freertos/task.h" //xTaskCreate / vTaskDelay；缺它这俩没声明，编不过 派活和"睡一会儿"的工具

#include "esp_err.h" //esp_err_t、ESP_OK、ESP_ERROR_CHECK；缺它 ESP_OK 不认，编不过 故障编号表 + "出错就停"的开关
#include "esp_wifi.h" //WiFi 总接口：init/start/set_channel/混杂模式；缺它这些接口全没声明，编不过 收音机的总开关
```

1. 专业部分说三件事：声明了什么、常用符号、缺它会怎样；不解释语法。
2. 通俗部分用本领域比喻，一句收口；不写「它用于……」。
3. 按来源分组留空行：标准库 / RTOS / SDK / 本工程，四组以内。
4. 同一头文件在同一文件里只注一次；跨文件不顶账（`.c` 注过不等于 `.h` 可省）。
5. 只有一个 `#include` 也要写。
6. 自己的头文件注明是谁。
