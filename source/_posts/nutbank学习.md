---
title: "NutBank 学习：模拟器与 Frida 检测绕过"
date: 2027-01-01 18:41:44
permalink: nutbank-study/
description: "记录 NutBank 的模拟器检测与 Frida 检测分析，以及使用 Frida Hook 绕过两关检测的完整过程。"
tags:
  - Android
  - Frida
  - 逆向
categories:
  - Android学习
cover: /img/cover-kurumi.webp
top_img: /img/cover-kurumi.webp
---

## 环境检查（第一关）

很明显这个会有环境的检查，第一步静态分析肯定先去看下 `onCreate` 的伪代码。

这里可以看见是一个我们模拟器的检测：

<p style="text-align:center;margin:1em 0;"><img src="/img/nutbank-study/01-emulator-detected.webp" alt="NutBank 启动时提示检测到模拟器环境，显示 Security Check Failed" width="304" loading="lazy" style="display:inline-block;max-width:calc(100% - 8px);height:auto;border-radius:8px;vertical-align:middle;margin:4px;"></p>

<p style="text-align:center;margin:1em 0;"><img src="/img/nutbank-study/02-jadx-detect-emulator.webp" alt="JADX 中 detectEmulator 的反编译代码，红框标出环境特征检查" loading="lazy" style="display:inline-block;width:100%;height:auto;border-radius:8px;vertical-align:middle;"></p>

### onCreate() 代码

这里讲下根据看出的具体的检查逻辑：

| 编&nbsp;号 | 检查对象 | 命中条件 |
| --- | --- | --- |
| E1 | `Build.FINGERPRINT`、`MODEL`、`MANUFACTURER`、`PRODUCT`、`HARDWARE`、`BRAND` | 任意一个转小写后包含 `generic`、`unknown`、`google_sdk`、`emulator`、`genymotion`、`sdk_gphone` 中任意一个 |
| E2 | `/dev/socket/qemud`、`/dev/qemu_pipe`、`/sys/qemu_trace` | 任意一个文件存在 |

这些都是些很常见的模拟器配置方面，这里就是通过看有没有这些模拟器配置来判断是不是模拟器。

### 第一关绕过

下一步进行绕过，具体绕过方法就是用 Frida 通过 JS 代码强制返回 `false`，这样就进行了绕过。

<p style="text-align:center;margin:1em 0;"><img src="/img/nutbank-study/03-frida-bypass-emulator.webp" alt="Frida 终端输出，显示 detectEmulator 已被 Hook 并返回 false" loading="lazy" style="display:inline-block;width:100%;height:auto;border-radius:8px;vertical-align:middle;"></p>

<p style="text-align:center;margin:1em 0;"><img src="/img/nutbank-study/04-frida-detected.webp" alt="NutBank 提示检测到动态插桩，显示 Security Check Failed" width="397" loading="lazy" style="display:inline-block;max-width:calc(100% - 8px);height:auto;border-radius:8px;vertical-align:middle;margin:4px;"></p>

具体绕过的 JS 代码：

```javascript
Java.perform(function () {
    const MainActivity = Java.use("sh.nutcracker.nutbank.MainActivity");

    MainActivity.detectEmulator.implementation = function () {
        return false;
    };
});
```

## Frida 检测（第二关）

第二关很明显是要我们绕过这个 Frida 的检测，可以去 `jadx` 看下这个 Frida 的检测逻辑：

<p style="text-align:center;margin:1em 0;"><img src="/img/nutbank-study/05-jadx-detect-frida-error.webp" alt="JADX 反编译 detectFrida 时出现 Method not decompiled 错误" loading="lazy" style="display:inline-block;width:100%;height:auto;border-radius:8px;vertical-align:middle;"></p>

这里应该是 `jadx` 的反编译方面的错误，其实具体的检查逻辑如下：

| 编&nbsp;号 | 检查对象 | 命中条件 |
| --- | --- | --- |
| F1 | TCP `127.0.0.1:27042` | 能成功建立连接 |
| F2 | `/proc/<pid>/cmdline` | 内容转小写后包含 `frida-server`、`frida-agent`、`frida-gadget` 中任意一个 |
| F3 | `/proc/self/maps` | 内容转小写后包含 `frida` 或 `gum-js-loop` |

### 完整绕过脚本

第二关的绕过依旧很简单，强制修改为 `true` 进行绕过，加上第一关后的完整代码为：

```javascript
Java.perform(function () {
    const MainActivity = Java.use("sh.nutcracker.nutbank.MainActivity");

    MainActivity.detectEmulator.implementation = function () {
        console.log("[L2] detectEmulator called -> false");
        return false;
    };

    MainActivity.detectFrida.implementation = function () {
        console.log("[L2] detectFrida called -> false");
        return false;
    };

    console.log("[L2] hooks installed: detectEmulator=false, detectFrida=false");
});
```

## 运行效果

最后运行实现的效果：

<p style="text-align:center;margin:1em 0;"><img src="/img/nutbank-study/06-frida-bypass-complete.webp" alt="Frida 终端输出，显示 detectEmulator 和 detectFrida 均已 Hook" loading="lazy" style="display:inline-block;width:100%;height:auto;border-radius:8px;vertical-align:middle;"></p>

<p style="text-align:center;margin:1em 0;"><img src="/img/nutbank-study/07-login-success.webp" alt="绕过检测后 NutBank 正常进入登录界面" width="360" loading="lazy" style="display:inline-block;max-width:calc(100% - 8px);height:auto;border-radius:8px;vertical-align:middle;margin:4px;"></p>
