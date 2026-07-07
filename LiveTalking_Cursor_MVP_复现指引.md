# LiveTalking 数字人实时对话 MVP 复现指引

给 Cursor 使用：先跑通“看得见、说得出、能对话”的最小可行版本。  
版本：2026-07-06  
目标项目：https://github.com/lipku/LiveTalking

> 本阶段只做实时数字人演示：预置 Wav2Lip 形象 + WebRTC 页面 + 文本播报/LLM 对话。暂不做 3D 服装模型、发型体系、配饰库、声音克隆、动作库、定制形象训练。

## 1. 本阶段交付

| 交付项 | 验收方式 | 是否必须 |
|---|---|---|
| 预置数字人 WebRTC 页面可打开 | 浏览器访问 `/index.html` 或 `/webrtcapi.html`，能连接并显示画面 | 必须 |
| 文本驱动口型同步播报 | 输入一句中文，数字人发声并同步口型 | 必须 |
| 实时性能检查 | 后端日志 `inferfps`、`finalfps` 接近或高于 25 | 必须 |
| LLM 对话模式 | 配置 `DASHSCOPE_API_KEY` 后，chat 页面能问答 | 可选但建议 |
| 复现日志 | 生成 `REPRODUCE_LOG.md`，记录环境、命令、截图/问题 | 必须 |

## 2. 直接复制给 Cursor 的任务提示词

```text
你是我的复现工程师。请在当前机器复现 https://github.com/lipku/LiveTalking 的最小可运行版本，目标是“先让我看到数字人实时对话”。

范围：
1. 只做 MVP：预置 Wav2Lip 数字人 + WebRTC 浏览器页面 + 文本驱动数字人说话。
2. 如果我提供 DASHSCOPE_API_KEY，再启用 chat/LLM 对话页面；没提供 key 时先用 echo 播报验证。
3. 暂时不要做：自定义 3D 形象、服装建模、发型、配饰、声音克隆、动作编排、MuseTalk、ER-NeRF、直播推流、复杂前端改版。

请按以下原则执行：
- 先读 README、docs、requirements.txt、app.py、config.py、web 页面，不要盲目修改。
- 每执行一步，在 REPRODUCE_LOG.md 中记录：时间、命令、结果、报错、下一步。
- 先检查 GPU/CUDA/Python/Conda/端口，再安装依赖。
- 优先用官方推荐的 Wav2Lip 预置模型和 avatar：models/wav2lip.pth 与 data/avatars/wav2lip256_avatar1。
- 启动命令优先：python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
- 验收页面优先打开：http://127.0.0.1:8010/index.html；如果没有效果，再试 /webrtcapi.html。
- 如果在云服务器上，请确认 TCP 8010 和 WebRTC 所需 UDP 端口可达；如果 UDP 被限制，先说明原因，不要乱改代码。

请最终给我：
1. 成功运行的启动命令。
2. 浏览器访问地址。
3. 我应该点击/输入什么来验证。
4. 是否已经实现：看到画面、文本播报、口型同步、LLM 对话。
5. 当前遗留问题和下一步建议。
```

## 3. 推荐环境与边界

- 操作系统：Ubuntu 22.04 或可用 Linux GPU 环境。
- GPU：优先 NVIDIA RTX 3060 及以上。
- Python：官方 README 当前示例使用 Python 3.12。
- 端口：WebRTC P2P 需要 TCP 8010；云服务器通常还需要放行 UDP 端口。
- 首选模型：Wav2Lip 256 预置 avatar，先求稳定复现，再考虑 MuseTalk 或定制形象。

## 4. 源码安装路线

### 4.1 环境检查

```bash
nvidia-smi
which conda || echo "conda not found"
python --version
uname -a
ss -lntup | grep 8010 || true
```

若 `nvidia-smi` 不存在或 `torch.cuda.is_available()` 为 False，先解决 GPU 驱动/容器 GPU 透传问题。

### 4.2 克隆项目与安装依赖

```bash
git clone https://github.com/lipku/LiveTalking.git
cd LiveTalking

conda create -n livetalking python=3.12 -y
conda activate livetalking

pip install torch==2.9.1 torchvision==0.24.1 torchaudio==2.9.1 --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt

python - <<'PY'
import torch
print('CUDA available:', torch.cuda.is_available())
print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'None')
PY
```

### 4.3 放置 Wav2Lip 模型和预置 avatar

```text
LiveTalking/
├── models/
│   └── wav2lip.pth                  # 由 wav2lip256.pth 重命名而来
└── data/
    └── avatars/
        └── wav2lip256_avatar1/      # 由 wav2lip256_avatar1.tar.gz 解压复制而来
```

如果启动时报缺少 `s3fd.pth`，再把 `s3fd.pth` 放到 `wav2lip/face_detection/detection/sfd/s3fd.pth`。

```bash
ls -lh models/wav2lip.pth
find data/avatars/wav2lip256_avatar1 -maxdepth 2 -type f | head
```

### 4.4 启动服务

```bash
export HF_ENDPOINT=https://hf-mirror.com
python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
```

浏览器访问：

- 本机：`http://127.0.0.1:8010/index.html`
- 服务器：`http://服务器公网IP:8010/index.html`
- 如果当前版本页面不同，再试：`/webrtcapi.html`

页面操作：点击“开始连接/Start”，等数字人画面出现；输入“你好，请介绍一下中华服饰文化”，提交。

### 4.5 可选：启用 LLM 对话模式

```bash
export DASHSCOPE_API_KEY="你的 DashScope API Key"
python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
```

常见页面：

- `http://服务器公网IP:8010/webrtcchat.html`
- `http://服务器公网IP:8010/dashboard.html`

无 API Key 时，先用 echo 播报验收。

## 5. Docker 快速路线

```bash
docker run --gpus all -it --network=host --rm registry.cn-zhangjiakou.aliyuncs.com/codewithgpu3/lipku-livetalking:toza2irpHZ

cd /root/livetalking
git pull
python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
```

Docker 路线仍可能需要补齐模型文件。

## 6. 验收测试

- 文本播报：输入“你好，我是中华服饰文化传承数字人，今天为你介绍旗袍的历史与审美。”
- 对话测试：输入“请用 30 秒介绍苏绣旗袍的特点。”
- 打断测试：数字人说长句时再次提交短句，确认 interrupt/页面打断功能是否生效。
- 性能测试：观察 `inferfps` / `finalfps`。
- 浏览器测试：Chrome/Edge 打开控制台查看 WebRTC 或 fetch 报错。

## 7. 常见问题

| 现象 | 可能原因 | 处理方向 |
|---|---|---|
| 页面打不开 | 服务未启动、8010 未监听、防火墙未放行 | 先 curl 本机，再查安全组 |
| 页面打开但无视频 | WebRTC UDP 被云平台拦截、浏览器不安全来源限制 | 本机测试或换支持 UDP 的云；必要时走 SRS/rtcpush |
| 启动报模型不存在 | `wav2lip.pth` 或 avatar 路径不对 | 检查文件名和目录 |
| `torch.cuda` 为 False | 未装 GPU 版 PyTorch、驱动不匹配、Docker 没透传 GPU | 重装匹配 CUDA wheel；docker 加 `--gpus all` |
| 数字人不说话 | TTS 网络失败或页面未获得 session | 看后端日志和浏览器 console；先用 echo 短句 |
| 卡顿严重 | GPU 性能不足、batch_size 不合适、云 CPU 压缩瓶颈 | 降低并发；先只开一个页面；调整 batch_size |
| chat 无回复 | 未配置 `DASHSCOPE_API_KEY` 或 LLM 接口失败 | 先做 echo 验收；再检查 `llm.py` 和环境变量 |

## 8. 暂时不要做

- 不要一开始就训练/生成自定义 avatar。
- 不要做 3D 服装、材质球、配饰模型、发型体系。
- 不要先接声音克隆、CosyVoice/GPT-SoVITS。
- 不要先改前端 UI。
- 不要同时打开多并发。

## 9. REPRODUCE_LOG.md 模板

```markdown
# LiveTalking MVP 复现日志

## 环境
- OS：
- GPU：
- Driver/CUDA：
- Python：
- Conda env：livetalking
- 项目 commit：

## 模型文件
- models/wav2lip.pth：存在/不存在
- data/avatars/wav2lip256_avatar1：存在/不存在

## 执行命令
```bash
python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
```

## 浏览器验证
- 页面：
- 是否看到视频：是/否
- 是否能文本播报：是/否
- 是否口型同步：是/否
- inferfps/finalfps：

## 问题与处理
- 问题 1：
- 处理：
- 结果：

## 下一步
- 接入 LLM chat / 麦克风 ASR / 自定义形象 / 动作编排
```

## 10. 参考来源

- LiveTalking GitHub README：https://github.com/lipku/LiveTalking
- LiveTalking Quick Start：https://doc.livetalking.ai/docs/quickstart/
- LiveTalking Usage：https://livetalking-doc.readthedocs.io/en/latest/usage.html
- LiveTalking API：https://doc.livetalking.ai/docs/api/
- LiveTalking Docker：https://doc.livetalking.ai/docs/docker/
