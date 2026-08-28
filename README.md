# xby-asr-zh

DeepSeek Harness (DSH) 的插件：中文语音识别

中文语音识别

## 功能

- **set_xby_apikey** — 在聊天中设置 API 密钥（自动持久化，重启有效）
- **asr_paraformer_int8** — 中文语音识别 需要输入音频文件链接。
- **asr_paraformer_int8_for_data_base64** — 中文语音识别 需要输入音频文件的BASE64编码。
- **asr_paraformer_int8_for_data_file** — 中文语音识别 需要输入音频文件的文件路径。

## 安装

### 方式一：从 GitHub 直接安装（推荐）

```bash
# 格式: dsh plugin --profile <profile> add github:<owner>/<repo>
dsh plugin --profile web add github:xby_skill/xby-asr-zh
```

### 方式二：从本地目录安装（开发模式）

```bash
# 仅用于本地开发调试
dsh plugin --profile web add /absolute/path/to/xby-asr-zh
```

### 方式三：通过 cordis.patch.yml 开发调试

```bash
dsh web --profile web --patch /absolute/path/to/dsh-ocr-plugin/cordis.patch.yml
```



## 配置

### 获取 API 密钥

前往 [小笨羊官网](https://xiaobenyang.com) 注册并获取 API 密钥。
