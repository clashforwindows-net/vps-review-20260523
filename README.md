# VPS 直播推流与实时音视频架构实战（2026 版）

> 用一台 VPS 从零搭建自己的直播与实时音视频平台：RTMP / SRT 推流、HLS / LL-HLS / WebRTC 分发、FFmpeg 硬件转码、鉴权防盗链、边缘扩容与成本核算，全部可复制落地。

很多人以为「直播」必须先买云厂商的直播 SDK，其实一台配置合理的 VPS 就能跑起完整链路。本文不堆概念，只讲**能落地的架构、能复制的配置、能算清的成本**。如果你还在犹豫用哪家 VPS 承载这套架构，可以先参考 [VPSVIP](https://vpsvip.net) 的亚太优化线路（CN2/BGP），推流场景对上行质量非常敏感。

---

## 目录

- [一、先搞清楚：你到底需要哪一类「直播」](#一类)
- [二、协议选型：RTMP / SRT / HLS / LL-HLS / WebRTC 对比](#二协议选型)
- [三、流媒体服务端选型横评](#三流媒体服务端选型横评)
- [四、架构设计：从推流到分发的完整链路](#四架构设计)
- [五、部署实战：SRS + Docker Compose 一步到位](#五部署实战)
- [六、FFmpeg：转码、水印、录制、截图](#六ffmpeg)
- [七、低延迟方案：LL-HLS 与 WebRTC](#七低延迟方案)
- [八、鉴权、防盗链与内容保护](#八鉴权防盗链与内容保护)
- [九、分发扩容：单机 → 边缘集群](#九分发扩容)
- [十、监控、压测与容量规划](#十监控压测与容量规划)
- [十一、成本核算：自建 vs 云直播 SDK](#十一成本核算)
- [十二、常见问题 FAQ](#十二常见问题-faq)
- [十三、相关资源](#十三相关资源)

---

## 一、先搞清楚：你到底需要哪一类「直播」

在动手之前，先回答三个问题，否则选型一定跑偏：

| 你的场景 | 典型延迟要求 | 推荐协议 | 一句话说明 |
|----------|--------------|----------|------------|
| 一对一视频通话、连麦 | < 400ms | WebRTC | 双向实时，必须用 WebRTC |
| 互动连麦直播、抢答 | 1–3s | WebRTC / LL-HLS | 观众要能「互动」 |
| 电商直播、赛事直播 | 3–10s | LL-HLS / 低延迟 HLS | 兼顾规模与延迟 |
| 录播、赛事回看 | 10–30s | HLS | 规模最大、兼容最好 |
| 大屏转播、稳定优先 | 10–30s | RTMP → HLS | 最通用、工具链最全 |

**核心结论**：延迟越低，成本越高、可扩展性越差。不要一上来就追求 WebRTC，绝大多数「直播」用 LL-HLS 就足够，而且能用廉价的 VPS 横向扩展。

---

## 二、协议选型：RTMP / SRT / HLS / LL-HLS / WebRTC 对比

### 2.1 协议能力矩阵

| 协议 | 传输层 | 典型延迟 | 浏览器支持 | 抗丢包 | 适用位置 |
|------|--------|----------|------------|--------|----------|
| RTMP | TCP | 1–3s | 需 Flash 或 flv.js | 差 | **推流**（采集端 → 服务器） |
| SRT | UDP | 0.2–2s | 不直接支持 | **强** | **推流**（弱网/跨国） |
| HLS | HTTP/TCP | 6–30s | 原生 `<video>` | 中 | **分发**（大规模） |
| LL-HLS | HTTP/TCP | 2–5s | 较新浏览器 | 中 | **分发**（低延迟） |
| WebRTC | UDP | 0.1–0.5s | 原生 | 强 | **分发 + 双向** |
| DASH | HTTP/TCP | 4–30s | 需 MSE | 中 | 分发（备用） |

### 2.2 实践建议

1. **推流统一用 RTMP 或 SRT**：OBS、ffmpeg、手机端 SDK 都支持。跨国弱网优先 SRT，它基于 UDP + ARQ 重传，丢包 5% 仍能稳住画质。
2. **分发默认 HLS，追求低延迟再上 LL-HLS**：HLS 是「能跑在 CDN 上」的事实标准，兼容性最好。
3. **只有真的要交互，才上 WebRTC**：WebRTC 的 SFU 架构对 CPU 和带宽消耗远高于 HLS，单机承载观众数会下降一个数量级。

### 2.3 一条经验公式

> 延迟 ≈ 编码缓冲 + 分片时长 × 分片数 + 网络 RTT + 播放器缓冲

所以：**想降延迟，先缩短分片时长、减少播放器缓冲，而不是换协议。**

---

## 三、流媒体服务端选型横评

| 服务端 | 语言 | RTMP | SRT | WebRTC | HLS/LL-HLS | 上手难度 | 适合谁 |
|--------|------|------|-----|--------|------------|----------|--------|
| **SRS** | C++ | ✅ | ✅ | ✅(5.0+) | ✅ | 中 | 国产首选，文档中文，社区活跃 |
| **MediaMTX** | Go | ✅ | ✅ | ✅ | ✅ | 低 | 单二进制，配置极简，推荐入门 |
| **Nginx-RTMP** | C | ✅ | ❌ | ❌ | ✅ | 低 | 老牌稳定，但已停止维护 |
| **Ant Media** | Java | ✅ | ❌ | ✅ | ✅ | 中 | 商业化，社区版够用 |
| **OvenMediaEngine** | C++ | ✅ | ✅ | ✅ | ✅ | 中 | 韩国出品，LL-HLS 强 |
| **Owncast** | Go | ✅ | ❌ | ❌ | ✅ | 低 | 只想一个人开播，开箱即用 |

**结论**：
- 想快速跑通：**MediaMTX**（一个二进制文件，YAML 配置）。
- 想生产可用、需要集群和中文文档：**SRS**。
- 个人主播、不想碰运维：**Owncast**。

---

## 四、架构设计：从推流到分发的完整链路

```
┌─────────┐   RTMP/SRT    ┌───────────────┐   FFmpeg转码   ┌──────────────┐
│  OBS     │ ───────────▶ │  入口服务器    │ ────────────▶ │  转码节点     │
│ 手机/摄像头│              │ (SRS ingest)  │               │  720p/480p   │
└─────────┘               └───────┬───────┘               └──────┬───────┘
                                  │ 原始流                        │ 多码率
                                  ▼                               ▼
                          ┌───────────────┐               ┌──────────────┐
                          │  录制/截图     │               │  分发服务器   │
                          │ (存对象存储)   │               │ (HLS/LL-HLS) │
                          └───────────────┘               └──────┬───────┘
                                                                  │
                              ┌───────────────────────────────────┼──────────────┐
                              ▼                                   ▼              ▼
                       ┌────────────┐                     ┌────────────┐  ┌────────────┐
                       │ 观众(国内) │                     │ 观众(海外) │  │ 回看/点播  │
                       └────────────┘                     └────────────┘  └────────────┘
```

### 4.1 分层原则

1. **入口层**只负责收流，不转码（CPU 留给转码节点）。
2. **转码层**按需生成多档码率（720p + 480p + 360p），移动端弱网自动降档。
3. **分发层**无状态，可水平复制，配合 DNS 轮询或 CDN 回源。
4. **存储层**用于录制回看，冷热分离（近期 SSD，历史转对象存储）。

### 4.2 一台上行、多台下行的合理性

推流是**单点**（路数有限、上行带宽有限），观众是**可扩展**的（下行无状态）。所以：
- **入口/转码放高上行、高 CPU 的机器**（如 [VPSVIP](https://vpsvip.net) 香港/日本优化线路）。
- **分发放带宽便宜的机器**或直接接 CDN。

---

## 五、部署实战：SRS + Docker Compose 一步到位

### 5.1 环境准备

```bash
# Ubuntu 22.04 / Debian 12
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# 重新登录使 docker 组生效
```

### 5.2 SRS docker-compose.yml

```yaml
version: "3.8"
services:
  srs:
    image: ossrs/srs:5
    container_name: srs
    restart: always
    ports:
      - "1935:1935"      # RTMP
      - "1985:1985"      # HTTP API
      - "8080:8080"      # HLS / HTTP-FLV
      - "8088:8088"      # WebRTC 信令/媒体
      - "8000:8000/udp"  # WebRTC UDP
      - "10080:10080/udp" # SRT
    volumes:
      - ./srs.conf:/usr/local/srs/conf/srs.conf
      - ./objs:/usr/local/srs/objs
    command: ./objs/srs -c conf/srs.conf
```

### 5.3 srs.conf 关键配置（含多码率与 HLS）

```
listen              1935;
max_connections     1000;
srs_log_tank        console;

http_server {
    enabled         on;
    listen          8080;
    dir             ./objs/nginx/html;
}

http_api {
    enabled         on;
    listen          1985;
}

vhost __defaultVhost__ {
    # 低延迟 HLS
    hls {
        enabled         on;
        hls_fragment    2;
        hls_window      12;
        hls_path        ./objs/nginx/html;
        hls_m3u8_file   [app]/[stream].m3u8;
        hls_ts_file     [app]/[stream]-[seq].ts;
    }

    # HTTP-FLV：延迟 1-3 秒，浏览器可播
    http_remux {
        enabled     on;
        mount       [vhost]/[app]/[stream].flv;
    }

    # WebRTC 低延迟
    rtc {
        enabled     on;
        rtmp_to_rtc on;
        rtc_to_rtmp off;
    }

    # SRT 推流
    srt_server {
        enabled on;
        listen 10080;
        maxbw 1000000000;
    }

    # 转码为多档码率
    transcode {
        enabled     on;
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg;
        engine sd720 {
            enabled     on;
            vfilter {
                vf      "scale=1280:720";
            }
            vcodec      libx264;
            vbitrate    2000;
            vfps        30;
            acodec      libfdk_aac;
            abitrate    96;
            asample_rate 44100;
            output      rtmp://127.0.0.1/[app]/[stream]_720;
        }
    }
}
```

### 5.4 启动并验证

```bash
docker compose up -d
docker compose logs -f srs

# 用 ffmpeg 模拟一路推流测试
ffmpeg -re -f lavfi -i testsrc=size=1280x720:rate=30 \
       -f lavfi -i sine=frequency=1000 \
       -c:v libx264 -preset veryfast -b:v 2000k \
       -c:a aac -b:a 96k \
       -f flv rtmp://你的IP/live/test
```

打开 `http://你的IP:8080/live/test.m3u8` 即可播放。

---

## 六、FFmpeg：转码、水印、录制、截图

### 6.1 常用转码参数（H.264 + AAC，兼容性最好）

```bash
ffmpeg -i input.flv \
  -c:v libx264 -preset veryfast -tune zerolatency \
  -profile:v main -level 4.0 -g 60 \
  -b:v 2000k -maxrate 2200k -bufsize 4000k \
  -c:a aac -b:a 128k -ar 44100 \
  -f flv rtmp://127.0.0.1/live/out
```

关键参数解释：
- `-preset veryfast`：速度与压缩率平衡，直播首选。
- `-tune zerolatency`：关闭 B 帧缓冲，显著降低编码延迟。
- `-g 60`：关键帧间隔 = 2 秒（30fps），分片对齐更顺滑。

### 6.2 硬件转码（有 GPU 时）

```bash
# NVIDIA NVENC
ffmpeg -hwaccel cuda -i input.flv \
  -c:v h264_nvenc -preset p4 -b:v 2000k \
  -c:a aac -b:a 128k -f flv rtmp://127.0.0.1/live/out

# Intel QuickSync
ffmpeg -hwaccel qsv -i input.flv \
  -c:v h264_qsv -b:v 2000k -c:a aac -f flv rtmp://127.0.0.1/live/out
```

> 一台纯 CPU VPS 同时转 3 路 720p 基本是上限；GPU 机器可几十路。**先算 CPU，再谈并发。**

### 6.3 水印

```bash
ffmpeg -i input.flv -i logo.png \
  -filter_complex "overlay=W-w-20:H-h-20" \
  -c:v libx264 -preset veryfast -c:a copy \
  -f flv rtmp://127.0.0.1/live/out
```

### 6.4 录制与截图

```bash
# 录制为分段 mp4（每 10 分钟一段）
ffmpeg -i rtmp://127.0.0.1/live/test \
  -c copy -f segment -segment_time 600 \
  -reset_timestamps 1 /data/rec/test_%03d.mp4

# 每 30 秒截一张封面
ffmpeg -i rtmp://127.0.0.1/live/test \
  -vf fps=1/30 -q:v 3 /data/shot/test_%03d.jpg
```

---

## 七、低延迟方案：LL-HLS 与 WebRTC

### 7.1 LL-HLS 原理与调优

普通 HLS 延迟高的根因是「分片 6 秒 + 播放器缓冲 3 片」。LL-HLS 通过 **部分分片（Partial Segment）** 与 **阻塞式播放列表请求** 把端到端延迟压到 2–5 秒。

调优三要素：
1. `hls_fragment` 降到 **1–2 秒**；
2. `hls_window` 保持 **6–12 秒**（太小易卡）；
3. 播放器开启低延迟模式（hls.js `lowLatencyMode: true`）。

### 7.2 WebRTC 播放示例（浏览器）

```html
<!DOCTYPE html>
<html>
<body>
  <video id="v" autoplay playsinline muted controls style="width:640px"></video>
  <script src="https://cdn.jsdelivr.net/npm/srs.sdk.js"></script>
  <script>
    var sdk = new SrsRtcWhipWhepAsync();
    var video = document.getElementById('v');
    // WHEP 拉流地址，SRS 5.0 支持
    sdk.play('http://你的IP:1985/rtc/v1/whep/?app=live&stream=test')
       .then(function (session) {
         video.srcObject = session.stream;
       });
  </script>
</body>
</html>
```

> WebRTC 的代价：每个观众都要在服务端建立一条独立会话，**单机承载观众数约为 HLS 的 1/10 ~ 1/20**。大规模场景请用「HLS 为主 + WebRTC 只给需求交互的少数用户」。

---

## 八、鉴权、防盗链与内容保护

公网直播最怕被「白嫖」——别人把你的播放地址嵌到自己的网站上。三层防护：

### 8.1 推流鉴权（防止陌生人推流）

在 SRS 的 `http_hooks` 中挂一个校验接口：

```
vhost __defaultVhost__ {
    http_hooks {
        enabled     on;
        on_publish  http://127.0.0.1:9000/on_publish;
    }
}
```

接口返回 `{"code":0}` 才允许推流，否则拒绝。推流地址携带 `?token=xxx`，服务端校验时效与签名。

### 8.2 播放防盗链（Nginx 反向代理 + Referer/Token）

```nginx
location /live/ {
    valid_referers none blocked yourdomain.com *.yourdomain.com;
    if ($invalid_referer) { return 403; }

    # 简易时效签名：?sign=md5(stream+expire+secret)&expire=...
    set $expire $arg_expire;
    if ($arg_expire = "") { return 403; }
    if ($arg_expire < $time_iso8601) { return 403; }

    proxy_pass http://127.0.0.1:8080;
}
```

### 8.3 CDN 级 Token 鉴权

接入 CDN 时，用 CDN 提供的「URL 鉴权」功能（Type-A/Type-B），密钥只在服务端保存，播放地址带签名与过期时间。

---

## 九、分发扩容：单机 → 边缘集群

| 阶段 | 并发观众 | 架构 | 成本量级 |
|------|----------|------|----------|
| 起步 | < 100 | 单台 VPS（推流+转码+分发） | 1 台 |
| 成长 | 100–1000 | 入口/转码 + 1 台分发 | 2–3 台 |
| 规模 | 1000–10000 | 入口/转码 + N 台分发 + DNS 轮询 | 5–10 台 |
| 大促 | > 10000 | 接 CDN 回源，原点只保留转码 | VPS + CDN 流量费 |

### 9.1 DNS 轮询分发

```
live.yourdomain.com  A  分发节点1
live.yourdomain.com  A  分发节点2
live.yourdomain.com  A  分发节点3
```

### 9.2 边缘回源

边缘节点用 Nginx 反向代理回源，命中缓存直接返回（省回源带宽）：

```nginx
proxy_cache_path /data/cache levels=1:2 keys_zone=hls:100m inactive=1h max_size=50g;
server {
    listen 80;
    location /live/ {
        proxy_cache hls;
        proxy_cache_valid 200 5s;
        proxy_cache_use_stale updating;
        proxy_pass http://origin:8080/live/;
    }
}
```

---

## 十、监控、压测与容量规划

### 10.1 关键指标

| 指标 | 含义 | 健康值 |
|------|------|--------|
| 推流帧率 | 编码是否掉帧 | ≥ 目标帧率 95% |
| 上行码率 | 网络是否稳定 | 波动 < ±10% |
| CPU iowait | 磁盘是否瓶颈 | < 10% |
| 分发带宽 | 是否接近上限 | < 峰值 80% |
| 首帧时间 | 用户体验 | < 2s |
| 卡顿率 | 播放流畅度 | < 1% |

### 10.2 一条压测命令

```bash
# 模拟 50 路并发生成拉流（测分发节点压力）
seq 1 50 | xargs -P 50 -I{} ffmpeg -hide_banner -loglevel error \
  -i http://origin/live/test.m3u8 -t 120 -f null -
```

### 10.3 容量估算公式

```
需要的上行带宽 = 推流码率 × 推流路数 × 1.2（冗余）
需要的下行带宽 = 平均码率 × 并发观众数 × 1.3（冗余）
转码 CPU 需求  = 每路 720p 约 1.5–2 核（libx264 veryfast）
```

> 举例：单机 5 路 720p 推流、200 并发观众、平均 1.2Mbps，则：
> 上行 ≈ 5 × 2Mbps × 1.2 = 12Mbps；下行 ≈ 200 × 1.2Mbps × 1.3 = 312Mbps；转码 ≈ 8–10 核。
> 这时一台机器必然吃紧，**必须拆成「转码机 + 分发机」**。

---

## 十一、成本核算：自建 vs 云直播 SDK

| 项目 | 自建 VPS 方案 | 云厂商直播 SDK |
|------|---------------|----------------|
| 固定成本 | 2–5 台 VPS / 月 | 几乎为 0（按量） |
| 转码费 | 已含在 CPU 里 | 按分钟计费，很贵 |
| 带宽费 | 便宜（尤其优化线路套餐） | 大促时飙升 |
| 灵活度 | 完全可控 | 受限于平台 |
| 运维复杂度 | 需要会 Linux/Docker | 开箱即用 |
| 适合 | 有技术、流量稳定 | 突发大流量、不想运维 |

**结论**：流量稳定且有自己的技术栈 → 自建更省；流量突发、项目早期 → 用云 SDK 试水。很多团队的终局是「**自建转码 + CDN 分发**」的混合模式。

---

## 十二、常见问题 FAQ

**Q1：VPS 能承载多少观众？**
A：取决于码率与带宽。经验值：100Mbps 上行、1Mbps 码率，理论上限约 100 人，但为留冗余建议按 60–70 人算。做直播务必选**带宽够大、不限速**的套餐。

**Q2：为什么观众总是卡顿？**
A：按顺序排查——① 推流端上行是否抖动；② 播放器缓冲是否过小；③ 分发带宽是否跑满；④ 分片时长是否过长；⑤ 是否被运营商 QoS。90% 的卡顿出在推流端上行。

**Q3：RTMP 推流一直失败？**
A：检查端口 1935 是否被防火墙拦住；OBS 的「串流密钥」是否带上了正确路径；服务端 `on_publish` 校验是否返回非 0。

**Q4：HLS 延迟为什么降不下来？**
A：先把 `hls_fragment` 改成 1–2 秒，并缩短播放器缓冲。若还不行，说明你用的是普通 HLS，请改用 LL-HLS 或 HTTP-FLV。

**Q5：需要公网 IP 或备案吗？**
A：做公网直播，国内机房通常需要备案；用香港/海外优化线路（如 [VPSVIP](https://vpsvip.net) 香港/日本节点）可免备案，但要注意合规使用。

**Q6：一台上行机器够吗？**
A：如果只是 1–2 路推流，够；如果要多路推流 + 转码 + 分发，建议拆分。

**Q7：录制文件太大怎么办？**
A：用 `-f segment` 分段，配合定时任务把老片段转码压缩或上传对象存储，本地只留最近 24 小时。

**Q8：WebRTC 和 HLS 能共存吗？**
A：可以。SRS 5.0 支持 `rtmp_to_rtc`，同一路流既产 HLS 又产 WebRTC，按用户需求分发。

---

## 十三、相关资源

- [VPSVIP 官网](https://vpsvip.net) —— 亚太优化线路 VPS，适合推流入口与转码节点
- [ClashVIP](https://clashvip.net) —— 网络与节点相关资源
- [nav.clashvip.net](https://nav.clashvip.net) —— 导航与工具集合
- [clashhub.net](https://clashhub.net) —— 教程与文档
- [bbs.clashhub.net](https://bbs.clashhub.net) —— 社区讨论
- [clash-for-windows.net](https://clash-for-windows.net) —— 客户端下载
- [SRS 官方文档](https://ossrs.net) —— 中文流媒体服务器文档
- [FFmpeg 官方文档](https://ffmpeg.org/documentation.html)
- [OBS Studio](https://obsproject.com)
- [hls.js](https://github.com/video-dev/hls.js)

---

## 免责声明

1. 本仓库内容仅供技术学习与参考；
2. 请遵守所在国家/地区法律法规，合法合规地使用直播与流媒体技术；
3. 请尊重版权，不要转播无授权内容；
4. 定期备份重要数据，做好服务器安全加固。

## 许可证

MIT License

---
更新时间：2026-09-13
