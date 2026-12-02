# API密钥配置

本系统需要 **DeepSeek API** 才能使用AI分析功能。

## 获取密钥

1. 打开 https://platform.deepseek.com/
2. 登录后进入 API Keys 页面
3. 创建新密钥
4. 复制密钥（格式 sk-xxxx）

## 配置方法

打开配置文件，找到这一段并填入：

```json
"deepseek": {
  "api_key": "sk-你的密钥"
}