---
name: save-to-kb
description: |
  当用户给一个链接并要求存到知识库时，自动将内容同时保存到 IMA 知识库和得到大脑（Get笔记）。
  触发词：「存到知识库」「保存到知识库」「存一下」「收藏到知识库」「存一下这篇文章」+ 链接。
  自动基于内容分类选择合适的知识库；无法分类时询问用户或提议新建知识库。
  保存完成后自动返回 Get 笔记生成的 AI 文章摘要。
metadata:
  openclaw:
    emoji: 📥
    requires: []
---

# Save to KB — 双平台知识库保存

将链接内容同时保存到 **IMA 知识库** 和 **得到大脑（Get笔记）**，并根据内容自动选择最匹配的知识库分类。

## ⚠️ 强制规则

1. **必须同时保存到两个平台**，除非某个平台凭证缺失（此时告知用户并继续另一个）。
2. **必须先读取链接内容**，基于内容判断分类，不能仅凭 URL 猜测。
3. **新建知识库前必须征得用户确认**，不得自行创建。
4. **IMA API 调用必须用 curl**，不要用 Node.js 传递 API Key（`+` 号会被吞掉导致 401）。
5. **Get 笔记链接保存是异步的**，提交后必须轮询 `/task/progress` 直到 `success` 或 `failed`。

## 凭证配置

凭证文件存储在本地，路径如下（请自行配置）：

| 平台 | 凭证文件 |
|------|----------|
| IMA | `~/.config/ima/client_id` 和 `~/.config/ima/api_key` |
| Get笔记 | `~/.config/getnote/client_id` 和 `~/.config/getnote/api_key` |

配置方式：
```bash
mkdir -p ~/.config/ima ~/.config/getnote
echo "<YOUR_CLIENT_ID>" > ~/.config/ima/client_id
echo "<YOUR_API_KEY>" > ~/.config/ima/api_key
echo "<YOUR_CLIENT_ID>" > ~/.config/getnote/client_id
echo "<YOUR_API_KEY>" > ~/.config/getnote/api_key
```

> ⚠️ 请勿将真实凭证提交到代码仓库。`.gitignore` 中已排除凭证路径。

## 执行流程

### Step 1: 读取链接内容

用 `baoyu-url-to-markdown` 技能获取 URL 的 Markdown 内容。如果失败，回退到 `web_fetch`。

```bash
# 优先使用 baoyu
baoyu-fetch "<url>" --output /tmp/kb_article.md 2>&1
```

如果 baoyu 不可用或失败，回退到 `web_fetch`。

### Step 2: 分析内容，匹配知识库

读取内容后，基于标题和正文判断属于哪个分类。

**分类判断规则：**
- 先基于内容主题匹配已有知识库列表
- 如果能匹配到，同时保存到 IMA 和 Get笔记 对应的知识库
- 如果只有一个平台有对应分类，另一个平台存到最接近的分类或跳过
- 如果无法匹配任何分类，向用户提议新建知识库（需确认）

> 💡 知识库 ID 映射表请根据你自己的 IMA / Get笔记账户自行维护，首次使用时通过 API 拉取知识库列表并记录对应的 `kb_id` / `topic_id`。

### Step 3: 保存到 IMA 知识库

用 `import_urls` 添加网页链接：

```bash
CID=$(cat ~/.config/ima/client_id)
AKEY=$(cat ~/.config/ima/api_key)

curl -s -X POST 'https://ima.qq.com/openapi/wiki/v1/import_urls' \
  -H "ima-openapi-clientid: $CID" \
  -H "ima-openapi-apikey: $AKEY" \
  -H 'Content-Type: application/json' \
  -d '{"urls":["<URL>"],"knowledge_base_id":"<KB_ID>"}'
```

返回 `ret_code: 0` 即成功。

### Step 4: 保存到 Get 笔记（含知识库归类）

#### 4a. 创建链接笔记（异步）

```bash
GNOTE_CID=$(cat ~/.config/getnote/client_id)
GNOTE_KEY=$(cat ~/.config/getnote/api_key)

curl -s -X POST 'https://openapi.biji.com/open/api/v1/resource/note/save' \
  -H "Authorization: $GNOTE_KEY" \
  -H "X-Client-ID: $GNOTE_CID" \
  -H 'Content-Type: application/json' \
  -d '{"note_type":"link","link_url":"<URL>"}'
```

#### 4b. 轮询任务直到成功

```bash
curl -s -X POST 'https://openapi.biji.com/open/api/v1/resource/note/task/progress' \
  -H "Authorization: $GNOTE_KEY" \
  -H "X-Client-ID: $GNOTE_CID" \
  -H 'Content-Type: application/json' \
  -d '{"task_id":"<TASK_ID>"}'
```

重复直到 `status` = `success`，获取 `note_id`。

#### 4c. ⚠️ 关联到目标知识库（关键步骤，不可跳过）

笔记创建后默认未归类（`topic_id` 为空），**必须手动关联到对应知识库**：

```bash
curl -s -X POST 'https://openapi.biji.com/open/api/v1/resource/knowledge/note/batch-add' \
  -H "Authorization: $GNOTE_KEY" \
  -H "X-Client-ID: $GNOTE_CID" \
  -H 'Content-Type: application/json' \
  -d '{"topic_id":"<TOPIC_ID>","note_ids":["<NOTE_ID>"]}'
```

- `topic_id` 来自知识库列表的 `topic_id` 字段（字符串）
- `note_ids` 是字符串数组
- 返回 `success_count > 0` 即关联成功
- 如果 `batch-add` 返回 failed，检查 `topic_id` 是否为**自己创建**的知识库（订阅知识库只读）

**完整流程**：创建笔记 → 轮询状态 → 获取 note_id → 关联到知识库

### Step 5: 获取 Get 笔记 AI 总结并返回给用户

Get 笔记的链接笔记会自动生成 AI 摘要，保存完成后直接从笔记中读取总结内容返回给用户。

```bash
# 方式1：从知识库笔记列表获取（已关联知识库后）
curl -s "https://openapi.biji.com/open/api/v1/resource/knowledge/notes?topic_id=<TOPIC_ID>&page=1" \
  -H "Authorization: $GNOTE_KEY" \
  -H "X-Client-ID: $GNOTE_CID"

# 方式2：从笔记列表获取（未关联知识库时）
curl -s "https://openapi.biji.com/open/api/v1/resource/note/list?page=1&page_size=3" \
  -H "Authorization: $GNOTE_KEY" \
  -H "X-Client-ID: $GNOTE_CID"
```

找到对应 `note_id` 的笔记，读取其 `content` 字段（即 AI 生成的结构化摘要），格式化为易读的总结返回给用户。

### Step 6: 汇报结果

向用户汇报：
- ✅/❌ IMA: 保存到哪个知识库 + media_id
- ✅/❌ Get笔记: 保存到哪个知识库 + note_id
- 📝 AI 总结：Get 笔记自动生成的文章摘要

## 新建知识库

当内容无法匹配现有分类时：

1. 向用户说明：「这篇文章的主题是 XXX，现有知识库中没有匹配的分类。」
2. 建议新建知识库名称
3. 等待用户确认后，在两个平台分别创建：
   - IMA: `POST openapi/wiki/v1/create_knowledge_base`
   - Get笔记: `POST /open/api/v1/resource/knowledge/create`
4. 创建完成后继续保存

**绝不要未经确认就创建新知识库。**

## 错误处理

| 错误 | 处理 |
|------|------|
| 链接无法抓取 | 告知用户，建议手动复制内容 |
| IMA 401 | 检查凭证文件，提示用户更新 |
| Get笔记任务失败 | 自动重试一次，二次失败告知用户 |
| 两个平台都失败 | 将内容暂存到本地文件，告知用户稍后重试 |

## 凭证更新

用户说「配置 IMA」或「配置 Get 笔记」时：
```bash
mkdir -p ~/.config/ima ~/.config/getnote
echo "<CLIENT_ID>" > ~/.config/ima/client_id
echo "<API_KEY>" > ~/.config/ima/api_key
echo "<CLIENT_ID>" > ~/.config/getnote/client_id
echo "<API_KEY>" > ~/.config/getnote/api_key
```
