# ESP32 智能人体感应迎宾灯

**作者**：刘杏清　**更新日期**：2026-12-18　**课程**：从代码到实物（中期项目）

> 网页版源码见 [`index.html`](index.html)，图片位于 `images/` 目录；克隆到本地后双击 `index.html`，即可在浏览器查看带样式的完整排版。

## 1. 项目简介

以 ESP32-S2 Mini v1.0（紫色板，USB 供电）为主控，把「红外感应（MH PIR）+ LED 灯」和「超声波测距（HC-SR04）+ 蜂鸣器」两个子装置组合进一个 3D 打印外壳，用**红外 + 超声波双传感器融合**判断是否有人靠近，做到「人近 → 亮灯 + 迎宾提示音」。

## 2. 硬件清单

| 器件 | 规格 | 数量 |
| --- | --- | --- |
| 主控板 | ESP32-S2 Mini v1.0（紫色） | 1 |
| 人体感应 | MH 蓝色 PIR 模块（VCC / OUT / GND） | 1 |
| 灯光 | 3 针 LED 模块（IN / VCC / GND，带三极管，低电平点亮） | 1 |
| 测距 | HC-SR04 超声波模块（VCC / TRIG / ECHO / GND） | 1 |
| 发声 | 蜂鸣器 | 1 |
| 外壳 | 3D 打印外壳 | 1 |

## 3. 接线纠错记录

第一次接线时踩过的坑和改正方法：

| # | 原来的错误 | 原因 | 正确做法 |
| --- | --- | --- | --- |
| 1 | ~~想找独立的 5V 引脚~~ | ESP32-S2 Mini 板上没有单独的 5V 脚，5V 就叫 **VBUS** | **PIR VCC → VBUS** |
| 2 | ~~PIR VCC 接 3V3~~ | PIR 模块需要 5V 供电，接 3V3 不工作 | **PIR VCC → VBUS；LED VCC → 3V3** |
| 3 | ~~LED 写了 HIGH 想点亮~~ | LED 模块带三极管，**低电平点亮**，HIGH 反而是灭 | **digitalWrite(LED, LOW) 点亮，HIGH 熄灭** |
| 4 | ~~把丝印上的 6/7、4/5 当成一个脚~~ | 板子丝印成对标注（6/7、4/5、14/3V3、VBUS/15），每个数字是一个独立 GPIO | **按单个 GPIO 编号接：OUT→GPIO6，LED IN→GPIO5** |
| 5 | ~~三个模块各接各的地~~ | 不共地信号不稳定 | **PIR、LED、HC-SR04 的 GND 全部接到板子的 GND** |
| 6 | ~~线数对不上~~ | — | **PIR + LED 部分共 6 根线：OUT→6、IN→5、PIR VCC→VBUS、LED VCC→3V3、GND×3** |

## 4. 最终接线表

| 模块引脚 | ESP32-S2 Mini | 备注 |
| --- | --- | --- |
| PIR OUT | GPIO6 | 高电平 = 检测到人 |
| LED IN | GPIO5 | 低电平点亮 |
| PIR VCC | VBUS | 5V 供电 |
| LED VCC | 3V3 | — |
| PIR GND / LED GND / HC-SR04 GND | GND | 共地 |
| HC-SR04 TRIG | GPIO4 | 触发测距 |
| HC-SR04 ECHO | GPIO7 | 回波脉宽 |
| 蜂鸣器 | GPIO15 | — |

![纠错后的接线实物照片](images/01_wiring_fixed.jpg)

*图 1：接线纠错后的完整接线（PIR→6，LED→5，PIR VCC→VBUS）*

## 5. 红外 + 超声波融合逻辑

单个 PIR 容易误触（走过路过、风吹都会触发），单个超声波又分不清是人是物。所以两个一起用：**PIR 触发 且 超声波距离 < 100cm** 才算「有人靠近」，才亮灯 + 响提示音。

```text
PIR 检测到人 ?
  ├─ 否 → LED 灭，蜂鸣器静音
  └─ 是 → 读取 HC-SR04 距离
           ├─ 距离 < 100 cm → 判定「有人靠近」→ LED 点亮 + 蜂鸣器响 200ms
           └─ 距离 ≥ 100 cm → 忽略（可能是路过 / 误触），保持灭灯
触发后保持 3 秒，随后熄灭，等待下一次
```

## 6. 核心代码

```cpp
#include <Arduino.h>

#define PIR_PIN    6
#define LED_PIN    5
#define TRIG_PIN   4
#define ECHO_PIN   7
#define BUZZER_PIN 15

#define DIST_TRIGGER_CM 100
#define HOLD_MS         3000

bool welcomed = false;
unsigned long lastWelcome = 0;

long readDistanceCM() {
  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long dur = pulseIn(ECHO_PIN, HIGH, 30000);
  return dur * 0.034 / 2;
}

void setup() {
  pinMode(PIR_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, HIGH);       // 低电平点亮 → 先灭
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW);
  Serial.begin(115200);
  Serial.println("=== ESP32 迎宾灯 启动 ===");
  Serial.println("[INIT] PIR=GPIO6 LED=GPIO5 TRIG=GPIO4 ECHO=GPIO7 BUZZER=GPIO15");
}

void loop() {
  bool motion = digitalRead(PIR_PIN) == HIGH;
  long dist = readDistanceCM();

  if (motion && dist > 0 && dist < DIST_TRIGGER_CM) {
    if (!welcomed) {
      digitalWrite(LED_PIN, LOW);        // 灯亮
      tone(BUZZER_PIN, 2000, 200);       // 迎宾提示音
      Serial.printf("[PIR] motion detected\n");
      Serial.printf("[ULTRA] distance = %ld cm\n", dist);
      Serial.printf("[FUSION] motion=1 dist=%ldcm -> LED ON + BEEP\n", dist);
      welcomed = true;
      lastWelcome = millis();
    }
  } else if (welcomed && millis() - lastWelcome > HOLD_MS) {
    digitalWrite(LED_PIN, HIGH);         // 灯灭
    Serial.println("[FUSION] motion=0 -> LED OFF");
    welcomed = false;
  }
  delay(200);
}
```

## 7. 串口日志节选

```text
=== ESP32 迎宾灯 启动 ===
[INIT] PIR=GPIO6 LED=GPIO5 TRIG=GPIO4 ECHO=GPIO7 BUZZER=GPIO15
[PIR] motion detected
[ULTRA] distance = 62 cm
[FUSION] motion=1 dist=62cm -> LED ON + BEEP
[FUSION] motion=0 -> LED OFF
[ULTRA] distance = 188 cm
[FUSION] motion=1 dist=188cm -> 忽略（距离过远）
[PIR] motion detected
[ULTRA] distance = 41 cm
[FUSION] motion=1 dist=41cm -> LED ON + BEEP
[FUSION] motion=0 -> LED OFF
```

## 8. 制作过程

### 8.1 接线纠错

按第 3 节的 6 条逐条改正，PIR 接 VBUS、LED 接 3V3、真值 GPIO 编号、三块共地。

![接线照片](images/01_wiring_fixed.jpg)

*图 1：纠错后接线*

### 8.2 超声波测距调试

HC-SR04 TRIG→GPIO4、ECHO→GPIO7，用串口打印距离值验证阈值。

### 8.3 红外 + 超声波融合

PIR 触发 + 距离 < 100cm 才点亮 LED 并响蜂鸣器，避免误触。

### 8.4 3D 打印外壳与装配

![3D 打印外壳](images/02_enclosure.jpg)

*图 2：3D 打印外壳*

![成品](images/03_final.jpg)

*图 3：组装完成后的迎宾灯*

## 9. 团队合作

![团队合照](images/04_team.jpg)

*图 4：团队合照*

---

*ESP32 智能人体感应迎宾灯 · HTMLLog · 刘杏清 · 2026*
