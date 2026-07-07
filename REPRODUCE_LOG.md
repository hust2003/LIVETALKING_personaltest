# LiveTalking MVP 复现日志

## 环境
- OS：Linux 5.15.0-113-generic (Docker container)
- GPU：NVIDIA GeForce RTX 4090, 24564 MiB
- Driver/CUDA：Driver 595.80 / CUDA 13.2（PyTorch 使用 cu128 wheel）
- Python：3.12.11（conda env: py312）
- PyTorch：2.9.1+cu128，`torch.cuda.is_available()` 为 True
- 端口：8010 已监听
- 项目 commit：`fd5cda2` feat: update CUDA version in installation instructions, add STUN server option

## 模型文件
- models/wav2lip.pth：存在，约 214.7 MB
- data/avatars/wav2lip256_avatar1：存在
- data/avatars/wav2lip256_avatar1/coords.pkl：存在
- data/avatars/wav2lip256_avatar1/full_imgs/：存在（550 帧）
- data/avatars/wav2lip256_avatar1/face_imgs/：存在

## 已阅读文件
- README.md：官方 MVP 命令为 `python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1`
- requirements.txt、app.py、config.yaml、docs/api.md
- LiveTalking_Cursor_MVP_复现指引.md

## 执行命令
```bash
# 安装依赖
cd /root/livetalking
python3 -m pip install -r requirements.txt

# 启动服务
export HF_ENDPOINT=https://hf-mirror.com
python3 app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
```

## 命令结果
- `nvidia-smi`：RTX 4090，Driver 595.80，GPU 空闲
- 依赖安装：成功，flask/aiohttp/aiortc/cv2/edge_tts/librosa 等均可导入
- 服务启动：成功，日志显示 `Using cuda for inference`、`Load checkpoint from: ./models/wav2lip.pth`、`warmup model...`
- HTTP 验证：`/index.html`、`/webrtcapi.html`、`/api/admin/config` 均返回 200
- WebRTC `/offer` + `/human` API：返回 `{"code": 0, "msg": "ok"}`
- 管理接口：`/api/admin/sessions` 可见 wav2lip 会话

## 浏览器验证
- 页面：`http://127.0.0.1:8010/index.html`
- 内网 IP：`http://10.60.182.183:8010/index.html`（需平台放行 TCP 8010 及 WebRTC UDP）
- 是否看到视频：需在浏览器手动点击「开始连接」后确认
- 是否能文本播报：API 已验证成功；浏览器连接后输入 Echo 文本确认发声
- 是否口型同步：需浏览器建立连接后人工观察
- inferfps/finalfps：需浏览器建立 WebRTC 连接后观察服务日志
- LLM 对话：未配置 `DASHSCOPE_API_KEY`，暂用 echo 模式验收

## 问题与处理
- 问题 1：conda py312 环境缺少 flask 等运行依赖，直接启动报 `ModuleNotFoundError: No module named 'flask'`
- 处理：执行 `python3 -m pip install -r requirements.txt`
- 结果：已解决，服务正常启动

## 下一步
- 服务已在后台运行，启动命令见上
- 浏览器打开 `http://127.0.0.1:8010/index.html`，点击「开始连接」
- 输入测试文本：「你好，我是中华服饰文化传承数字人，今天为你介绍旗袍的历史与审美。」，选择 Echo 复读并发送
- 观察终端日志中的 `inferfps` / `finalfps`（应 >= 25）
- 启用 LLM 对话：`export DASHSCOPE_API_KEY="你的key"` 后重启，访问 `/webrtcchat.html`
- 云服务器若 WebRTC 无画面：检查 UDP 端口是否放行，或参考 AutoDL 文档改用 `--listenport 6006`
