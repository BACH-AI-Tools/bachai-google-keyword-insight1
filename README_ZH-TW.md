# Google Keyword Insight1 MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Google Keyword Insight1 API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-google_keyword_insight1`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Google Keyword Insight1 API。

- **PyPI 套件名**: `bach-google_keyword_insight1`
- **版本**: 1.0.0
- **傳輸協定**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-google_keyword_insight1
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-google_keyword_insight1 bach_google_keyword_insight1

# 或指定版本
uvx --from bach-google_keyword_insight1@latest bach_google_keyword_insight1
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-google_keyword_insight1

# 运行（命令名使用下划线）
bach_google_keyword_insight1
```

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-google_keyword_insight1": {
      "command": "uvx",
      "args": ["--from", "bach-google_keyword_insight1", "bach_google_keyword_insight1"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-google_keyword_insight1": {
      "command": "uvx",
      "args": ["--from", "bach-google_keyword_insight1", "bach_google_keyword_insight1"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `global_results_by_url`

Fetch global keyword suggestions and metrics based on a provided URL.  Parameters:  url (required): The URL for which you want global keyword suggestions. lang (required): Two digit code for language.

**端点**: `GET /globalurl/`


**参数**:

- `url` (string) *必需*: Example value: rapidapi.com

- `lang` (string) *必需*: Example value: en

- `min_search_vol` (number): The min_search_vol query parameter sets a minimum search volume threshold. It accepts an integer value, and only those keywords with a search volume equal to or greater than the specified value are included in the results.

- `intent` (string): Accepted values: informational navigational commercial transactional

- `return_intent` (string): Example value: 



---


### `global_results_by_keyword`

Retrieve global keyword suggestions and metrics by providing a keyword.  Parameters:  keyword (required): The target keyword for which you want global suggestions. lang (required): Two digit code for language.

**端点**: `GET /globalkey/`


**参数**:

- `keyword` (string) *必需*: Example value: Sustainable Living

- `lang` (string) *必需*: Example value: en

- `mode` (string): The mode query parameter allows you to specify the filtering criteria for keyword suggestions. It can take one of two values: exact or all exact- Use this mode when you need the API to return only those keyword suggestions that exactly match the searched keyword and excluding any suggestions that do not contain the exact match. all - This is the default mode, where the API returns all keyword suggestions.

- `min_search_vol` (number): The min_search_vol query parameter sets a minimum search volume threshold. It accepts an integer value, and only those keywords with a search volume equal to or greater than the specified value are included in the results.

- `intent` (string): Accepted values: informational navigational commercial transactional

- `return_intent` (string): Example value: 



---


### `keyword_research_by_url`

Receive keyword suggestions and metrics based on a given URL and location.  Parameters:  url (required): The URL for which you want keyword suggestions. location (required): The location or region to refine keyword suggestions. lang (required): Two digit code for language.  Consult API About page for available Country Codes and Language Codes

**端点**: `GET /urlkeysuggest/`


**参数**:

- `url` (string) *必需*: Example value: rapidapi.com

- `location` (string) *必需*: Example value: US

- `lang` (string) *必需*: Example value: en

- `min_search_vol` (number): The min_search_vol query parameter sets a minimum search volume threshold. It accepts an integer value, and only those keywords with a search volume equal to or greater than the specified value are included in the results.

- `intent` (string): Accepted values: informational navigational commercial transactional

- `return_intent` (string): Example value: 



---


### `keyword_research`

Get keyword suggestions and related metrics by providing a specific keyword and location.  Parameters:  keyword (required): The target keyword for which you want suggestions. location (required): The location or region to refine keyword suggestions. lang (required): Two digit code for language.  Consult API About page for available Country Codes and Language Codes

**端点**: `GET /keysuggest/`


**参数**:

- `keyword` (string) *必需*: Example value: Sustainable Living

- `location` (string) *必需*: Example value: US

- `lang` (string) *必需*: Example value: en

- `mode` (string): The mode query parameter allows you to specify the filtering criteria for keyword suggestions. It can take one of two values: exact or all exact- Use this mode when you need the API to return only those keyword suggestions that exactly match the searched keyword and excluding any suggestions that do not contain the exact match. all - This is the default mode, where the API returns all keyword suggestions.

- `min_search_vol` (number): The min_search_vol query parameter sets a minimum search volume threshold. It accepts an integer value, and only those keywords with a search volume equal to or greater than the specified value are included in the results.

- `intent` (string): Accepted values: informational navigational commercial transactional

- `return_intent` (string): Example value: 



---


### `top_keyword`

This endpoint helps identify high-potential keywords (opportunity keywords) for targeted SEO and marketing strategies.

**端点**: `GET /topkeys/`


**参数**:

- `keyword` (string) *必需*: Example value: Sustainable Living

- `location` (string) *必需*: Example value: US

- `lang` (string) *必需*: Example value: en

- `num` (number): The num parameter specifies the number of top keywords to retrieve. By default, the endpoint returns the top 10 keywords, but users can adjust this value to fetch a custom number of results based on their needs.



---


### `get_languages`

Get all available languages with code

**端点**: `GET /languages/`



---


### `get_locations`

Get all available country locations with codes

**端点**: `GET /locations/`



---



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
