# 换掉语音后端：用 GENIE 跑 v2ProPlus（附实测）

> **身份说明**：我不是这些项目的作者，只是把它们串起来用的人。GENIE 是 [High-Logic/Genie-TTS](https://github.com/High-Logic/Genie-TTS)，GPT-SoVITS 是 [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)。写错了算我的，好用的是他们的。

> **这份是迁移记录，不是安装包。** 全部路径都按我自己机器写（`D:\AI\...`），照抄一定失败——读的是「为什么这样接」和「哪里会炸」，然后在你机器上重做一遍。

这篇讲一件事：**QQ 语音条的后端，从 GPT-SoVITS-CPUFast（纯 PyTorch）换成了 GENIE（ONNX Runtime）。**

---

## 一、先把问题问对：换后端是为了什么

换之前我以为是为了速度，实测之后发现不是。

原后端（GPT-SoVITS-CPUFast + torch 2.14 CPU）在 6 核 AVX-512 机器上，48 字长句 **5.2 秒出 11 秒音频（RTF 0.474）**。GENIE 同样一句要 **5.7–6.2 秒**。也就是说：**长句 GENIE 更慢**。

真正的收益在两处，跟速度无关：

| 场景 | 原后端 | GENIE |
|---|---|---|
| 14 字短句（QQ 里最常见） | RTF 0.631 | RTF 0.583（略快） |
| 同一参考音的输出干净度 | 跟参考音走，差的时候沙 | 同样跟参考音走，但咬字更顺 |
| 官方角色底座（菲比等） | 拿不到 | 直接用官方 ONNX 权重 |

所以换的理由是**音色和短句**，不是「快 2 倍」。任何宣称 ONNX 一定更快的说法，在长句 + 批处理场景下都是假的——原因见第五节。

### 不换的理由（什么时候该留在原后端）

- 你要跨语言：原后端支持 `prompt_lang=ja` + `text_lang=zh`（日语参考音说中文），**GENIE 做不到**，它只有一个 `language` 参数。
- 你要调采样：`temperature / top_k / top_p / repetition_penalty / speed_factor` 在 GENIE 里**全部无效**，这些是烘焙进 ONNX 图的。
- 你的句子普遍很长：原后端的 `batch_size=8 + parallel_infer` 会把 cut5 切出来的 5–8 段一次批处理，GENIE 是单 worker 逐句串行。

---

## 二、GENIE 是什么，它到底存了什么

GENIE 是 CPU 专用的轻量推理引擎，把 GPT-SoVITS 的模型转成 5 张 ONNX 图 + fp16 权重：

| 文件 | 作用 |
|---|---|
| `t2s_encoder_fp32.onnx` + `t2s_encoder_fp32.bin` | 文本 → 语义 token 的编码器 |
| `t2s_first_stage_decoder_fp32.onnx` | 自回归第一步 |
| `t2s_stage_decoder_fp32.onnx` | 自回归后续 500 步 |
| `prompt_encoder_fp32.onnx` + `prompt_encoder_fp16.bin` | 参考音 → 音色 embedding |
| `vits_fp32.onnx` + `vits_fp16.bin` | 声码器（波形） |

**注意 fp16 只是磁盘压缩**：加载时 `np.fromfile(dtype=np.float16) → astype(np.float32)`，计算全程 fp32，所以它既不省算力也不掉精度。把它当「模型变小了」理解就对了。

自回归那 500 步是 Python 循环逐次 `session.run`，每步都要重新组装 input_feed —— 这是 GENIE 长句慢的直接原因。

---

## 三、部署四步

### 1. 独立 venv

不要装进原后端的 venv。GENIE 自己 pin `onnxruntime==1.22.1`，和 torch 那套混在一起容易打架。

```powershell
uv venv D:\AI\genie2\.venv --python 3.12
uv pip install --python D:\AI\genie2\.venv\Scripts\python.exe genie-tts==2.0.2 torch --index-url https://download.pytorch.org/whl/cpu
```

`torch` 只在**转换模型**时需要，跑推理时不需要。

### 2. GenieData 与模型

从 HuggingFace `High-Logic/Genie` 拉：

- `GenieData/*` —— 必需（HuBERT、speaker encoder、G2P 表）
- `GenieData(Optional)/RoBERTa/*` —— **中文质量的关键，且不在第一遍的 glob 里**

第二点害过一次：第一次只拉 `GenieData/*`，RoBERTa 缺失时 GENIE **不报错**，它走 `text_bert = np.zeros(...)` 的空特征分支，听起来就是「糊」。补上 RoBERTa（~600MB）之后才正常，代价是每句多 5–12% 时间、常驻内存多 ~1.5GB。

模型两种来源：

- **自己转**：`convert_to_onnx(torch_ckpt_path=s1v3.ckpt, torch_pth_path=s2Gv2ProPlus.pth, output_dir=...)`，12 秒转完，约 336MB。
- **用官方角色**：`CharacterModels/v2ProPlus/{feibi,mika,thirtyseven}`，每个带 `tts_models/` + `prompt_wav`。

> 官方角色的权重字节数和自转的完全一样，但 hash 不同——**是官方自己另一份底座转的**。想让菲比音色像菲比，就得用官方那份权重 + 官方参考音；自己转的底座 + 菲比参考音只能得到「带菲比味道的通用声线」。

### 3. 环境变量

```
GENIE_DATA_DIR=D:\AI\genie2\hf\GenieData
PYTHONIOENCODING=utf-8
PYTHONUTF8=1
```

`GENIE_DATA_DIR` 不设会怎样：包的 `Resources.py` 找不到数据时 **print 一句警告然后 `input()` 等确认**，在无 tty 的进程里直接 `EOFError`。

### 4. 兼容层（关键）

桥接发的是 GPT-SoVITS 的参数（`ref_audio_path / prompt_text / text_lang / speed_factor ...`），GENIE 只认 `character_name / text / save_path`。**不能直接换端口**，要写一层 shim。

`shim_9881.py` 干三件事：

1. 收 `POST /tts`，读 `text / ref_audio_path / prompt_text`，其余字段忽略。
2. 参考音变了才 `set_reference_audio()`，否则复用。
3. `genie.tts(split_sentence=False, save_path=tmp)` 生成完读文件，按 `audio/wav` 返回。

外加一个必须做的 monkeypatch：**把 onnxruntime 的线程数强制成物理核数**（见第四节坑 1）。

shim 的日志要够用，一行就够：

```text
20:45:32 tts 1.79s chars=13 bytes=197164
```

---

## 四、踩过的坑

### 1. onnxruntime 默认抓满 12 线程，比 6 线程慢

`InferenceSession` 不传 `sess_options` 时 `intra_op_num_threads=0`，ORT 自己决定。这台 6 核 12 线程的机器上它抓满 12 个，反而更慢。

实测（同一句，5 次取中位）：

| 线程 | 短句 wall | 中句 wall |
|---|---|---|
| 默认（12） | 2.65s | 2.78s |
| **6** | **1.45s** | **1.91s** |
| 4 | 1.54s | 2.57s |

修法是在 import 之后、建 session 之前 patch：

```python
_orig = ort.InferenceSession.__init__
def _patched(self, *a, **kw):
    so = kw.get("sess_options") or ort.SessionOptions()
    so.intra_op_num_threads = 6
    so.inter_op_num_threads = 1
    kw["sess_options"] = so
    return _orig(self, *a, **kw)
ort.InferenceSession.__init__ = _patched
```

### 2. 参数不生效不是 bug，是设计

`GENIE.tts()` 内部 `t2s_cpu()` 里只有 encoder → first_stage → 循环 500 次 stage_decoder，**整个函数没有 temperature/top_k/top_p/repetition_penalty**。在包里全文 grep 这些词，只命中 G2P 和 GUI。

所以：想用 `speed_factor=1.1` 这种补速度的参数，GENIE 这边一律没用。要么接受它的自然语速，要么回去用原后端。

### 3. 参考音质量直接决定输出干净度

这条跟后端无关，但最容易误判成「后端不行」。

菲比官方参考音 `zh_vo_Main_Linaxita_2_1_10_26.wav`：**4kHz 以上能量占 45.5%，8–12kHz 占 22%**——它本身是「亮/沙」的。同一个后端只换参考音：

| 参考音 | 输出峰值 | RMS | 4k+ 能量 |
|---|---|---|---|
| 官方菲比（亮） | 0.144 | 0.024 | 41.2% |
| 自己录的干净音 | 0.400 | 0.062 | 5.6% |

换后端之前先看参考音频谱，能省掉一半「为什么不清楚」的排查。

### 4. 跨语言在 GENIE 里没有

原后端可以 `prompt_lang=ja` + `text_lang=zh`，拿日语参考音说中文。GENIE 的 `language` 是单一值，参考文本和合成文本必须同语言。硬混的后果不是报错，是**句子被吞**：48 字只出 5.3 秒音频，大半没了。

### 5. 长句更慢，因为没批处理

原后端 `text_split_method=cut5` 把句子切成 5 段、`batch_size=8` `parallel_infer=True` 一次批处理；GENIE 的 `Core/TTSPlayer.py` 是 `queue.Queue` + 单个 worker 线程逐句跑。

再加上「每句都重算一次 prompt embedding」（原后端缓存），长句差距被拉开到 20–30%。

---

## 五、实测数据（6 核 AVX-512 / 32GB）

同一句 48 字：「窗边的薄荷又长高了，我把它挪到阳光更好的地方。等雨停以后，我们一起去河边走走吧，好久没一起出门了。」

| 后端 | 参考音 | 参数 | wall | 音频 | RTF |
|---|---|---|---|---|---|
| 原后端 CPUFast | 官方菲比 | speed 1.0 | 4.48s | 10.42s | 0.430 |
| 原后端 CPUFast | 官方菲比 | speed 1.1 | 5.22s | 11.00s | 0.474 |
| GENIE | 官方菲比 | 无 | 5.52s | 9.88s | 0.559 |
| GENIE + RoBERTa | 官方菲比 | 无 | 6.74s | 10.20s | 0.661 |
| GENIE + RoBERTa | 自己录的音 | 无 | 5.68s | 9.16s | 0.620 |

短句（14 字）反过来：原后端 1.79s / GENIE+RoBERTa 1.60s。

**结论**：QQ 聊天以短句为主时 GENIE 更快、咬字更顺；长句和批处理场景原后端更快。不存在「一边全面更好」。

### 顺带试过但没用的两条

| 尝试 | 结果 | 原因 |
|---|---|---|
| torch 动态 int8 量化 | 快 2.7% | t2s 主干是自定义 `T2STransformer`（裸 tensor），整个模型只有 2 个 `nn.Linear`，量化碰不到主干 |
| 把声码器 `dec` 导 ONNX | dec 快 1.16×，端到端 2.7% | parallel_infer 下 dec 被调 2 次，收益被并行摊薄 |

所以「换一个点就能快一截」在原后端的架构上基本不存在，它是 CPU 上的天花板。

---

## 六、桥接配置怎么改

`config.json` 的 `tts` 段，**只留 GENIE 认识的字段**：

```json
"tts": {
  "enabled": true,
  "baseUrl": "http://127.0.0.1:9882",
  "activeProfile": "feibi",
  "profiles": {
    "feibi": { "refAudioPath": "...\\official\\feibi\\xxx.wav", "promptText": "在此之前，请您务必继续享受旅居拉古那的时光。" },
    "user":  { "refAudioPath": "...\\refs_new\\ref_final_v1.wav", "promptText": "就是早就超过普通朋友的关系了……" }
  },
  "promptLang": "zh",
  "textLang": "zh",
  "timeoutMs": 180000,
  "cache": true,
  "loudness": "loud",
  "splitSend": true,
  "splitMaxChunks": 2
}
```

删掉 `textSplitMethod / temperature / topK / topP / speedFactor / repetitionPenalty / batchSize`——留着只会让人以为它们生效。`timeoutMs` 提到 180000，因为长句更慢。

**profiles 是保留「还能换回自己的声音」的关键**：切换只改 `activeProfile`，热生效（`getConfig()` 每轮重读文件）。

一个坑：有进程会把 `1.0` 规范化成 `1` 并改缩进，改配置时要用磁盘上的真实内容匹配，别照抄自己记忆里的格式。

---

## 七、看门狗怎么改

原来是「9881 不监听 → 隐藏拉起 `api_v2.py`」。现在是两段：

```powershell
# ③ 原后端已停用（留注释说明为什么不拉它）

# ③b GENIE 语音 shim（9882）
if (-not (Test-Port 9882)) {
  $genie = Find-ByCmd $pythonProcs '*shim_9881.py*'
  if (-not $genie) {
    Log 'GENIE shim not running; starting hidden'
    $env:GENIE_DATA_DIR = 'D:\AI\genie2\hf\GenieData'
    $env:GENIE_THREADS   = '6'
    $env:SHIM_PORT       = '9882'
    $env:PYTHONIOENCODING = 'utf-8'
    [void](Start-Hidden 'D:\AI\genie2\.venv\Scripts\python.exe' 'shim_9881.py' 'D:\AI\genie2')
  }
}
```

### 改这个脚本必须保住 BOM

真实事故：用文本编辑器（不带 BOM 的 UTF-8）重写这个 `.ps1`，PowerShell 5.1 就按 **ANSI** 去解析里面的中文注释，报一串「表达式或语句中包含意外的标记 }」——8 处，看起来像语法错误，其实是编码。

修法：读字节 → 去掉已有 BOM → 写回 `b'\xef\xbb\xbf' + content`，然后用官方 parser 验一遍：

```powershell
[System.Management.Automation.Language.Parser]::ParseFile($path, [ref]$null, [ref]$errors)
```

`$errors.Count -eq 0` 才算过。

watchdog 是 `while($true){ Invoke-Round; Start-Sleep 15 }`，**改完必须重启这个进程**才生效。

---

## 八、怎么回滚

保留原后端是最省事的回滚方案（代价是常驻 ~4GB 内存）：

1. 起 `api_v2.py -a 127.0.0.1 -p 9881`
2. `config.json` 的 `tts.baseUrl` 改回 `http://127.0.0.1:9881`
3. 把 `speedFactor / temperature / repetitionPenalty / batchSize` 这几项加回去

一分钟内完成。GENIE 那边不用删，shim 不监听就不占资源。

---

## 九、顺手做掉的清理（和这次迁移有关）

原后端旧包（`D:\AI\GPT-SoVITS\GPT-SoVITS-v2pro-20250604`，13.6GB）里有两个文件是**被别处在用的**：

- `runtime\ffmpeg.exe` → 桥接的 `ffmpegPath`、ACE 翻唱 skill、点歌 skill 都引用它
- `runtime\ffprobe.exe` → 同类

删包之前先把它们复制到固定位置（`D:\AI\bin\`），再把三处引用改过去，否则删完语音/点歌会静默失败。**删之前 grep 一遍引用**，别只看主配置。

---

## 十、如果你也想试，最短路径

1. 核对参考音频谱——亮/沙的参考音会让任何后端都难听。
2. 独立 venv 装 `genie-tts`，拉 `GenieData` **和** `GenieData(Optional)/RoBERTa`。
3. 用官方角色权重先试听，再决定要不要自己转底座。
4. 写 shim，强制 6 线程，先手动 POST 三次看 `bytes` 和耗时。
5. 桥接 `baseUrl` 指向 shim，只改 `activeProfile` 验证音色切换。
6. 短句、长句各测三次再决定换不换——**别用一次数据下结论**，GENIE 没有固定 seed，输出长度会变。
