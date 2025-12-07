# Google Keyword Insight1 MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Google Keyword Insight1 API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-google_keyword_insight1`)
5. 🎉 Click the **"Install MCP"** button
6. ✅ Done! You can now use it in your applications

### EMCP Platform Advantages:

- ✨ **Zero Configuration**: No need to manually edit config files
- 🎨 **Visual Management**: Easy-to-use GUI for managing all MCP servers
- 🔐 **Secure & Reliable**: Centralized API key and authentication management
- 🚀 **One-Click Install**: Rich selection of servers in MCP Marketplace
- 📊 **Usage Statistics**: Real-time service call monitoring

Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)** now to start your MCP journey!


---

## Introduction

This is an MCP server for accessing the Google Keyword Insight1 API.

- **PyPI Package**: `bach-google_keyword_insight1`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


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

## Configuration

### API Authentication

This API requires authentication. Please set environment variable:

```bash
export API_KEY="your_api_key_here"
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | API Key | Yes |
| `PORT` | N/A | No |
| `HOST` | N/A | No |



### Using with Cursor

Edit Cursor MCP config file `~/.cursor/mcp.json`:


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

### Using with Claude Desktop

Edit Claude Desktop config file `claude_desktop_config.json`:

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



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0
